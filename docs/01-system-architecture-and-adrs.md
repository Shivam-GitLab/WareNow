# 01. System Architecture & Architecture Decision Records (ADRs)

## 1. System Overview
**WareNow** is a production-grade Warehouse Management System (WMS) built on **Java 21** and **Spring Boot 4**. It models the core physical and transactional warehouse lifecycle—*Receive → Putaway → Store/Count → Allocate/Pick → Pack/Ship*—across **6 isolated microservices** using a hybrid synchronous/asynchronous architecture.

### Service Inventory
| Service | Type | Database | Core Responsibility |
| :--- | :--- | :--- | :--- |
| **`api-gateway`** | Infrastructure | Redis (Rate Limit) | Edge routing (`/api/v1/**`), JWT validation, RBAC enforcement, distributed `traceId` injection |
| **`config-service`** | Infrastructure | None (Git/Native) | Centralized environment configuration (`dev`, `prod`) and dynamic feature flags |
| **`master-service`** | Domain | `master_db` | SKU/Item master, Pack UOM hierarchy, Zones, Locations, capacity rules, Trading Partners |
| **`inbound-service`** | Domain | `inbound_db` | Purchase Orders, ASNs, Receiving, LPN generation, Verify/Close Inbound, Receipt Reversal |
| **`inventory-service`** | Domain | `inventory_db` | Real-time stock ledger (`on_hand`, `allocated`, `available`), Directed Putaway, Cycle Counts, Audit Trail |
| **`outbound-service`** | Domain | `outbound_db` | Shipment Orders, FEFO/FIFO Allocation, Unallocate, Pick Tasks, Cartonization, Load Dispatch |

---

## 2. High-Level System Topology

```mermaid
flowchart TB
    Client["Web UI / RF Handheld Scanners"]
    Redis[("Redis 7\nRate Limit & Idempotency")]
    Gateway["api-gateway\n(Spring Cloud Gateway)"]
    Config["config-service\n(Spring Cloud Config)"]
    Kafka{{"Apache Kafka (KRaft)\nEvent Bus"}}

    subgraph Domain Services
        Master["master-service\n(PostgreSQL: master_db)"]
        Inbound["inbound-service\n(PostgreSQL: inbound_db)"]
        Inventory["inventory-service\n(PostgreSQL: inventory_db)"]
        Outbound["outbound-service\n(PostgreSQL: outbound_db)"]
    end

    Client -->|HTTPS + JWT + Idempotency-Key| Gateway
    Gateway <--> Redis
    Gateway --> Master
    Gateway --> Inbound
    Gateway --> Inventory
    Gateway --> Outbound

    Config -.->|Startup Config| Gateway
    Config -.->|Startup Config| Master
    Config -.->|Startup Config| Inbound
    Config -.->|Startup Config| Inventory
    Config -.->|Startup Config| Outbound

    Inbound -->|Sync @HttpExchange: Validate SKU/Vendor| Master
    Outbound -->|Sync @HttpExchange: Check/Reserve Stock| Inventory
    Inventory -->|Sync @HttpExchange: Validate Location| Master

    Inbound ==>|Outbox -> Kafka: InboundVerified / Reversed| Kafka
    Outbound ==>|Outbox -> Kafka: ShipmentDispatched| Kafka
    Kafka ==>|Consume Inventory Mutations| Inventory
```

---

## 3. Communication Boundaries

### 3.1 Synchronous Communication (`@HttpExchange` + Resilience4j)
Synchronous REST calls are strictly restricted to **read validations** or **immediate reservation checks** where the caller cannot proceed without real-time truth:
* `inbound-service` $\rightarrow$ `master-service`: Validates SKU existence, active status, and UOM conversion factors during ASN creation.
* `outbound-service` $\rightarrow$ `inventory-service`: Queries real-time `available` inventory and acquires stock reservations during wave/order allocation.
* **Resilience Policy:** All `@HttpExchange` clients enforce a **2-second read timeout**, a **3-attempt exponential backoff retry** (on `5xx`/network timeouts only), and a **Resilience4j Circuit Breaker** (opens at 50% failure rate over 10 calls).

### 3.2 Asynchronous Event Choreography (Apache Kafka)
Cross-service state mutations that span bounded contexts execute asynchronously via Kafka topics:
* `warenow.inbound.verified`: Published by `inbound-service` when an ASN is closed; consumed by `inventory-service` to increment `on_hand` inventory and trigger Directed Putaway.
* `warenow.inbound.reversed`: Published by `inbound-service` upon receipt reversal; consumed by `inventory-service` to deduct unallocated stock.
* `warenow.outbound.dispatched`: Published by `outbound-service` when a load leaves the dock; consumed by `inventory-service` to permanently deduct `on_hand` and `allocated` quantities.

---

## 4. Monorepo & Internal Package Structure

```text
warenow/
├── pom.xml                        # Parent POM (Java 21, Spring Boot 4, Virtual Threads)
├── common-events/                 # Immutable Java Records for Kafka payloads & topic names
├── common-security/               # Shared JWT filter, SecurityContext helpers, RBAC roles
├── config-service/
├── api-gateway/
├── master-service/
├── inbound-service/
├── inventory-service/
└── outbound-service/
```

Every domain service enforces identical internal layering:
```text
com.warenow.<service>/
├── api/controller/                # Versioned REST controllers (/api/v1/...)
├── dtos/request/                  # Java Records with Jakarta Bean Validation
├── dtos/response/                 # Java Records for API responses
├── domain/entity/                 # JPA entities with @Version optimistic locking
├── domain/enums/                  # Explicit state machine enums
├── repository/                    # Spring Data JPA + custom locking queries
├── service/                       # Transactional business logic & Strategy implementations
├── client/                        # @HttpExchange declarative HTTP clients
├── messaging/producer/            # Transactional Outbox relay
├── messaging/consumer/            # @KafkaListener with idempotency & Dead Letter Topic (.DLT)
└── config/                        # Security, Kafka, OpenAPI, Virtual Thread beans
```

---

## 5. Architecture Decision Records (ADRs)

### ADR-001: Database-per-Service Isolation
* **Context:** Sharing a single database schema across Inbound, Inventory, and Outbound creates tight table-level coupling and prevents independent scaling.
* **Decision:** Each domain service owns an isolated PostgreSQL database (`master_db`, `inbound_db`, `inventory_db`, `outbound_db`) managed via Flyway migrations. Cross-service entities are referenced strictly by UUID/code.
* **Consequence:** Zero cross-database SQL joins; services must fetch or cache reference data via REST/events.

### ADR-002: Transactional Outbox Pattern for Kafka Events
* **Context:** Updating local PostgreSQL state and publishing to Kafka in two separate network calls risks dual-write inconsistency if the broker is unreachable or the pod crashes mid-transaction.
* **Decision:** Domain state updates and serialized event payloads are written to a local `outbox_events` table within the **same ACID database transaction**. A scheduled relay polls `PENDING` rows and publishes them to Kafka.
* **Consequence:** Guarantees at-least-once event delivery without distributed two-phase commit (2PC). Consumers enforce idempotency using a `processed_events` table.

### ADR-003: Pessimistic Row Locking for Inventory Allocation
* **Context:** Concurrent outbound waves allocating the same fast-moving SKU can read stale `available` quantities simultaneously, causing overselling and negative inventory.
* **Decision:** Use PostgreSQL pessimistic locking (`SELECT ... FOR UPDATE`) on `(item_id, location_id, lpn)` rows inside `inventory-service` during stock reservation and deduction.
* **Consequence:** Serializes concurrent writes on the exact SKU/LPN row while leaving unrelated SKUs unlocked, guaranteeing non-negative inventory under high concurrency.

### ADR-004: Redis-Backed Idempotency Keys for RF Scanners
* **Context:** Handheld warehouse RF scanners operate over intermittent Wi-Fi and frequently retry identical `POST` requests (receiving a pallet, confirming a pick) upon socket timeouts.
* **Decision:** Require an `Idempotency-Key` HTTP header on all state-mutating endpoints. Processed keys and cached HTTP responses are stored in Redis with a 24-hour TTL.
* **Consequence:** Duplicate scanner retries return the original `200/201` response safely without double-counting physical stock.
