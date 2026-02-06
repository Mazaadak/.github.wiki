# Platform Workflow Orchestration

## 1. Overview

Mazadak uses Temporal to orchestrate long-running, multi-service workflows.
All cross-service operations that require consistency are modeled as
orchestration-based sagas with explicit compensation logic.

Each workflow has a single owning service.
Participating services only implement activities and do not own flow control.

## 2. Orchestration Model

The platform uses orchestration-based sagas (via Temporal) instead of event choreography.

**Reasons:**
- A single source of truth for workflow state
- Explicit and ordered compensation
- Easier debugging and observability
- Clear ownership boundaries

## 3. Workflow Ownership Model

- Each workflow is owned by exactly one service
- The owner defines:
  - Workflow structure
  - Compensation order
  - Success / failure semantics
- Other services:
  - Expose idempotent activities
  - Do not control workflow flow or retries

This avoids cross-service coupling and duplicated business logic.

## 4. Platform Workflows

### 4.1 Listing Creation Workflow

**Owner:** Product Catalog  
**Trigger:** Seller creates a new product listing  
**Documentation:** See [Product Catalog - Listing Creation Workflow](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service#51-listing-creation-workflow)

Coordinates validation, auction/inventory creation, and product finalization. Compensates by deleting created resources on failure.

### 4.2 Listing Deletion Workflow

**Owner:** Product Catalog  
**Trigger:** Seller deletes a product listing  
**Documentation:** See [Product Catalog - Listing Deletion Workflow](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service#52-listing-deletion-workflow)

Removes the auction or inventory record before deleting the product. Compensates by restoring deleted records.

### 4.3 Fixed-Price Checkout Workflow

**Owner:** Orders  
**Trigger:** Buyer checks out a fixed-price item  
**Documentation:** See [Orders - Fixed-Price Checkout Workflow](https://github.com/Mazaadak/.github/wiki/Orders-Service#51-fixed-price-checkout-workflow)

Handles cart deactivation, inventory reservation, payment collection, and fulfillment. Uses Temporal signals to wait for external events (payment authorization, address submission).

### 4.4 Auction Checkout Workflow

**Owner:** Orders  
**Trigger:** Auction ends with at least one bid  
**Documentation:** See [Orders - Auction Checkout Workflow](https://github.com/Mazaadak/.github/wiki/Orders-Service#52-auction-checkout-workflow)

Attempts checkout with the highest bidder first. If payment fails, cascades to the next bidder. Emits `AuctionInvalidEvent` if all bidders fail.

## 5. Failure Model
- Activity failures are retried automatically by Temporal
- Non-retryable failures trigger compensation
- Compensation runs in reverse order of completed steps
- Workflow state is durable and survives service restarts
- Compensation is retried until success or manual intervention.

If Temporal is unavailable, no new workflows can start,
but in-flight workflows resume once it recovers.

## 6. Service Participation

| Service | Workflows Participated | Role |
|---------|----------------------|------|
| Product Catalog | Listing Creation, Listing Deletion | Owner + activities |
| Auctions | Listing Creation, Listing Deletion, Auction Checkout | Activities |
| Inventory | Listing Creation, Fixed-Price Checkout, Auction Checkout | Activities |
| Orders | Fixed-Price Checkout, Auction Checkout | Owner + activities |
| Cart | Fixed-Price Checkout | Activities |
| Payment | Fixed-Price Checkout, Auction Checkout | Activities |
| User | Fixed-Price Checkout, Auction Checkout | Activities (address lookup) |
| Notifications | Fixed-Price Checkout, Auction Checkout | Event consumer (not activity) |

## 7. Limitations
- **No cross-workflow transactions:** each workflow is independent
- **Compensation is best-effort:** external side effects (emails sent, webhooks fired) cannot be undone
- **Temporal dependency:** platform cannot process multi-service transactions if Temporal is down