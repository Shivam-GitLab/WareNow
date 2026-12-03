# 05. Deployment, Security, Observability & Operations Runbook

## 1. Local & Production Container Topology (`docker-compose.yml`)

**WareNow** runs cleanly via a single `docker-compose.yml` using **Java 21 Virtual Threads** (`spring.threads.virtual.enabled=true`), **Apache Kafka in KRaft mode** (no Zookeeper overhead), **PostgreSQL 16**, and **Redis 7**.

### 1.1 Service Port & Network Matrix

| Container Name | Internal DNS | Host Port | Depends On | Health Check Endpoint |
| :--- | :--- | :--- | :--- | :--- |
| **`postgres`** | `postgres:5432` | `5432` | — | `pg_isready -U warenow` |
| **`redis`** | `redis:6379` | `6379` | — | `redis-cli ping` |
| **`kafka`** | `kafka:9092` | `9092` | — | `/opt/kafka/bin/kafka-topics.sh --list` |
| **`zipkin`** | `zipkin:9411` | `9411` | — | `GET /health` |
| **`config-service`** | `config-service:8888` | `8888` | — | `GET /actuator/health` |
| **`api-gateway`** | `api-gateway:8080` | `8080` | `config-service`, `redis` | `GET /actuator/health` |
| **`master-service`** | `master-service:8081` | `8081` | `config-service`, `postgres`, `redis` | `GET /actuator/health` |
| **`inbound-service`** | `inbound-service:8082` | `8082` | `config-service`, `postgres`, `kafka` | `GET /actuator/health` |
| **`inventory-service`** | `inventory-service:8083` | `8083` | `config-service`, `postgres`, `kafka`, `redis` | `GET /actuator/health` |
| **`outbound-service`** | `outbound-service:8084` | `8084` | `config-service`, `postgres`, `kafka` | `GET /actuator/health` |

### 1.2 Multi-Database Initialization (`init-databases.sql`)
Mounted into `/docker-entrypoint-initdb.d/init.sql` on the `postgres` container so all four isolated schemas bootstrap automatically on first startup:

```sql
CREATE DATABASE master_db;
CREATE DATABASE inbound_db;
CREATE DATABASE inventory_db;
CREATE DATABASE outbound_db;
```

---

## 2. Security & Role-Based Access Control (RBAC)

### 2.1 Authentication Flow
* `api-gateway` validates incoming `Authorization: Bearer <JWT>` tokens using an HMAC-SHA256 / RSA public key shared via `config-service`.
* Validated claims (`sub`, `roles`, `facilityId`) are forwarded downstream in trusted internal headers (`X-User-Id`, `X-User-Roles`) alongside the original JWT so method-level `@PreAuthorize` checks work inside every domain service.

### 2.2 Role Permission Matrix

| Role | Target Persona | Allowed Operations |
| :--- | :--- | :--- |
| **`ADMIN`** | Warehouse IT / System Admin | Full access: Master Data (`Items`, `Zones`, `Locations`, `Partners`), Cycle Count approvals, Receipt Reversals, Actuator metrics |
| **`SUPERVISOR`** | Floor Shift Lead | Create POs/ASNs/Orders, Verify/Close Inbound, Receipt Reversal, Demand Allocation/Unallocate, Create Cycle Counts, Dispatch Loads |
| **`RF_OPERATOR`** | Handheld Scanner Associate | Read Items/Locations/Stock, Execute Dock Receiving (`POST /receive`), Confirm Putaway, Confirm Picks, Pack Containers, Submit Blind Cycle Counts |

---

## 3. Observability & Production Readiness

### 3.1 Distributed Tracing (Micrometer + Zipkin)
* Every service includes `micrometer-tracing-bridge-brave` and `zipkin-reporter-brave`.
* `traceId` and `spanId` automatically propagate across:
  1. `api-gateway` $\rightarrow$ Domain Services (HTTP headers)
  2. `@HttpExchange` synchronous client calls (`outbound-service` $\rightarrow$ `inventory-service`)
  3. Apache Kafka producer/consumer record headers (`InboundVerifiedEvent`, `ShipmentDispatchedEvent`)
* Logback pattern prints `[service-name, traceId, spanId]` on every log line for instant correlation.

### 3.2 Key Prometheus Metrics (`/actuator/prometheus`)
* `warenow.inbound.asn.verified.count` — Counter of closed ASNs.
* `warenow.inventory.allocation.duration` — Timer measuring pessimistic lock acquisition + FEFO query latency.
* `warenow.outbox.pending.gauge` — Gauge tracking unsent `PENDING` rows in `outbox_events` (alerts if $> 100$ for $> 1\text{ minute}$).
* `resilience4j.circuitbreaker.state` — Monitors circuit breaker health between `outbound-service` and `inventory-service`.

---

## 4. Testing Strategy (CI/CD Gate)

1. **Unit Tests (JUnit 5 + Mockito):** Test FEFO/FIFO allocation sorting, PO over-receipt tolerance math, and state machine transitions in isolation ($< 5\text{s}$ execution).
2. **Integration Tests (Testcontainers):** Spin up real **PostgreSQL 16** and **Apache Kafka** containers per test suite to verify:
   * Flyway migrations (`V1__init.sql`) apply cleanly.
   * Concurrent threads calling `stock/reserve` never produce negative inventory.
   * Transactional Outbox writes and Kafka consumer idempotency (`processed_events`) prevent duplicate stock additions.

---

## 5. Operations Runbook (Failure Recovery)

### Runbook 1: Replaying Failed Messages from a Dead Letter Topic (`.DLT`)
**Symptom:** An event in `warenow.inbound.verified` fails 3 retries (e.g., due to a transient downstream bug) and lands in `warenow.inbound.verified.DLT`.
1. **Inspect Failure Header:** Read the message in Kafka UI or CLI (`kafka-console-consumer`) and inspect the `kafka_dlt-exception-message` and `kafka_dlt-exception-stacktrace` headers.
2. **Patch & Deploy:** Fix the underlying data/code issue in `inventory-service`.
3. **Replay Safely:** Republish the original JSON payload back to `warenow.inbound.verified` with its original `eventId`. Because `inventory-service` checks `processed_events`, already-processed events are safely skipped while the failed event executes cleanly.

### Runbook 2: Recovering Stuck `PENDING` Outbox Events
**Symptom:** Alert fires on `warenow.outbox.pending.gauge > 100` after a Kafka broker outage.
1. **Verify Broker Health:** Confirm Kafka KRaft controller and broker pods are healthy (`kafka-metadata-quorum.sh`).
2. **Automatic Drain:** The `@Scheduled` Outbox Poller automatically queries `SELECT * FROM outbox_events WHERE status = 'PENDING' ORDER BY created_at ASC LIMIT 500` every `1000ms` and drains the backlog in strict chronological order.
3. **Manual Reset (if marked `FAILED`):** Run `UPDATE outbox_events SET status = 'PENDING' WHERE status = 'FAILED';` once the broker recovers.
