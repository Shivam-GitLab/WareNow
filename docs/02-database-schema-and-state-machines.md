# 02. Database Schema & Lifecycle State Machines

## 1. Database Isolation & Conventions

**WareNow** strictly follows the **Database-per-Service** pattern on PostgreSQL 16. Every service manages its own schema via **Flyway** (`src/main/resources/db/migration/V1__init.sql`).

* **Primary Keys:** UUIDv7 (`UUID` in PostgreSQL) generated at the application layer for distributed uniqueness and sequential B-tree index locality.
* **Optimistic Locking:** Every mutable entity includes a `version BIGINT NOT NULL DEFAULT 0` column mapped to JPA `@Version`.
* **Auditing:** All core tables track `created_at`, `updated_at` (`TIMESTAMPTZ`), and `created_by` (`VARCHAR(100)` extracted from JWT `sub`).
* **Zero Cross-DB Foreign Keys:** Cross-service identifiers (such as `item_id` or `location_id` inside `inventory_db`) are stored as plain `UUID` columns without DB-level foreign key constraints.

---

## 2. Database Schemas

### 2.1 `master_db` (`master-service`)

Stores physical warehouse topology, SKU catalog, Unit of Measure (UOM) pack hierarchies, and trading partners.

| Table | Key Columns & Types | Indexes & Constraints | Purpose |
| :--- | :--- | :--- | :--- |
| **`items`** | `id UUID PK`, `sku VARCHAR(64) UNIQUE`, `name VARCHAR(255)`, `lot_tracked BOOLEAN`, `expiry_tracked BOOLEAN`, `velocity_class CHAR(1)` (`A`/`B`/`C`), `status VARCHAR(20)`, `version BIGINT` | `UNIQUE(sku)`, `IDX_items_velocity(velocity_class)` | Core SKU catalog & storage classification |
| **`item_packs`** | `id UUID PK`, `item_id UUID FK`, `uom_code VARCHAR(20)` (`EACH`, `INNER`, `CASE`, `PALLET`), `conversion_qty INT`, `weight_kg DECIMAL(10,3)`, `volume_cm3 DECIMAL(12,2)` | `UNIQUE(item_id, uom_code)` | UOM conversion hierarchy (e.g., 1 Case = 24 Each) |
| **`zones`** | `id UUID PK`, `zone_code VARCHAR(32) UNIQUE`, `zone_type VARCHAR(30)` (`RECEIVING`, `BULK`, `PICK_FACE`, `STAGING`, `DAMAGE`), `temp_controlled BOOLEAN` | `UNIQUE(zone_code)` | Logical warehouse subdivisions |
| **`locations`** | `id UUID PK`, `zone_id UUID FK`, `location_code VARCHAR(32) UNIQUE` (e.g., `A-01-02-B`), `max_weight_kg DECIMAL(10,2)`, `max_volume_cm3 DECIMAL(12,2)`, `pick_sequence INT`, `is_locked BOOLEAN`, `version BIGINT` | `UNIQUE(location_code)`, `IDX_loc_zone_seq(zone_id, pick_sequence)` | Physical bins/bays with capacity & pick-path sorting |
| **`trading_partners`** | `id UUID PK`, `partner_code VARCHAR(32) UNIQUE`, `name VARCHAR(255)`, `partner_type VARCHAR(20)` (`VENDOR`, `CUSTOMER`, `CARRIER`), `active BOOLEAN` | `UNIQUE(partner_code)` | Suppliers, customers, and freight carriers |

---

### 2.2 `inbound_db` (`inbound-service`)

Manages vendor Purchase Orders, Advance Shipment Notices (ASNs), receiving execution, and the Transactional Outbox.

| Table | Key Columns & Types | Indexes & Constraints | Purpose |
| :--- | :--- | :--- | :--- |
| **`purchase_orders`** | `id UUID PK`, `po_number VARCHAR(40) UNIQUE`, `vendor_id UUID`, `expected_date DATE`, `status VARCHAR(20)`, `version BIGINT` | `UNIQUE(po_number)`, `IDX_po_status(status)` | Vendor procurement orders |
| **`po_details`** | `id UUID PK`, `po_id UUID FK`, `line_number INT`, `item_id UUID`, `ordered_qty INT`, `received_qty INT`, `over_receipt_tolerance_pct DECIMAL(5,2)` | `UNIQUE(po_id, line_number)` | Line-level expected quantities & tolerances |
| **`asn_receipts`** | `id UUID PK`, `asn_number VARCHAR(40) UNIQUE`, `po_id UUID FK`, `dock_location_id UUID`, `status VARCHAR(20)`, `verified_at TIMESTAMPTZ`, `version BIGINT` | `UNIQUE(asn_number)`, `IDX_asn_po(po_id)` | Physical inbound shipment & dock receipt header |
| **`asn_receipt_details`** | `id UUID PK`, `asn_id UUID FK`, `po_detail_id UUID FK`, `item_id UUID`, `lpn VARCHAR(40) UNIQUE`, `expected_qty INT`, `received_qty INT`, `lot_number VARCHAR(64)`, `expiry_date DATE` | `UNIQUE(lpn)`, `IDX_asn_det_item(item_id)` | Pallet/Tote-level LPN receipt records |
| **`outbox_events`** | `id UUID PK`, `aggregate_type VARCHAR(50)`, `aggregate_id UUID`, `topic VARCHAR(100)`, `payload JSONB`, `status VARCHAR(20)` (`PENDING`, `SENT`, `FAILED`), `created_at TIMESTAMPTZ` | `IDX_outbox_pending(status, created_at)` | Transactional Outbox for Kafka publishing |

---

### 2.3 `inventory_db` (`inventory-service`)

Tracks real-time stock balances, putaway assignments, cycle counts, and an append-only ledger.

| Table | Key Columns & Types | Indexes & Constraints | Purpose |
| :--- | :--- | :--- | :--- |
| **`inventory`** | `id UUID PK`, `item_id UUID`, `location_id UUID`, `lpn VARCHAR(40)`, `lot_number VARCHAR(64)`, `expiry_date DATE`, `on_hand_qty INT`, `allocated_qty INT`, `status VARCHAR(20)` (`AVAILABLE`, `HOLD`, `DAMAGED`), `version BIGINT` | `UNIQUE(item_id, location_id, lpn)`, `IDX_inv_fefo(item_id, status, expiry_date)`, `CHECK (on_hand_qty >= allocated_qty AND allocated_qty >= 0)` | Real-time stock balance (`available = on_hand - allocated`) |
| **`putaway_tasks`** | `id UUID PK`, `lpn VARCHAR(40) UNIQUE`, `item_id UUID`, `from_location_id UUID`, `suggested_location_id UUID`, `actual_location_id UUID`, `qty INT`, `status VARCHAR(20)` (`PENDING`, `COMPLETED`) | `IDX_putaway_status(status)` | Directed Putaway bin assignments |
| **`cycle_counts`** | `id UUID PK`, `count_number VARCHAR(40) UNIQUE`, `location_id UUID`, `item_id UUID`, `system_qty INT`, `counted_qty INT`, `variance_qty INT`, `status VARCHAR(20)` (`OPEN`, `COUNTED`, `APPROVED`), `version BIGINT` | `IDX_cc_loc(location_id, status)` | Physical inventory verification & discrepancy resolution |
| **`inventory_ledger`** | `id UUID PK`, `transaction_type VARCHAR(30)` (`RECEIPT`, `PUTAWAY`, `ALLOCATE`, `PICK`, `SHIP`, `ADJUSTMENT`, `REVERSAL`), `item_id UUID`, `lpn VARCHAR(40)`, `from_location_id UUID`, `to_location_id UUID`, `qty_delta INT`, `reference_id VARCHAR(64)`, `created_at TIMESTAMPTZ` | `IDX_ledger_item_time(item_id, created_at DESC)`, `IDX_ledger_lpn(lpn)` | Immutable audit trail (`Trace Options`) |
| **`processed_events`** | `event_id UUID PK`, `consumer_group VARCHAR(100)`, `processed_at TIMESTAMPTZ` | `PRIMARY KEY(event_id, consumer_group)` | Kafka consumer idempotency deduplication |

---

### 2.4 `outbound_db` (`outbound-service`)

Manages customer shipment orders, FEFO/FIFO allocations, RF pick tasks, packing containers, and dock loads.

| Table | Key Columns & Types | Indexes & Constraints | Purpose |
| :--- | :--- | :--- | :--- |
| **`shipment_orders`** | `id UUID PK`, `order_number VARCHAR(40) UNIQUE`, `customer_id UUID`, `priority INT`, `status VARCHAR(20)`, `load_id UUID NULL`, `version BIGINT` | `UNIQUE(order_number)`, `IDX_order_status(status)` | Customer fulfillment order header |
| **`shipment_details`** | `id UUID PK`, `order_id UUID FK`, `line_number INT`, `item_id UUID`, `ordered_qty INT`, `allocated_qty INT`, `picked_qty INT`, `shipped_qty INT` | `UNIQUE(order_id, line_number)` | Order line fulfillment progress |
| **`pick_details`** | `id UUID PK`, `order_id UUID FK`, `shipment_detail_id UUID FK`, `item_id UUID`, `from_location_id UUID`, `lpn VARCHAR(40)`, `qty_to_pick INT`, `qty_picked INT`, `status VARCHAR(20)` (`OPEN`, `IN_PROGRESS`, `PICKED`, `CANCELLED`), `version BIGINT` | `IDX_pick_order(order_id, status)` | Allocated stock & RF pick instructions |
| **`containers`** | `id UUID PK`, `container_lpn VARCHAR(40) UNIQUE`, `order_id UUID FK`, `carton_type VARCHAR(30)`, `weight_kg DECIMAL(10,3)`, `tracking_number VARCHAR(64)`, `status VARCHAR(20)` (`OPEN`, `PACKED`, `LOADED`) | `UNIQUE(container_lpn)`, `IDX_cont_order(order_id)` | Packed shipping cartons/pallets |
| **`loads`** | `id UUID PK`, `load_number VARCHAR(40) UNIQUE`, `carrier_id UUID`, `dock_location_id UUID`, `trailer_number VARCHAR(40)`, `status VARCHAR(20)` (`OPEN`, `STAGED`, `DISPATCHED`), `dispatched_at TIMESTAMPTZ` | `UNIQUE(load_number)` | Outbound truck manifest |
| **`outbox_events`** | `id UUID PK`, `aggregate_type VARCHAR(50)`, `aggregate_id UUID`, `topic VARCHAR(100)`, `payload JSONB`, `status VARCHAR(20)`, `created_at TIMESTAMPTZ` | `IDX_out_outbox_pending(status, created_at)` | Transactional Outbox for `ShipmentDispatchedEvent` |

---

## 3. Core Lifecycle State Machines

Illegal state transitions throw `IllegalStateTransitionException` mapped to **HTTP `409 Conflict`**.

### 3.1 Inbound ASN / Receipt Lifecycle (`inbound-service`)

```mermaid
stateDiagram-v2
    [*] --> OPEN : Create ASN from PO
    OPEN --> RECEIVING : First LPN scanned at dock
    RECEIVING --> RECEIVING : Scan additional LPNs
    RECEIVING --> VERIFIED : Verify & Close Inbound\n(Publishes InboundVerifiedEvent)
    VERIFIED --> REVERSED : Receipt Reversal\n(Only if inventory unallocated;\npublishes InboundReversedEvent)
    OPEN --> CANCELLED : Cancel ASN before receiving
    VERIFIED --> [*]
    REVERSED --> [*]
    CANCELLED --> [*]
```

### 3.2 Outbound Shipment Order Lifecycle (`outbound-service`)

```mermaid
stateDiagram-v2
    [*] --> NEW : Create Shipment Order
    NEW --> ALLOCATED : Demand Allocation (FEFO/FIFO)\n(Reserves stock in inventory-service)
    ALLOCATED --> NEW : Unallocate\n(Releases stock reservation)
    ALLOCATED --> PICKING : Release Pick Tasks to RF
    PICKING --> PICKED : All Pick Details confirmed
    PICKED --> PACKED : Items packed into Containers
    PACKED --> LOADED : Containers assigned to Load
    LOADED --> SHIPPED : Dispatch Load\n(Publishes ShipmentDispatchedEvent)
    NEW --> CANCELLED : Cancel Order
    SHIPPED --> [*]
    CANCELLED --> [*]
```

---

## 4. Concurrency & Integrity Rules

1. **Non-Negative Stock Guarantee:** `inventory` enforces a PostgreSQL `CHECK (on_hand_qty >= allocated_qty AND allocated_qty >= 0)` constraint alongside pessimistic row-level locking (`SELECT ... FOR UPDATE`) during allocation and dispatch.
2. **Receipt Reversal Guard:** `inbound-service` cannot transition an ASN from `VERIFIED` to `REVERSED` if any LPN on that ASN has `allocated_qty > 0` or has already been moved out of receiving staging in `inventory-service`.
3. **Cycle Count Freeze:** Creating an `OPEN` record in `cycle_counts` sets `is_locked = true` on the target location until the variance is approved or rejected, preventing outbound allocation from picking disputed stock.
