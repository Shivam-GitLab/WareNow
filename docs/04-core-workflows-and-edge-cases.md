# 04. Core Workflows & Edge-Case Handling

## 1. Workflow 1: Inbound Receiving, Verification & Directed Putaway

This flow moves stock from vendor ASN creation through dock LPN scanning, asynchronous inventory ingestion, and directed storage bin assignment.

### 1.1 Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor RF as RF Scanner
    participant GW as api-gateway
    participant Redis as Redis 7
    participant Inb as inbound-service
    participant Mst as master-service
    participant Kafka as Apache Kafka
    participant Inv as inventory-service

    RF->>GW: POST /api/v1/inbound/asns/{id}/receive (Idempotency-Key: K1)
    GW->>Redis: Check Key K1
    Redis-->>GW: Cache Miss
    GW->>Inb: Forward Receive Request
    Inb->>Mst: GET /api/v1/master/items/{sku} (@HttpExchange)
    Mst-->>Inb: SKU Valid + Over-Receipt Tolerance (5%)
    Inb->>Inb: Validate PO Tolerance & Save ASN Detail (LPN-001)
    Inb-->>GW: 201 Created (ASN Status: RECEIVING)
    GW->>Redis: Store Response for Key K1 (TTL 24h)
    GW-->>RF: 201 Created

    Note over RF,Inv: Supervisor / RF Closes ASN at Dock
    RF->>GW: POST /api/v1/inbound/asns/{id}/close
    GW->>Inb: Forward Close Request
    rect rgb(30, 41, 59)
        Note right of Inb: Single PostgreSQL ACID Transaction
        Inb->>Inb: Update ASN Status -> VERIFIED
        Inb->>Inb: Insert InboundVerifiedEvent into outbox_events
    end
    Inb-->>RF: 200 OK (VERIFIED)

    Inb->>Kafka: Outbox Relay publishes to warenow.inbound.verified
    Kafka->>Inv: Consume InboundVerifiedEvent
    rect rgb(30, 41, 59)
        Note right of Inv: Idempotent Consumer Transaction
        Inv->>Inv: Insert eventId into processed_events
        Inv->>Inv: Upsert inventory (on_hand += 120 at DOCK)
        Inv->>Inv: Run Directed Putaway Strategy -> Suggest BULK-A01
        Inv->>Inv: Insert RECEIPT entry into inventory_ledger
    end
```

### 1.2 Inbound Edge Cases
* **Duplicate RF Scan Retry:** If the RF scanner loses Wi-Fi before receiving `201 Created` and retries with `Idempotency-Key: K1`, `api-gateway` immediately returns the cached `201` payload from Redis without hitting `inbound-service`.
* **Over-Receiving Beyond Tolerance:** If `received_qty` exceeds `ordered_qty * (1 + over_receipt_tolerance_pct / 100)`, `inbound-service` rejects the scan with `422 Unprocessable Entity` (`OVER_RECEIPT_LIMIT_EXCEEDED`).
* **Outbox Relay Delay:** Even if Kafka is temporarily offline when the ASN closes, the event remains safely persisted in `inbound_db.outbox_events` (`PENDING`) and automatically flushes once broker connectivity recovers.

---

## 2. Workflow 2: Outbound Demand Allocation, Picking & Load Dispatch

This flow demonstrates synchronous pessimistic stock reservation (`FEFO`/`FIFO`), RF pick execution, packing, and asynchronous physical stock deduction upon truck departure.

### 2.1 Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Sup as Supervisor / RF
    participant Out as outbound-service
    participant Inv as inventory-service
    participant Kafka as Apache Kafka

    Sup->>Out: POST /api/v1/outbound/orders/{orderId}/allocate
    Out->>Inv: POST /api/v1/inventory/stock/reserve (FEFO)
    rect rgb(30, 41, 59)
        Note right of Inv: Pessimistic Lock (SELECT ... FOR UPDATE)
        Inv->>Inv: Lock candidate inventory rows ordered by expiry_date ASC
        Inv->>Inv: Verify sum(on_hand - allocated) >= requested_qty
        Inv->>Inv: Increment allocated_qty & write ALLOCATE ledger entry
    end
    Inv-->>Out: 200 OK (Allocated LPNs & Locations)
    Out->>Out: Create pick_details & update Order -> ALLOCATED
    Out-->>Sup: 200 OK

    Note over Sup,Out: Warehouse Execution (Pick -> Pack -> Load)
    Sup->>Out: POST /api/v1/outbound/picks/{pickId}/confirm (RF Pick)
    Out->>Out: Update pick_detail -> PICKED, Order -> PICKED
    Sup->>Out: POST /api/v1/outbound/orders/{orderId}/pack
    Out->>Out: Create Container LPN & update Order -> PACKED
    Sup->>Out: POST /api/v1/outbound/loads/{loadId}/dispatch
    rect rgb(30, 41, 59)
        Note right of Out: Single PostgreSQL ACID Transaction
        Out->>Out: Update Load -> DISPATCHED, Orders -> SHIPPED
        Out->>Out: Insert ShipmentDispatchedEvent into outbox_events
    end
    Out-->>Sup: 200 OK (DISPATCHED)

    Out->>Kafka: Outbox Relay publishes to warenow.outbound.dispatched
    Kafka->>Inv: Consume ShipmentDispatchedEvent
    rect rgb(30, 41, 59)
        Note right of Inv: Idempotent Stock Deduction
        Inv->>Inv: Insert eventId into processed_events
        Inv->>Inv: Lock LPN rows -> Decrement on_hand_qty & allocated_qty
        Inv->>Inv: Insert SHIP entry into inventory_ledger
    end
```

### 2.2 Outbound Edge Cases
* **Concurrent Wave Race Condition:** Two supervisors click **Allocate** simultaneously for two orders competing for the last 10 units of `SKU-10045`. PostgreSQL's `SELECT ... FOR UPDATE` serializes the two `stock/reserve` transactions: Order A gets the 10 units (`200 OK`), while Order B immediately sees `0 available` and receives `409 Conflict` (`INSUFFICIENT_STOCK`).
* **Short Pick on Warehouse Floor:** If an RF picker reaches `BULK-A01` and finds damaged units (less than `qty_to_pick`), the picker triggers `POST /api/v1/outbound/orders/{orderId}/unallocate`, releasing the reservation in `inventory-service` and flagging the location for a Cycle Count.
* **`inventory-service` Timeout During Allocation:** If `inventory-service` takes $> 2\text{s}$, Resilience4j trips the circuit breaker and `outbound-service` returns `503 Service Unavailable` cleanly without leaving orphan `pick_details`.

---

## 3. Workflow 3: Compensating Receipt Reversal

When a closed ASN was received in error (e.g., wrong vendor shipment), `inbound-service` executes a compensating transaction rather than deleting historical records.

### 3.1 Execution Steps & Guardrails
1. Supervisor calls `POST /api/v1/inbound/asns/{asnId}/reverse`.
2. `inbound-service` verifies the ASN is currently in `VERIFIED` status (`409 Conflict` if already `REVERSED`).
3. `inbound-service` performs a synchronous check against `inventory-service` (`GET /api/v1/inventory/stock?lpns=...`) to confirm that **none** of the ASN's LPNs have `allocated_qty > 0` or have been partially picked/shipped.
   * *If any unit is already allocated or shipped:* Reversal is blocked with `409 Conflict` (`REVERSAL_BLOCKED_STOCK_IN_USE`); the operator must unallocate the outbound order first.
4. `inbound-service` transitions ASN status to `REVERSED`, decrements `received_qty` on the parent `po_details`, and writes `InboundReversedEvent` to `outbox_events`.
5. `inventory-service` consumes `InboundReversedEvent`, zeroes out `on_hand_qty` for those LPNs, cancels any `PENDING` putaway tasks, and writes a `REVERSAL` audit record to `inventory_ledger`.

---

## 4. Workflow 4: Cycle Count & Discrepancy Resolution

1. **Freeze Location:** Supervisor calls `POST /api/v1/inventory/cycle-counts` for `BULK-A01`. `inventory-service` creates a `cycle_counts` row (`OPEN`) and calls `master-service` to set `is_locked = true` on `BULK-A01` so outbound allocation skips that bin.
2. **Blind Count Submission:** RF operator physically counts the bin without seeing `system_qty` and calls `POST /api/v1/inventory/cycle-counts/{countId}/submit`.
3. **Variance Evaluation:**
   * If `counted_qty == system_qty`: Count transitions to `APPROVED` and `BULK-A01` is unlocked immediately.
   * If `variance_qty != 0`: Count transitions to `COUNTED` (awaiting Supervisor approval). Once approved, `inventory-service` adjusts `on_hand_qty` (never below `allocated_qty`), logs an `ADJUSTMENT` in `inventory_ledger`, publishes `InventoryAdjustedEvent`, and unlocks `BULK-A01`.
