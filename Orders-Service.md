# Order Service 

## 1. Service Description
The Order Service handles order processing, checkout workflows, and order management. It supports both fixed-price and auction-based orders, with integration to payment processing and inventory management.

## 2. API Endpoints

### Order Management
| Method | Endpoint | Description | Headers | Request Body | Response |
|--------|----------|-------------|---------|--------------|----------|
| GET | `/orders/{id}` | Get order by ID | - | - | `OrderResponse` |
| GET | `/orders` | List orders with filters | - | Query Params | `Page<OrderResponse>` |
| POST | `/orders/checkout` | Start checkout process | X-User-Id, Idempotency-Key | `CheckoutRequest` | `{workflowId, runId}` |
| POST | `/orders/checkout/{orderId}/address` | Submit shipping address | X-User-Id | `Address` | - |
| POST | `/orders/checkout/{orderId}/cancel` | Cancel checkout | X-User-Id | - | - |
| GET | `/checkout/{orderId}/status` | Get checkout status | X-User-Id | - | `CheckoutStatusResponse` |
## 3. Integration Points
- Cart Service: For fixed price order details
- Inventory Service: For inventory reservation and confirmation
- Payment Service: For payment processing
- Notification Service: For order status updates
- Auction Service: For auction-based orders
## 4. Sequence Diagram
### Fixed Price Checkout 
```mermaid
sequenceDiagram
    participant C as Client
    participant OS as Order Service
    participant W as Workflow
    participant A as Activities
    participant Inv as Inventory
    participant Pay as Payment

    C->>OS: POST /orders/checkout
    OS->>W: Start FixedPriceCheckoutWorkflow
    W->>A: Deactivate cart
    W->>A: Get cart details
    W->>A: Create order
    W->>A: Reserve inventory
    W->>C: Return workflow ID
    C->>OS: Submit shipping address
    W->>A: Create payment intent
    W->>C: Return client secret
    C->>Pay: Process payment
    Pay->>W: Payment authorized
    W->>A: Capture payment
    W->>A: Confirm inventory
    W->>A: Clear cart
    W->>A: Send confirmation
    W->>A: Complete order
```
### Auction Checkout

```mermaid
sequenceDiagram
    participant W as Workflow
    participant A as Activities
    participant B as Bidders
    participant Inv as Inventory
    participant Pay as Payment

    W->>A: Get auction details
    loop For each bidder
        W->>A: Create order for bidder
        W->>A: Reserve inventory
        W->>B: Notify winner
        W->>B: Wait for address
        W->>A: Create payment intent
        W->>B: Request payment
        alt Payment successful
            W->>A: Capture payment
            W->>A: Confirm inventory
            W->>A: Complete order
        else Payment failed
            W->>A: Release inventory
            W->>A: Mark order failed
            W->>B: Notify next bidder
        end
    end

```
## 5. ER Diagram
```mermaid
erDiagram
    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS {
        uuid id PK
        uuid buyer_id
        string order_type
        string status
        string payment_status
        decimal total_amount
        jsonb shipping_address
        string payment_intent_id
        string client_secret
        uuid cart_id NULL
        uuid auction_id NULL
        timestamp created_at
        timestamp updated_at
    }
    
    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id
        uuid seller_id
        string product_name
        decimal unit_price
        integer quantity
        decimal subtotal
    }
    
    ORDER_EVENTS {
        uuid id PK
        uuid order_id FK
        string event_type
        jsonb payload
        timestamp created_at
    }
    
    ORDERS ||--o{ ORDER_EVENTS : generates
```