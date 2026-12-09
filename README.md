# WareNow - Enterprise Warehouse Management System (WMS)

[![Java](https://img.shields.io/badge/Java-21%20(Virtual%20Threads)-orange.svg)](https://openjdk.org/projects/jdk/21/)
[![Spring
Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring
Cloud](https://img.shields.io/badge/Spring%20Cloud-2026.0.0-blue.svg)](https://spring.io/projects/spring-cloud)
[![Apache
Kafka](https://img.shields.io/badge/Apache%20Kafka-3.9%20(KRaft)-black.svg)](https://kafka.apache.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791.svg)](https://www.postgresql.org/)

**WareNow** is a microservices-based Warehouse Management System (WMS)
built on **Java 21** and **Spring Boot 4.2.0**. It models the end-to-end
physical and transactional warehouse lifecycle---*Receive → Putaway →
Store/Count → Allocate/Pick → Pack/Ship*---using a **Hybrid
Microservices Architecture** combining declarative synchronous REST
(`@HttpExchange` + Resilience4j) with event-driven choreography via
**Apache Kafka** and the **Transactional Outbox Pattern**.

------------------------------------------------------------------------

## Architecture Overview

``` mermaid
flowchart TB
    Client["Web UI / RF Handheld Scanners"]
    Redis[("Redis 7\nRate Limit & Idempotency")]
    Gateway["api-gateway :8080\n(Spring Cloud Gateway)"]
    Config["config-service :8888\n(Spring Cloud Config)"]
    Kafka{{"Apache Kafka (KRaft) :9092\nEvent Bus"}}

    subgraph Domain Services
        Master["master-service :8081\n(PostgreSQL: warenow_master)"]
        Inbound["inbound-service :8082\n(PostgreSQL: warenow_inbound)"]
        Inventory["inventory-service :8083\n(PostgreSQL: warenow_inventory)"]
        Outbound["outbound-service :8084\n(PostgreSQL: warenow_outbound)"]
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

    Inbound ==>|Outbox -> Kafka: Inbound / Putaway Events| Kafka
    Outbound ==>|Outbox -> Kafka: Order / Dispatch Events| Kafka
    Kafka ==>|Consume Inventory Mutations| Inventory
```

### Architectural Highlights

-   **Database-per-Service Isolation:** Each business microservice owns
    an isolated PostgreSQL database managed by **Flyway**
    migrations---zero cross-database SQL joins.
-   **Hybrid Communication Model:**
    -   **Synchronous (`@HttpExchange` + Resilience4j):** Strictly
        bounded to real-time read validations (SKU/Location checks) and
        immediate stock reservation queries, protected by timeouts,
        retries, and circuit breakers.
    -   **Asynchronous (Apache Kafka + Transactional Outbox):**
        Cross-context state mutations write domain updates and
        serialized events to a local `outbox_events` table within the
        same ACID database transaction, guaranteeing at-least-once
        delivery without distributed 2PC.
-   **High-Throughput Concurrency:** Java 21 **Virtual Threads**
    (`spring.threads.virtual.enabled=true`) enabled across all domain
    microservices, combined with JPA `@Version` optimistic locking on
    stock balances.
-   **Edge Security & Observability:** Centralized JWT validation, RBAC
    (`ADMIN`, `SUPERVISOR`, `RF_OPERATOR`), and Redis-backed rate
    limiting at `api-gateway`, with end-to-end distributed tracing via
    **Zipkin**.

------------------------------------------------------------------------

## Monorepo Structure

The repository is structured as a multi-module Maven monorepo
(`warenow-platform`) containing **2 shared libraries** and **6 Spring
Boot microservices**:

``` text
warenow-platform/
├── pom.xml                        # Parent aggregator POM (Java 21, Spring Boot 4.2.0, Spring Cloud 2026.0.0)
├── docker-compose.yml             # Local PostgreSQL 17, Redis 7, Kafka 3.9 (KRaft), and Zipkin
├── docker/
│   └── postgres/
│       └── init-databases.sql     # Initializes isolated DBs for each domain service
├── common-events/                 # Shared Kafka event Java Records & topic constants
├── common-security/               # Reusable JWT parsing/validation filter & RBAC role constants
├── config-service/                # Centralized configuration server (Port 8888)
├── api-gateway/                   # Reactive Spring Cloud Gateway + Redis rate limiter (Port 8080)
├── master-service/                # Item/SKU master, UOMs, Zones, Locations & Vendors (Port 8081)
├── inbound-service/               # Purchase Orders, ASNs, Receiving (LPN) & Putaway (Port 8082)
├── inventory-service/             # Real-time stock ledger, Reservations, Cycle Counts & Audit (Port 8083)
└── outbound-service/               # Shipment Orders, FEFO/FIFO Allocation, Picking, Packing & Dispatch (Port 8084)
```

### Service & Port Matrix

  --------------------------------------------------------------------------------------------------
  Module                    Type             Port           Database / Store      Core
                                                                                  Responsibilities
  ------------------------- ---------------- -------------- --------------------- ------------------
  **`api-gateway`**         Infrastructure   `8080`         Redis (`6379`)        Edge routing
                                                                                  (`/api/v1/**`),
                                                                                  JWT auth, RBAC
                                                                                  enforcement, rate
                                                                                  limiting

  **`config-service`**      Infrastructure   `8888`         Native / Git          Centralized YAML
                                                                                  configuration
                                                                                  across all
                                                                                  services

  **`master-service`**      Domain           `8081`         `warenow_master`      SKUs, Pack UOM
                                                                                  hierarchy, Zones,
                                                                                  Locations,
                                                                                  capacity rules,
                                                                                  Trading Partners

  **`inbound-service`**     Domain           `8082`         `warenow_inbound`     Purchase Orders,
                                                                                  ASNs, Receiving,
                                                                                  LPN generation,
                                                                                  Inbound
                                                                                  verification &
                                                                                  reversal

  **`inventory-service`**   Domain           `8083`         `warenow_inventory`   Real-time stock
                                                                                  (`on_hand`,
                                                                                  `allocated`,
                                                                                  `available`),
                                                                                  Directed Putaway,
                                                                                  Cycle Counts,
                                                                                  Audit Trail

  **`outbound-service`**    Domain           `8084`         `warenow_outbound`    Sales/Shipment
                                                                                  Orders, FEFO/FIFO
                                                                                  Allocation, Wave
                                                                                  Picking,
                                                                                  Cartonization,
                                                                                  Load Dispatch
  --------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Tech Stack

-   **Language & Runtime:** Java 21 (Records, Pattern Matching, Virtual
    Threads)
-   **Framework:** Spring Boot 4.2.0, Spring Cloud 2026.0.0 (Gateway
    WebFlux, Config Server/Client)
-   **Persistence:** PostgreSQL 17, Spring Data JPA, Flyway Migration
-   **Messaging & Caching:** Apache Kafka 3.9 (KRaft mode), Spring
    Kafka, Redis 7
-   **Security & Resilience:** Spring Security, JJWT `0.13.0`,
    Resilience4j (Circuit Breaker, Retry, TimeLimiter)
-   **Observability:** Spring Boot Actuator, Micrometer Tracing, Zipkin

------------------------------------------------------------------------

## Getting Started

### Prerequisites

-   **JDK 21**
-   **Apache Maven 3.9+**
-   **Docker & Docker Compose**

### 1. Start Local Infrastructure

Launch PostgreSQL, Redis, Apache Kafka, and Zipkin using Docker Compose:

``` bash
docker compose up -d
```

Verify that the 4 isolated PostgreSQL databases (`warenow_master`,
`warenow_inbound`, `warenow_inventory`, `warenow_outbound`) are
initialized:

``` bash
docker exec -it warenow-postgres psql -U postgres -d postgres -c "\l"
```

### 2. Build the Monorepo

Compile and package all shared libraries and microservices from the root
directory:

``` bash
mvn clean compile
```

### 3. Run Microservices (Startup Order)

Start `config-service` first so downstream services can pull their
centralized configuration, followed by `api-gateway` and the domain
services:

``` bash
# 1. Start Config Server (Port 8888)
mvn -pl config-service spring-boot:run

# 2. Start API Gateway (Port 8080) & Domain Services (Ports 8081–8084)
mvn -pl api-gateway spring-boot:run
mvn -pl master-service spring-boot:run
mvn -pl inbound-service spring-boot:run
mvn -pl inventory-service spring-boot:run
mvn -pl outbound-service spring-boot:run
```

------------------------------------------------------------------------

## Observability & Endpoints

Once running, the following infrastructure dashboards and health
endpoints are available:

-   **API Gateway Entrypoint:** `http://localhost:8080/api/v1/**`
-   **Config Server Health:** `http://localhost:8888/actuator/health`
-   **Zipkin Distributed Tracing UI:** `http://localhost:9411`
