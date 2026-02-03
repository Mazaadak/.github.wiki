## 1. Overview

Mazadak uses **Kafka** with **Spring Cloud Stream** for asynchronous messaging between services. Events serve two primary purposes:

1. **Notifications**: Triggering emails and alerts  
2. **Read-model projections**: Keeping denormalized data in sync across services  

**Note:** Events are not used for saga coordination. All distributed transactions are orchestrated by Temporal workflows using direct service calls. See [Platform Workflow Orchestration](https://github.com/Mazaadak/.github/wiki/Platform---Workflow-Orchestration-(Temporal)).


## 2. Architecture

### 2.1 Outbox Pattern

Services that require reliable event delivery use the transactional outbox pattern:

1. Business operation and outbox record are written in the same database transaction  
2. A scheduled job polls the outbox table for unpublished events  
3. Events are published to Kafka and marked as published  

This guarantees at-least-once delivery without relying on distributed transactions between the database and Kafka.


## 3. Event Catalog

### 3.1 Published Events

| Topic | Publisher | Outbox (Y/N) | Purpose |
|-------|-----------|--------|---------|
| `user-registered` | User Service | Y | Trigger verification OTP email |
| `forgot-password` | User Service | Y | Trigger password reset OTP email |
| `auction-started` | Auctions | Y | Mark auction active in Product Catalog |
| `auction-ended` | Auctions | Y | Trigger checkout workflow, mark auction inactive |
| `auction-deleted` | Auctions | Y | Reset product type in Product Catalog |
| `inventory-deleted` | Inventory | Y | Reset product type in Product Catalog |
| `auction-checkout-started` | Orders | N | Send checkout URL email to auction winner |
| `auction-checkout-failed` | Orders | N | (Not consumed currently) |
| `checkout-successful` | Orders | N | Send order confirmation email |
| `auction-completed` | Orders | N | Transition auction to `COMPLETED` state |
| `auction-invalid` | Orders | N | Transition auction to `INVALID` state |
| `intent-created` | Payment | N | Attach PaymentIntent to order |
| `payment-authorized` | Payment | N | Signal workflow that payment is authorized |
| `payment-success` | Payment | N | (Not consumed currently) |
| `payment-failed` | Payment | N | (Not consumed currently) |


### 3.2 Consumers by Service

| Service | Consumed Events |
|---------|----------------|
| Notifications | `user-registered`, `forgot-password`, `auction-started`, `auction-ended`, `auction-checkout-started`, `checkout-successful` |
| Orders | `auction-ended`, `intent-created`, `payment-authorized` |
| Auctions | `auction-completed`, `auction-invalid` |
| Product Catalog | `auction-started`, `auction-ended`, `auction-deleted`, `inventory-deleted` |


## 4. Outbox Pattern Adoption

### 4.1 Services Using Outbox

| Service | Events | Implementation |
|---------|--------|----------------|
| Auctions | `AuctionStarted`, `AuctionEnded`, `AuctionDeleted` | `OutboxPublisher` polls every 5s |
| User Service | `UserRegistered`, `ForgotPassword` | `OutboxPublisher` polls every 5s |
| Inventory | `InventoryDeleted` | `OutboxPublisher` polls every 5s |

### 4.2 Services Not Using Outbox

| Service | Events | Notes |
|---------|--------|-------|
| Orders | Checkout events | Published from Temporal activities; reliable because Temporal retries failed activities |
| Payment | Payment lifecycle events | **Limitation:** Events are published in transactional handlers. Kafka failures after DB commit may cause event loss. Requires outbox to guarantee delivery (not implemented due to time constraints) |


## 5. Key Decisions

| Decision | Rationale |
|----------|-----------|
| Events don’t drive sagas | Sagas require compensation on failure. Events are fire-and-forget. Temporal provides durability and compensation guarantees for workflows. |
| Outbox pattern for notifications & read-models | Ensures reliable delivery without distributed transactions |
| Event eventuality is acceptable | Email notifications and read-model updates are not time-critical; small delays are acceptable |


## 6. Known Gaps / Limitations

- **Payment Service outbox gap:** Events (`intent-created`, `payment-authorized`, etc.) may be lost if Kafka fails after DB commit.  
  - Impact: Downstream consumers may miss some events.  
  - Mitigation: Add outbox table + publisher in the future.  
- **No dead-letter queue:** Failed messages are not captured for retry or inspection.  
- **Events are not transactional across services:** At-least-once delivery can result in duplicates; consumers must handle idempotency.
