# 1. Overview
The orders service is responsible for managing order related operations and checkout in the Mazadak platform. It orchestrates both fixed-price and auction checkout workflows, handling payment processing, inventory reservation, and order lifecycle management.

# 2. Domain Model
This service models orders that originate from two different sales mechanisms: fixed-price purchases (from a shopping cart) and auction wins.

The core domain concepts are **Order**, **OrderItem**, and **Address**.

## 2.1 Order
An Order represents a purchase transaction initiated by a buyer.

### 2.1.1 Characteristics & Invariants
- Owned by a single buyer
- Has a type indicating the sales mechanism (auction or fixed-price)
- Contains one or more order items
- Has a total amount that reflects the sum of the prices of all order items
- Progresses through a well-defined lifecycle with order status and payment status
- Has an optional shipping address (required for physical goods)
- Supports idempotency via `idempotencyKey` for safe retries
- References either a cart (for fixed-price) or an auction (for auction-based orders)
- Payment status progresses independently but is coordinated with order status through the order checkout workflows

### 2.1.2 Order Types
**Types:**

| Type | What it Models |
| --- | --- |
| `FIXED_PRICE` | An order created from a shopping cart with fixed-price products |
| `AUCTION` | An order created when a bidder wins an auction |

**Type Characteristics:**
- **Fixed-Price Orders**: Created from cart items, require inventory reservation, multiple items allowed
- **Auction Orders**: Created for auction winner, single item (the auctioned product), no inventory reservation needed

### 2.1.3 Order Lifecycle
**Order Status:**

| Status | What it Models |
| --- | --- |
| `PENDING` | Order created but checkout workflow not yet completed |
| `CONFIRMED` | Order confirmed (currently unused, may represent intermediate state) |
| `COMPLETED` | Order successfully completed, payment captured |
| `CANCELLED` | Order cancelled by buyer or system |
| `FAILED` | Order failed during checkout workflow |

**Payment Status:**

| Status | What it Models |
| --- | --- |
| `PENDING` | Payment not yet initiated |
| `AUTHORIZED` | Payment authorized but not yet captured |
| `CAPTURED` | Payment successfully captured from buyer |
| `FAILED` | Payment authorization or capture failed |
| `REFUNDED` | Payment refunded to buyer |

**Lifecycle Flow:**
1. Order starts in `PENDING` status with `PENDING` payment status
2. During checkout workflow:
   - Payment is authorized → `AUTHORIZED` payment status
   - Payment is captured → `CAPTURED` payment status
   - Checkout is completed → `COMPLETED` order status
3. If checkout fails at any step:
   - Order transitions to `FAILED` status
   - Payment is refunded if it was captured
4. If checkout is cancelled:
   - Order transitions to `CANCELLED` status
   - Payment intent is cancelled if created but not authorized

### 2.1.4 Notes
- Orders are orchestrated through Temporal workflows that handle complex checkout logic with compensation (see [Cross-Service Workflows Section](#5-cross-service-workflows))
- The order lifecycle is tightly coupled with payment processing through Stripe (See [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service))
- Fixed-price orders require coordination with the [Inventory service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) for stock reservation
- Auction orders require coordination with the [Auctions service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) for winner selection

## 2.2 OrderItem
An OrderItem represents a single product within an order.

### 2.2.1 Characteristics & Invariants
- Belongs to exactly one order
- References a product from the [Product Catalog service](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service)
- Has a seller (the owner of the product being sold)
- Has a unit price (captured at time of order creation)
- Has a quantity (number of units purchased)
- Has a subtotal (`unit price * quantity`)
- Product information (name, price) is captured at order time to preserve historical data

### 2.2.2 Notes
- Order items capture product details at the time of purchase for historical accuracy
- For auction orders, quantity is always `1`

## 2.3 Address
An Address represents a shipping destination for an order.

### 2.3.1 Characteristics & Invariants
- Embedded value object within an Order
- Contains street, city, state, postal code, and country
- Required for orders that involve physical product delivery
- For auction orders, provided by the winner during the checkout workflow
- For fixed-price orders, provided upfront during checkout initiation

### 2.3.2 Notes
- Address is an embeddable component, not a separate entity
- The same address structure is reused across the platform where needed

# 3. ERD

## 3.1 Diagram
```mermaid
    erDiagram
    ORDER ||--o{ ORDER_ITEM : "has"

    ORDER {
        UUID id PK
        UUID buyer_id
        string type
        decimal total_amount
        string status
        string payment_status
        string shipping_street
        string shipping_city
        string shipping_state
        string shipping_zip_code
        string shipping_country
        string payment_intent_id
        string client_secret
        UUID auction_id
        UUID cart_id
        UUID idempotency_key
    }

    ORDER_ITEM {
        UUID id PK
        UUID order_id FK
        UUID product_id
        UUID seller_id
        string product_name
        decimal unit_price
        int quantity
        decimal subtotal
    }
```

## 3.2 Notes
- `type` field distinguishes between `AUCTION` and `FIXED_PRICE` orders
- `status` tracks order lifecycle: `PENDING`, `CONFIRMED`, `COMPLETED`, `CANCELLED`, `FAILED`
- `payment_status` tracks payment lifecycle: `PENDING`, `AUTHORIZED`, `CAPTURED`, `FAILED`, `REFUNDED`
- Shipping address is embedded in the order table with prefixed column names
- `payment_intent_id` stores the Stripe PaymentIntent ID for payment processing
- `client_secret` stores the Stripe client secret for frontend payment confirmation
- Either `auction_id` or `cart_id` will be populated, never both (depends on order type)
- `idempotency_key` ensures safe retries of checkout operations
- Order items cascade from orders (delete order → delete all items)

# 4. API
The Orders Service exposes RESTful APIs for managing orders and checkout workflows. All endpoints return JSON responses and follow REST conventions.

## 4.1 Orders API
**Endpoints Summary:**
| Method | Path                             | Responsibility                              |
| ------ | -------------------------------- | ------------------------------------------- |
| GET    | `/orders/{id}`                   | Retrieve order by ID                        |
| GET    | `/orders`                        | Search orders using filter criteria         |
| POST   | `/orders/checkout`               | Initiate fixed-price checkout workflow (returns workflow execution ID) |
| POST   | `/orders/checkout/{orderId}/address` | Provide shipping address for auction order |
| POST   | `/orders/checkout/{orderId}/cancel` | Cancel ongoing checkout workflow         |
| GET    | `/orders/checkout/{orderId}/status` | Get checkout workflow status             |

## 4.2 Idempotency Handling
The checkout endpoint requires an `Idempotency-Key` header to ensure safe retries and prevent duplicate orders.

## 4.3 Security
The Orders Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](https://github.com/Mazaadak/.github/wiki/API-Gateway)).

Authorization uses the `X-User-Id` header that the API Gateway attaches to the request for resource ownership enforcement. Buyers can only access their own orders.

## 4.4 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# 5. Cross-Service Workflows

## 5.1 Fixed-Price Checkout Workflow
This workflow is owned by the Orders Service and orchestrates the complete checkout process for fixed-price orders.

**Trigger:** 
Buyer initiates checkout via `POST /orders/checkout` endpoint

**Steps:**
1. **Deactivate cart** - Call `POST /carts/deactivate` to lock the cart and prevent modifications during checkout
   - Compensated by: `POST /carts/activate`
2. **Get cart** - Retrieve cart items from [Cart Service](https://github.com/Mazaadak/.github/wiki/Cart-Service) via `GET /carts`
3. **Create order** - Create order record with `status = PENDING` and `payment_status = PENDING`, populated with items from cart
   - Compensated by: Setting order status to `FAILED`
4. **Validate amount** - Assert total amount does not exceed payment processing limit of $999,999
5. **Reserve inventory** - Reserve stock for all cart items via [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) by calling the `POST /inventories/reservations` endpoint.
   - Compensated by: Releasing inventory reservations (calls the `POST /inventories/reservations/release` endpoint)
6. **Wait for payment intent creation** - Workflow pauses up to 15 minutes, waiting for the `intentCreated` signal
7. **Associate payment intent** - Store Stripe `payment_intent_id` and `client_secret` with order
8. **Wait for payment authorization** - Workflow pauses up to 15 minutes, waiting for the `paymentAuthorized` signal
9. **Update payment status** - Set order `payment_status = AUTHORIZED`
10. **Confirm inventory reservations** - Convert temporary inventory reservations to permanent stock reduction via [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) by calling the `POST /inventories/reservations/confirm` endpoint.
11. **Capture payment** - Capture the authorized payment via [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) by calling the `POST /api/payments/{orderId}/capture` endpoint.
    - Compensated by: Refunding the payment by calling the `POST /api/payments/refund` endpoint.
12. **Update payment status** - Set order `payment_status = CAPTURED`
13. **Clear cart** - Remove all items from buyer's cart via [Cart Service](https://github.com/Mazaadak/.github/wiki/Cart-Service) by calling the `POST /carts/clear` endpoint.
14. **Activate cart** - Reactivate the cart via [Cart Service](https://github.com/Mazaadak/.github/wiki/Cart-Service) by calling the `POST /carts/activate` endpoint.
15. **Send notifications** - Emit `CheckoutSuccessfulEvent` to [Notifications Service](https://github.com/Mazaadak/.github/wiki/Notifications-Service)
16. **Complete order** - Set order `status = COMPLETED`

**Signals:**
| Signal | Sender | Purpose |
| --- | --- | --- |
| `intentCreated` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Notifies workflow that Stripe PaymentIntent has been created |
| `paymentAuthorized` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Notifies workflow that payment has been authorized |
| `cancelCheckout` | Buyer (via frontend) | Cancels the ongoing checkout process |

**Compensation:** 
Uses Temporal Saga pattern to execute compensating actions in reverse order when failures occur. Failed checkouts result in order status transitioning to `FAILED`.

**Timeouts:**
- Payment intent creation: 15 minutes (throws `CheckoutTimeoutException`)
- Payment authorization: 15 minutes (throws `CheckoutTimeoutException`)

**Idempotency:**
Uses workflow ID pattern: `fixed-price-checkout-{idempotencyKey}`

## 5.2 Auction Checkout Workflow
This workflow is owned by the Orders Service and handles checkout for auction winners. It iterates through winning bidders in descending order (highest bid first) until one successfully completes checkout.

**Trigger:** 
`AuctionEndedEvent` consumed from [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service)

**Steps (per bidder):**
1. **Create order** - Create order record with `status = PENDING` and `payment_status = PENDING` for the bidder with their bid amount as `total_amount`
   - Compensated by: Setting order status to `CANCELLED`
2. **Validate amount** - Assert bid amount does not exceed payment processing limit of $999,999
3. **Fetch user email** - Retrieve bidder's email from [Users Service](https://github.com/Mazaadak/.github/wiki/Users-Service) by calling the `GET /users/{user-id}` endpoint
4. **Notify winner** - Emit `AuctionCheckoutStartedEvent` to [Notifications Service](https://github.com/Mazaadak/.github/wiki/Notifications-Service) with checkout URL
   - Compensated by: Emitting `AuctionCheckoutFailedEvent`
5. **Wait for shipping address** - Workflow pauses up to 24 hours, waiting for the `submitShippingAddress` signal
6. **Set order address** - Store the provided shipping address with order
7. **Wait for payment intent creation** - Workflow pauses up to 15 minutes, waiting for the `intentCreated` signal
8. **Associate payment intent** - Store Stripe `payment_intent_id` and `client_secret` with order
9. **Wait for payment authorization** - Workflow pauses up to 15 minutes, waiting for the `paymentAuthorized` signal
10. **Update payment status** - Set order `payment_status = AUTHORIZED`
11. **Capture payment** - Capture the authorized payment via [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) by calling the `POST /api/payments/{orderId}/capture` endpoint
    - Compensated by: Refunding the payment by calling the `POST /api/payments/refund` endpoint
12. **Update payment status** - Set order `payment_status = CAPTURED`
13. **Emit auction completed event** - Emit `AuctionCompletedEvent` to [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) with auction ID and order ID
14. **Send notifications** - Emit `CheckoutSuccessfulEvent` to [Notifications Service](https://github.com/Mazaadak/.github/wiki/Notifications-Service)
15. **Complete order** - Set order `status = COMPLETED`

**Signals:**
| Signal | Sender | Purpose |
| --- | --- | --- |
| `submitShippingAddress` | Winner (via `POST /orders/checkout/{orderId}/address`) | Provides shipping address for delivery |
| `intentCreated` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Notifies workflow that Stripe PaymentIntent has been created |
| `paymentAuthorized` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Notifies workflow that payment has been authorized |
| `cancelCheckout` | Winner (via `POST /orders/checkout/{orderId}/cancel`) | Cancels the ongoing checkout process |

**Bidder Fallback:** 
If a bidder times out, cancels, or fails checkout, the workflow resets its state and processes the next highest bidder. This continues until a bidder successfully completes checkout or all bidders are exhausted. If all bidders fail, the workflow emits `AuctionInvalidEvent` to [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service), transitioning the auction to the `INVALID` state.

**Compensation:** 
Uses Temporal Saga pattern to execute compensating actions in reverse order when failures occur. Failed checkout attempts for a bidder result in order status transitioning to `FAILED` before moving to the next bidder.

**Timeouts:**
- Shipping address submission: 24 hours (throws `CheckoutTimeoutException`)
- Payment intent creation: 15 minutes (throws `CheckoutTimeoutException`)
- Payment authorization: 15 minutes (throws `CheckoutTimeoutException`)

**Idempotency:**
Uses workflow ID pattern: `auction-checkout-{auctionId}`

# 6. Events & Messaging

## 6.1 Published Events
| Event | Trigger | Purpose |
| --- | --- | --- |
| `CheckoutSuccessfulEvent` | Order successfully completed | Notify buyer/winner that checkout was successful |
| `AuctionCheckoutStartedEvent` | Auction winner selected for checkout | Send email to winner with checkout URL |
| `AuctionCheckoutFailedEvent` | Winner's checkout attempt failed | Notify winner that checkout failed |
| `AuctionCompletedEvent` | Winner successfully completed checkout | Transition auction to `COMPLETED` state |
| `AuctionInvalidEvent` | All bidders failed checkout | Transition auction to `INVALID` state |

## 6.2 Consumed Events
| Event | Source Service | Trigger | Orders Service Action |
| --- | --- | --- | --- |
| `AuctionEndedEvent` | [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) | Auction end time reached | Start Auction Checkout Workflow with list of winning bidders |
| `PaymentAuthorizedEvent` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Stripe webhook confirms payment authorization | Signal checkout workflow that payment has been authorized |
| `IntentCreatedEvent` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Frontend creates PaymentIntent via Payment Service | Signal checkout workflow that PaymentIntent has been created |

# 7. Setup & Installation