# 03. REST API & Kafka Event Contracts

## 1. API Conventions & Cross-Cutting Headers

All external client traffic routes through `api-gateway` under the versioned prefix `/api/v1`.

### 1.1 Standard Headers
| Header | Required | Purpose |
| :--- | :--- | :--- |
| `Authorization` | Yes (except `/auth/token`) | `Bearer <JWT>` containing `sub` (username) and `roles` (`ADMIN`, `SUPERVISOR`, `RF_OPERATOR`) |
| `Idempotency-Key` | Yes on `POST`/`PATCH` mutations | Client-generated UUID preventing duplicate RF scanner executions (24h Redis TTL) |
| `X-Trace-Id` | Optional (Auto-generated) | Propagated across REST and Kafka headers via Micrometer Tracing |

### 1.2 Standardized Error Format (RFC 7807 `ProblemDetail`)
All `4xx`/`5xx` errors return `application/problem+json`:
```json
{
  "type": "https://warenow.io/errors/insufficient-stock",
  "title": "Insufficient Available Inventory",
  "status": 409,
  "detail": "SKU 'SKU-10045' requires 50 EACH, but only 32 EACH are available.",
  "instance": "/api/v1/outbound/orders/8f14e45f-ceea-467f-a819-0123456789ab/allocate",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "timestamp": "2026-09-10T17:15:30Z"
}
```

| HTTP Status | Domain Condition |
| :--- | :--- |
| `400 Bad Request` | Jakarta Bean Validation failure (`@NotNull`, `@Positive`, malformed UUID) |
| `401 / 403` | Missing/expired JWT or insufficient RBAC role |
| `404 Not Found` | Entity ID/code (`PO`, `ASN`, `SKU`, `LPN`, `Order`) does not exist |
| `409 Conflict` | Illegal state transition, insufficient stock, optimistic lock conflict (`@Version`), or locked location |
| `422 Unprocessable Entity` | Business rule violation (e.g., receiving exceeds PO over-receipt tolerance) |

---

## 2. REST API Endpoints by Microservice

### 2.1 `master-service` (`/api/v1/master`)

| Method | Endpoint | Roles | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/items` | `ADMIN`, `SUPERVISOR` | Create a new SKU with pack UOMs (`EACH`, `CASE`, `PALLET`) |
| `GET` | `/items/{sku}` | All | Fetch SKU details, velocity class, and UOM conversion factors |
| `POST` | `/zones` | `ADMIN` | Create warehouse zone (`RECEIVING`, `BULK`, `PICK_FACE`, `DAMAGE`) |
| `POST` | `/locations` | `ADMIN` | Create physical bin/location with weight/volume capacity & pick sequence |
| `GET` | `/locations/{locationCode}` | All | Validate location existence, lock status, and remaining capacity |
| `POST` | `/partners` | `ADMIN`, `SUPERVISOR` | Register Vendor, Customer, or Carrier |

**Sample `POST /api/v1/master/items` Request:**
```json
{
  "sku": "SKU-10045",
  "name": "Wireless Barcode Scanner Pro",
  "lotTracked": true,
  "expiryTracked": false,
  "velocityClass": "A",
  "packs": [
    { "uomCode": "EACH", "conversionQty": 1, "weightKg": 0.45, "volumeCm3": 1200.0 },
    { "uomCode": "CASE", "conversionQty": 12, "weightKg": 5.60, "volumeCm3": 15000.0 }
  ]
}
```

---

### 2.2 `inbound-service` (`/api/v1/inbound`)

| Method | Endpoint | Roles | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/purchase-orders` | `ADMIN`, `SUPERVISOR` | Create vendor Purchase Order with line items & over-receipt tolerances |
| `POST` | `/asns` | `ADMIN`, `SUPERVISOR` | Create Advance Shipment Notice against an open PO |
| `POST` | `/asns/{asnId}/receive` | `RF_OPERATOR`, `SUPERVISOR` | Record physical receipt of an LPN/pallet at dock (`Idempotency-Key` required) |
| `POST` | `/asns/{asnId}/close` | `SUPERVISOR`, `RF_OPERATOR` | Verify & close ASN; writes `InboundVerifiedEvent` to Outbox |
| `POST` | `/asns/{asnId}/reverse` | `SUPERVISOR`, `ADMIN` | Reverse verified receipt (if unallocated); writes `InboundReversedEvent` |

**Sample `POST /api/v1/inbound/asns/{asnId}/receive` Request & `201 Created` Response:**
```json
// Request
{
  "poDetailId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "itemId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "lpn": "LPN-20260910-0001",
  "receivedQty": 120,
  "lotNumber": "LOT-2026-A9",
  "expiryDate": "2028-09-10"
}

// Response (201 Created)
{
  "asnDetailId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "asnStatus": "RECEIVING",
  "lpn": "LPN-20260910-0001",
  "receivedQty": 120,
  "remainingPoLineQty": 0
}
```

---

### 2.3 `inventory-service` (`/api/v1/inventory`)

| Method | Endpoint | Roles | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/stock` | All | Query stock by `itemId`, `locationCode`, or `lpn` (`onHand`, `allocated`, `available`) |
| `POST` | `/stock/reserve` | Internal / `SUPERVISOR` | **Internal Sync API:** Pessimistically locks & allocates stock (`FEFO`/`FIFO`) |
| `POST` | `/stock/release` | Internal / `SUPERVISOR` | **Internal Sync API:** Releases allocated reservation back to `available` |
| `POST` | `/putaway/{taskId}/confirm` | `RF_OPERATOR` | Confirm LPN placement into suggested (or override) storage bin |
| `POST` | `/cycle-counts` | `SUPERVISOR` | Create cycle count task & freeze target location (`is_locked = true`) |
| `POST` | `/cycle-counts/{countId}/submit` | `RF_OPERATOR`, `SUPERVISOR` | Submit counted quantity; auto-approves within threshold or flags discrepancy |
| `GET` | `/ledger` | `SUPERVISOR`, `ADMIN` | Query immutable `inventory_ledger` audit trail (`Trace Options`) |

**Sample `POST /api/v1/inventory/stock/reserve` Internal Request & Response:**
```json
// Request
{
  "orderId": "8f14e45f-ceea-467f-a819-0123456789ab",
  "strategy": "FEFO",
  "lines": [
    { "itemId": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "requestedQty": 50 }
  ]
}

// Response (200 OK)
{
  "orderId": "8f14e45f-ceea-467f-a819-0123456789ab",
  "allocations": [
    {
      "itemId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "locationId": "11111111-2222-3333-4444-555555555555",
      "lpn": "LPN-20260910-0001",
      "allocatedQty": 50
    }
  ]
}
```

---

### 2.4 `outbound-service` (`/api/v1/outbound`)

| Method | Endpoint | Roles | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/orders` | `ADMIN`, `SUPERVISOR` | Create customer Shipment Order with line items & priority |
| `POST` | `/orders/{orderId}/allocate` | `SUPERVISOR` | Allocate stock via `inventory-service` and generate `pick_details` |
| `POST` | `/orders/{orderId}/unallocate` | `SUPERVISOR` | Release allocated inventory and cancel open pick tasks |
| `POST` | `/picks/{pickId}/confirm` | `RF_OPERATOR` | Confirm physical RF pick from bin/LPN (`Idempotency-Key` required) |
| `POST` | `/orders/{orderId}/pack` | `RF_OPERATOR` | Pack picked items into a shipping `Container` (`container_lpn`) |
| `POST` | `/loads` | `SUPERVISOR` | Create outbound truck `Load` at a staging dock and assign containers |
| `POST` | `/loads/{loadId}/dispatch` | `SUPERVISOR` | Dispatch truck load; marks orders `SHIPPED` & writes `ShipmentDispatchedEvent` |

---

## 3. Apache Kafka Event Contracts (`common-events`)

All events are serialized as JSON UTF-8 with standard envelope metadata (`eventId`, `eventType`, `occurredAt`, `traceId`). Failed consumer messages retry 3 times with exponential backoff before routing to `<topic>.DLT`.

### 3.1 Topic Catalog
| Topic Name | Producer | Consumer(s) | Partition Key |
| :--- | :--- | :--- | :--- |
| `warenow.inbound.verified` | `inbound-service` | `inventory-service` | `asnId` |
| `warenow.inbound.reversed` | `inbound-service` | `inventory-service` | `asnId` |
| `warenow.outbound.dispatched` | `outbound-service` | `inventory-service` | `loadId` |
| `warenow.inventory.adjusted` | `inventory-service` | `outbound-service` (alerting/audit) | `itemId` |

### 3.2 Event Payload Schemas

#### `InboundVerifiedEvent` (`warenow.inbound.verified`)
```json
{
  "eventId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "eventType": "INBOUND_VERIFIED",
  "occurredAt": "2026-09-10T14:30:00Z",
  "asnId": "550e8400-e29b-41d4-a716-446655440000",
  "asnNumber": "ASN-2026-00412",
  "dockLocationId": "99999999-8888-7777-6666-555555555555",
  "receivedLines": [
    {
      "itemId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "lpn": "LPN-20260910-0001",
      "qty": 120,
      "lotNumber": "LOT-2026-A9",
      "expiryDate": "2028-09-10"
    }
  ]
}
```

#### `InboundReversedEvent` (`warenow.inbound.reversed`)
```json
{
  "eventId": "a1b2c3d4-e5f6-4789-a012-3456789abcde",
  "eventType": "INBOUND_REVERSED",
  "occurredAt": "2026-09-10T15:05:00Z",
  "asnId": "550e8400-e29b-41d4-a716-446655440000",
  "asnNumber": "ASN-2026-00412",
  "reason": "Damaged pallets rejected at dock",
  "reversedLpns": ["LPN-20260910-0001"]
}
```

#### `ShipmentDispatchedEvent` (`warenow.outbound.dispatched`)
```json
{
  "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "eventType": "SHIPMENT_DISPATCHED",
  "occurredAt": "2026-09-10T18:45:00Z",
  "loadId": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
  "loadNumber": "LOAD-2026-0098",
  "dispatchedItems": [
    {
      "orderId": "8f14e45f-ceea-467f-a819-0123456789ab",
      "itemId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "lpn": "LPN-20260910-0001",
      "fromLocationId": "11111111-2222-3333-4444-555555555555",
      "shippedQty": 50
    }
  ]
}
```
