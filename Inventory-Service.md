# 1. Overview
The Inventory Service is responsible for managing product inventory, handling reservations, and ensuring data consistency across the platform. It provides real-time inventory tracking and reservation management in the Mazadak platform.

# 2. Domain Model
This service models inventory tracking for fixed-price products and temporary reservations during checkout.

The core domain concepts are **Inventory** and **Inventory Reservation**.

## 2.1 Inventory
An Inventory represents the stock level for a fixed-price product.

### 2.1.1 Characteristics & Invariants
- Associated with exactly one product
- Has a total quantity representing the available stock
- Has a reserved quantity representing temporarily held stock during checkout
- Available quantity is calculated as `total quantity - reserved quantity`
- Supports soft deletion via `deleted` flag
- Supports idempotency via `idempotencyKey` for safe retries
- Can be restored after deletion (for workflow compensation)

### 2.1.2 Notes
- Inventory records are only created for fixed-price listings, not for auction items
- Reserved quantity acts as a soft lock preventing overselling during concurrent checkouts

## 2.2 Inventory Reservation
An Inventory Reservation represents a temporary hold on inventory during a checkout workflow.

### 2.2.1 Characteristics & Invariants
- Belongs to exactly one inventory record
- Has an expiration time (default: 15 minutes from creation)
- Associated with an order ID once confirmed
- Supports idempotency via `idempotencyKey` for safe retries
- Tracks lifecycle timestamps (created_at, completed_at, released_at, failed_at)

### 2.2.2 Reservation Lifecycle
**States:**

| State | What it Models |
| --- | --- |
| `RESERVED` | Initial state when inventory is temporarily held during checkout |
| `CONFIRMED` | Reservation is confirmed and order is being processed |
| `COMPLETED` | Order was successfully fulfilled |
| `RELEASED` | Inventory was released back to available stock (order cancelled/failed) |
| `EXPIRED` | Reservation exceeded timeout and was automatically released |
| `FAILED` | Reservation failed due to a system error |

**Transition Rules:**

A reservation begins in the `RESERVED` state when inventory is held at the start of checkout.

From `RESERVED`, a reservation can:
- Transition to `CONFIRMED` when the order is created and payment is being processed
- Transition to `RELEASED` if checkout is cancelled before confirmation
- Transition to `EXPIRED` if the expiration time is reached before confirmation (automatic via scheduled job)

From `CONFIRMED`, a reservation can:
- Transition to `COMPLETED` when the order is successfully fulfilled
- Transition to `RELEASED` if the order fails after confirmation

The `COMPLETED`, `RELEASED`, `EXPIRED`, and `FAILED` states are terminal.

### 2.2.3 Notes
- Reservations expire automatically via a scheduled job that runs periodically
- Expired reservations are released back to available stock
- The reservation mechanism prevents race conditions where multiple buyers attempt to purchase the last item simultaneously

# 3. ERD
## 3.1 Diagram
```mermaid
erDiagram
    INVENTORY ||--o{ INVENTORY_RESERVATION : "has"

    INVENTORY {
        UUID inventory_id PK
        UUID product_id
        integer total_quantity
        integer reserved_quantity
        UUID idempotency_key
        boolean deleted
        datetime created_at
        datetime updated_at
        string created_by
        string updated_by
    }

    INVENTORY_RESERVATION {
        UUID inventory_reservation_id PK
        UUID inventory_id FK
        integer quantity
        string status
        UUID order_id
        UUID idempotency_key
        datetime expires_at
        datetime completed_at
        datetime released_at
        datetime failed_at
        datetime created_at
        datetime updated_at
        string created_by
        string updated_by
    }

    OUTBOX_EVENT {
        UUID id PK
        string aggregate_type
        string event_type
        text payload
        boolean published
        datetime created_at
    }
```

## 3.2 Notes
- Reservations are orphan-removed when their parent inventory is deleted
- Both entities include audit fields (created_at, updated_at, created_by, updated_by) inherited from `BaseEntity`
- `OUTBOX_EVENT` stores events before publishing to Kafka using the transactional outbox pattern

# 4. API
The Inventory Service exposes RESTful APIs for managing inventory and reservations. All endpoints return JSON responses and follow REST conventions.

## 4.1 Inventory API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/inventories` | Add inventory for a product (idempotent) |
| GET | `/inventories/{productId}` | Retrieve inventory by product ID |
| PUT | `/inventories/{productId}` | Update inventory total quantity |
| PATCH | `/inventories/{productId}/reduce` | Reduce inventory quantity permanently |
| DELETE | `/inventories/{productId}` | Soft-delete inventory |
| POST | `/inventories/{productId}` | Restore soft-deleted inventory |
| GET | `/inventories/exists/{productId}` | Check if inventory exists for product |

## 4.2 Inventory Reservation API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/inventories/reservations` | Reserve inventory for checkout (idempotent) |
| GET | `/inventories/reservations/{reservationId}` | Retrieve reservation by ID |
| POST | `/inventories/reservations/confirm` | Confirm reservation and reduce stock (idempotent) |
| POST | `/inventories/reservations/release` | Release reservation back to available stock (idempotent) |

## 4.3 Idempotency Handling
Endpoints that modify state require an `Idempotency-Key` header to ensure safe retries and prevent duplicate operations.

## 4.4 Security
The Inventory Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](https://github.com/Mazaadak/.github/wiki/API-Gateway)).

## 4.5 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# 5. Cross-Service Workflows

## 5.1 Listing Creation Workflow
This workflow is owned by the [Product Catalog Service](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service).

The Inventory Service's participation in the workflow is as follows:
- The `POST /inventories` endpoint is called to create an inventory record for a fixed-price listing
- If the workflow fails, this action is compensated for by calling the `DELETE /inventories/{productId}` endpoint

## 5.2 Listing Deletion Workflow
This workflow is owned by the [Product Catalog Service](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service).

The Inventory Service's participation in the workflow is as follows:
- The `DELETE /inventories/{productId}` endpoint is called to delete the inventory record
- If the workflow fails, this action is compensated for by calling the `POST /inventories/{productId}` (restore) endpoint

## 5.3 Fixed-Price Checkout Workflow
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service).

The Inventory Service's participation in the workflow is as follows:
- The `POST /inventories/reservations` endpoint is called to reserve stock for cart items at the start of checkout
  - Compensated by: `POST /inventories/reservations/release`
- The `POST /inventories/reservations/confirm` endpoint is called to convert reservations to permanent stock reduction after payment authorization
  - Compensated by: No compensation needed (stock is permanently reduced)

# 6. Events & Messaging
All events are emitted using the transactional outbox pattern.

## 6.1 Published Events
- `InventoryDeletedEvent`: This event is published when an inventory record is deleted. It triggers the [Product Catalog Service](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service) to transition the associated product to unlisted state (type = `NONE`)

## 6.2 Consumed Events
This service does not consume any events.

# 7. Concurrency Handling
- Expired reservation cleanup is a scheduled job that runs periodically (configured via `app.reservation.cleanup-interval-ms`)
- Each expired reservation is released in its own transaction to limit lock duration and prevent cascading failures
- This prevents stock from being permanently locked if a buyer abandons checkout

## 7.1 Notes
- The reservation timeout is configurable via `app.reservation.timeout-minutes` property
- The cleanup interval is configurable via `app.reservation.cleanup-interval-ms` property
- Idempotency keys prevent duplicate reservations during retry scenarios
- Available stock calculation (`total_quantity - reserved_quantity`) is computed at query time to ensure consistency

# 8. Setup & Installation
<!-- TODO -->
