# 1. Overview
The Payment Service is responsible for processing payments, managing seller onboarding to Stripe Connect, and coordinating fund transfers in the Mazadak marketplace platform. It integrates with Stripe for payment processing and handles both buyer charges and seller payouts.

# 2. Domain Model
This service models payment transactions, seller accounts, and fund distribution for marketplace orders.

The core domain concepts are **StripeChargeTransaction**, **StripeTransferTransaction**, **OrderItem**, and **SellerStripeAccount**.

## 2.1 StripeChargeTransaction
A StripeChargeTransaction represents a payment charged to a buyer for an order.

### 2.1.1 Characteristics & Invariants
- Unique per order (one charge per order)
- References a Stripe PaymentIntent ID and Charge ID
- Contains the total amount charged to the buyer
- Progresses through payment states (PENDING, REQUIRES_CAPTURE, SUCCEEDED, FAILED, REFUNDED, CANCELED)
- Can have multiple transfer transactions (one per seller involved in the order)
- Contains order items that break down the charge by seller
- Supports idempotency for safe retries
- Tracks refund status

### 2.1.2 Payment States
**States:**

| State | What it Models |
| --- | --- |
| `PENDING` | Payment intent created but not yet authorized |
| `REQUIRES_CAPTURE` | Payment authorized, awaiting capture |
| `SUCCEEDED` | Payment captured successfully |
| `FAILED` | Payment authorization or capture failed |
| `REFUNDED` | Payment refunded to buyer |
| `CANCELED` | Payment intent canceled before authorization |
| `REVERSED` | Payment reversed (rare, typically for disputes) |

**Lifecycle:**
1. Payment intent created via `/api/payments/create-payment-intent` - Status: `PENDING`
2. Buyer authorizes payment through Stripe (frontend) - Stripe webhook triggers status: `REQUIRES_CAPTURE`
3. Order service captures payment via `/api/payments/{orderId}/capture` - Status: `SUCCEEDED`
4. Transfers to sellers are initiated automatically after capture

### 2.1.3 Notes
- Uses Stripe's two-step authorization/capture flow for secure payment holds
- Charges are split across multiple sellers based on order items
- Failed payments trigger compensating actions in checkout workflows

## 2.2 StripeTransferTransaction
A StripeTransferTransaction represents funds transferred from the platform to a seller.

### 2.2.1 Characteristics & Invariants
- Belongs to exactly one charge transaction
- References a seller's Stripe Connect account
- Contains the amount allocated to that seller (order item subtotal minus platform fees)
- Has independent status tracking (transfers can fail independently)
- Automatically created when a charge is captured

### 2.2.2 Notes
- Transfers are processed automatically after successful charge capture
- Each seller receives their portion directly to their Stripe Connect account
- Transfer failures are logged but don't block the main checkout workflow

## 2.3 SellerStripeAccount
A SellerStripeAccount links a Mazadak seller to their Stripe Connect account.

### 2.3.1 Characteristics & Invariants
- One per seller (1:1 mapping)
- Contains the Stripe Connect account ID
- Required before a seller can receive payouts
- Created during seller onboarding via Stripe OAuth

### 2.3.2 Notes
- Sellers must complete Stripe Connect onboarding before listing items for sale
- The onboarding flow uses Stripe OAuth for secure account linking

## 2.4 OrderItem
An OrderItem represents a single product sale within a charge transaction.

### 2.4.1 Characteristics & Invariants
- Belongs to exactly one charge transaction
- Associates a seller with their portion of the total charge
- Contains the seller's revenue amount (before platform fees)
- Used to calculate transfer amounts for each seller

### 2.4.2 Notes
- Order items are created when the payment intent is created
- They drive the automatic seller payout distribution logic

# 3. ERD
## 3.1 Diagram
```mermaid
erDiagram
    STRIPE_CHARGE_TRANSACTION ||--o{ STRIPE_TRANSFER_TRANSACTION : "has"
    STRIPE_CHARGE_TRANSACTION ||--o{ ORDER_ITEM : "has"

    STRIPE_CHARGE_TRANSACTION {
        UUID id PK
        UUID order_id UK
        string payment_intent_id UK
        string stripe_charge_id UK
        decimal amount
        string currency
        string status
        UUID idempotency_key UK
        string stripe_error_message
        boolean refunded
        datetime created_at
        datetime updated_at
    }

    STRIPE_TRANSFER_TRANSACTION {
        UUID id PK
        UUID charge_transaction_id FK
        string stripe_transfer_id UK
        string seller_stripe_account_id
        decimal amount
        string currency
        string status
        string stripe_error_message
        datetime created_at
        datetime updated_at
    }

    ORDER_ITEM {
        UUID id PK
        UUID charge_transaction_id FK
        UUID seller_id
        decimal amount
        datetime created_at
        datetime updated_at
    }

    SELLER_STRIPE_ACCOUNT {
        UUID seller_id PK
        string stripe_account_id UK
        datetime created_at
        datetime updated_at
    }
```

## 3.2 Notes
- `status` tracks payment/transfer state: `PENDING`, `REQUIRES_CAPTURE`, `SUCCEEDED`, `FAILED`, `REFUNDED`, `CANCELED`, `REVERSED`
- `order_id` ensures one charge per order
- `payment_intent_id` and `stripe_charge_id` are Stripe-generated identifiers
- `idempotency_key` enables safe retry of payment operations
- Transfer transactions cascade from charge transactions
- Order items cascade from charge transactions
- Currency is typically `usd` for the platform
- `refunded` boolean tracks whether a refund has been processed

# 4. API
The Payment Service exposes RESTful APIs for payment processing, seller onboarding, and webhook handling. All endpoints return JSON responses except where noted.

## 4.1 Payment Processing API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/api/payments/create-payment-intent` | Create Stripe PaymentIntent (authorize payment) |
| POST | `/api/payments/{orderId}/capture` | Capture authorized payment and initiate seller transfers |
| POST | `/api/payments/{orderId}/cancel` | Cancel payment intent before authorization |
| POST | `/api/payments/refund` | Process full refund for completed payment |
| POST | `/api/payments/stripe-webhook` | Handle Stripe webhook events (payment status updates) |

## 4.2 Seller Onboarding API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/api/onboarding/oauth/url` | Generate Stripe Connect OAuth URL for seller onboarding |
| GET | `/api/onboarding/oauth/callback` | Handle Stripe OAuth callback and create seller account link |

## 4.3 Payment Flow
### 4.3.1 Create Payment Intent
Frontend initiates payment by calling `/api/payments/create-payment-intent` with order details. The service:
1. Creates `StripeChargeTransaction` record with `PENDING` status
2. Creates Stripe PaymentIntent via Stripe API
3. Stores `payment_intent_id` and order items
4. Returns `client_secret` to frontend
5. Publishes `PaymentIntentCreatedEvent` to signal the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service)

### 4.3.2 Payment Authorization (Webhook)
When buyer completes payment on frontend:
1. Stripe processes payment and triggers webhook to `/api/payments/stripe-webhook`
2. Service validates webhook signature
3. Updates charge transaction status to `REQUIRES_CAPTURE`
4. Publishes `PaymentAuthorizedEvent` to signal the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service)

### 4.3.3 Payment Capture
[Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) calls `/api/payments/{orderId}/capture` to finalize payment:
1. Retrieves charge transaction by order ID
2. Captures payment via Stripe API (funds now withdrawn from buyer)
3. Updates charge transaction status to `SUCCEEDED`
4. Creates transfer transactions for each seller
5. Initiates Stripe transfers to seller Stripe Connect accounts
6. Returns captured payment intent

### 4.3.4 Sequence Diagram - Payment Flow
```mermaid
sequenceDiagram
    participant Frontend
    participant Gateway as API Gateway
    participant Orders as Orders Service
    participant Payment as Payment Service
    participant Stripe
    participant DB as Payment Database

    Orders->>Payment: POST /api/payments/create-payment-intent<br/>{orderId, amount, items[]}
    Payment->>DB: Create StripeChargeTransaction<br/>(status: PENDING)
    Payment->>Stripe: Create PaymentIntent
    Stripe-->>Payment: {id, client_secret}
    Payment->>DB: Store payment_intent_id, client_secret
    Payment->>Payment: Publish PaymentIntentCreatedEvent
    Payment-->>Orders: 200 OK<br/>{client_secret, payment_intent_id}
    
    Orders-->>Frontend: Return client_secret
    
    Frontend->>Stripe: Confirm payment with client_secret
    Stripe->>Stripe: Process payment authorization
    Stripe->>Payment: Webhook: payment_intent.succeeded
    Payment->>DB: Update status: REQUIRES_CAPTURE
    Payment->>Payment: Publish PaymentAuthorizedEvent
    Payment-->>Stripe: 200 OK (ack webhook)
    
    Note over Orders: PaymentAuthorizedEvent received
    
    Orders->>Payment: POST /api/payments/{orderId}/capture
    Payment->>DB: Find charge transaction
    Payment->>Stripe: Capture PaymentIntent
    Stripe-->>Payment: Captured PaymentIntent
    Payment->>DB: Update status: SUCCEEDED
    
    loop For each seller
        Payment->>DB: Create StripeTransferTransaction
        Payment->>Stripe: Create Transfer to seller account
        Stripe-->>Payment: Transfer ID
        Payment->>DB: Store stripe_transfer_id
    end
    
    Payment-->>Orders: 200 OK<br/>{captured payment intent}
```

### 4.3.5 Seller Onboarding Flow
```mermaid
sequenceDiagram
    participant Seller as Seller (Frontend)
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant Stripe
    participant DB as Payment Database

    Seller->>Gateway: POST /api/onboarding/oauth/url<br/>{sellerId, redirectUrl}
    Gateway->>Payment: Forward request
    Payment->>Payment: Generate state token<br/>(Base64: {sellerId, redirectUrl})
    Payment->>Payment: Build Stripe OAuth URL<br/>with state parameter
    Payment-->>Gateway: 200 OK<br/>{onboardingUrl}
    Gateway-->>Seller: Response unchanged
    
    Seller->>Stripe: Navigate to onboardingUrl
    Stripe->>Stripe: Seller completes onboarding
    Stripe->>Payment: GET /api/onboarding/oauth/callback<br/>?code={auth_code}&state={encoded_state}
    
    Payment->>Payment: Decode state token<br/>Extract sellerId, redirectUrl
    Payment->>Stripe: Exchange auth code for access token
    Stripe-->>Payment: {stripe_account_id}
    
    Payment->>DB: Create/Update SellerStripeAccount<br/>{sellerId, stripe_account_id}
    DB-->>Payment: Saved
    
    Payment-->>Stripe: 302 Redirect to redirectUrl<br/>?accountId={stripe_account_id}
    Stripe-->>Seller: Redirect to success page
```

## 4.4 Security
The Payment Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](https://github.com/Mazaadak/.github/wiki/API-Gateway)).

**Webhook Security:**
- Stripe webhook endpoint validates `Stripe-Signature` header using webhook secret
- Invalid signatures are rejected to prevent spoofing

**Idempotency:**
- Payment intent creation uses `idempotency_key` to prevent duplicate charges
- Safe to retry failed requests

## 4.5 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# 5. Cross-Service Workflows

## 5.1 Fixed-Price Checkout Workflow
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service).

The Payment Service's participation in the workflow is as follows:
1. **Create Payment Intent** - Orders Service calls `POST /api/payments/create-payment-intent` to initialize payment
   - Returns `client_secret` for frontend confirmation
   - Publishes `PaymentIntentCreatedEvent`
2. **Authorize Payment** - Stripe webhook notifies service of authorization
   - Publishes `PaymentAuthorizedEvent` to signal Orders Service
3. **Capture Payment** - Orders Service calls `POST /api/payments/{orderId}/capture` to finalize payment
   - Captures funds and initiates seller transfers
4. **Refund Payment** (compensation) - If checkout fails after capture, Orders Service calls `POST /api/payments/refund`

## 5.2 Auction Checkout Workflow
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service).

The Payment Service's participation is identical to Fixed-Price Checkout:
1. Create Payment Intent
2. Authorize Payment (via webhook)
3. Capture Payment
4. Refund Payment (if needed for compensation)

# 6. Events & Messaging

## 6.1 Published Events
| Event | Trigger | Purpose |
| --- | --- | --- |
| `PaymentIntentCreatedEvent` | Payment intent created successfully | Notify [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) that frontend can proceed with payment confirmation |
| `PaymentAuthorizedEvent` | Stripe webhook confirms payment authorization | Signal [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) to proceed with capture step |
| `PaymentSuccessEvent` | Payment captured successfully | (Currently unused, available for future order confirmation flows) |
| `PaymentFailedEvent` | Payment authorization or capture fails | Signal [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) that checkout failed |

## 6.2 Consumed Events
This service does not consume any events. All interactions are synchronous via REST API calls.

---