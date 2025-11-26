# Inventory Service

## 1. Service Description
The Inventory Service is responsible for managing product inventory, handling reservations, and ensuring data consistency across the  platform. It provides real-time inventory tracking and reservation management.

## 2. API Endpoints

### Inventory Management
| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | `/api/v1/inventories` | Get all inventory items | - | `List<InventoryResponse>` |
| GET | `/api/v1/inventories/{productId}` | Get inventory by product ID | - | `InventoryResponse` |
| POST | `/api/v1/inventories` | Add new inventory | `AddInventoryRequest` | `InventoryResponse` |
| PATCH | `/api/v1/inventories/{productId}/reduce` | Reduce inventory | `ReduceInventoryRequest` | `InventoryResponse` |
| DELETE | `/api/v1/inventories/{productId}` | Delete inventory | - | `Void` |
| POST | `/api/v1/inventories/{productId}/restore` | Restore deleted inventory | - | `InventoryResponse` |

### Inventory Reservation
| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| POST | `/api/v1/reservations` | Create reservation | `CreateReservationRequest` | `ReservationResponse` |
| POST | `/api/v1/reservations/{reservationId}/confirm` | Confirm reservation | - | `ReservationResponse` |
| POST | `/api/v1/reservations/{reservationId}/release` | Release reservation | - | `Void` |
| GET | `/api/v1/reservations/order/{orderId}` | Get reservation by order ID | - | `ReservationResponse` |

## 3. Sequence Diagrams

### Reserve Inventory
```mermaid
sequenceDiagram
    participant C as Order Service
    participant I as Inventory Service
    participant DB as Database

    C->>I: POST /api/v1/reservations
    I->>DB: Begin Transaction
    I->>DB: Check available quantity
    I->>DB: Create reservation
    I->>DB: Update reserved quantity
    DB-->>I: Commit transaction
    I-->>C: Return reservation details
```
### Confirm Reservation
```mermaid
sequenceDiagram
    participant C as Order Service
    participant I as Inventory Service
    participant DB as Database

    C->>I: POST /api/v1/reservations/{id}/confirm
    I->>DB: Begin Transaction
    I->>DB: Get reservation
    I->>DB: Update inventory (reduce total)
    I->>DB: Update reservation status
    DB-->>I: Commit transaction
    I-->>C: Confirmation response
```
## 4. ER Diagram
```mermaid
erDiagram
    INVENTORY ||--o{ INVENTORY_RESERVATION : has
    INVENTORY {
        uuid id PK
        uuid product_id
        integer total_quantity
        integer reserved_quantity
        string idempotency_key
        boolean deleted
        timestamp created_at
        timestamp updated_at
    }
    
    INVENTORY_RESERVATION {
        uuid id PK
        uuid inventory_id FK
        uuid order_id
        integer quantity
        string status
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }
    
    INVENTORY ||--o{ OUTBOX_EVENT : generates
    OUTBOX_EVENT {
        uuid id PK
        string aggregate_type
        string aggregate_id
        string event_type
        json payload
        timestamp created_at
        boolean published
    }
```