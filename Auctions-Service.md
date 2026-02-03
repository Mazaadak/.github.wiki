# 1. Overview
The auctions service is responsible for handling all auction/bidding-related operations in the Mazadak platform.

# 2. Domain Model
This service models time-bound auctions where users place bids to compete. 

The core domain concepts are **Auction**, **Bid**, and **Proxy Bid**.

## 2.1 Auction
An auction represents a listing that accepts bids within a specified time window.

### 2.1.1 Characteristics & Invariants
- Owned by a single seller
- Listed for a single product
- Has a scheduled start and end time
- Progresses through a well-defined lifecycle
- The start times of an auction has to be before the end time
- An auction is in only a single state at any given moment
- Once an auction reaches a terminal state (`CANCELLED`, `COMPLETED`, or `INVALID`), it cannot transition to another state
- Has a starting price, a bid increment, and an optional reserve price.
- The first bid placed must be at least `starting price + bid increment`
- Any subsequent bid must exceed the previous highest bid by at least `bid increment`
- If a reserve price is specified, no bidder will win the auction unless their bid meets or exceeds that reserve price

### 2.1.2 Auction States & Lifecycle
**States:**

| State | What it Models |
| --- | --- |
| `SCHEDULED` | An auction that has not yet started |
|  `STARTED` | An auction that has started but has not yet accepted any bids |
| `ACTIVE` | An auction that has accepted at least one bid |
| `ENDED` | An auction whose end time has been reached |
| `PAUSED` | An auction that has been paused by the seller |
| `CANCELLED` | An auction that has been cancelled by the seller |
| `INVALID` | An auction that has failed checkout |
| `COMPLETED` | An auction that has successfully completed checkout |

**Transition Rules:**

An auction begins in the `SCHEDULED` state as long as its start time is in the future and it has not been cancelled.

When an auction's start time arrives, it transitions to `STARTED` and remains in this state until one of the following occurs:
- The seller pauses it → transitions to `PAUSED`
- The seller cancels it → transitions to `CANCELLED`
- A bid is placed → transitions to `ACTIVE`
- Its end time arrives → transitions to `ENDED`

An `ACTIVE` auction cannot be paused or cancelled. It remains `ACTIVE` for the duration of its runtime and only transitions to `ENDED` when its end time arrives.

A `PAUSED` auction can be:
- Cancelled by the seller → transitions to `CANCELLED`
- Resumed by the seller → transitions back to `STARTED`
- If a `PAUSED` auction's end time arrives, it transitions to `ENDED`

Once an auction reaches the `ENDED` state, it enters the Auction Checkout Workflow <!--TODO--> (see Workflows section). If checkout succeeds, it transitions to `COMPLETED`; otherwise, it transitions to `INVALID`.

The terminal states (`CANCELLED`, `COMPLETED`, and `INVALID`) are final and cannot transition to any other state.


### 2.1.3 Notes
- The auction lifecycle is system-enforced and cannot be bypassed by client input
- `ACTIVE` auctions are locked in this state until their end time to provide fairness guarantees for bidders and disallow seller-side manipulation

## 2.2 Bid
A Bid represents a monetary offer placed by a user on an auction.

### 2.2.1 Characteristics & Invariants
- Belongs to exactly one auction
- Belongs to exactly one bidder
- Has a monetary value and a timestamp
- Is immutable once accepted
- Any placed bid has to exceed the current highest placed bid by at least `bid increment`
- Bids can be placed only on auctions in the `ACTIVE` or `STARTED` states
- Tied bids are ordered by placement time
- A rejected bid must not affect auction state

## 2.3 Proxy Bid
A Proxy Bid represents a bidder’s intent to automatically place bids on their behalf up to a maximum amount.

A Proxy bid is not itself a bid, but a standing instruction that may result in one or more system-generated bids.

### 2.3.1 Characteristics & Invariants
Same as normal Bids but with some additional characteristics:
- Has maximum bid amount
- Said maximum amount has to be higher than current highest placed bid
- At most one proxy bid is allowed by bidder per auction
- A proxy bid never exceeds its maximum amount
- Must respect the auction's `bid increment`
- Evaluated deterministically to ensure fairness

### 2.3.2 Behavior
When a manual/proxy bid is placed or a proxy bid is updated, the system immediately evaluates it against the current auction state and competing proxy bids. The main rule is that a proxy bid always places the minimum valid bid to become the highest bidder.

**Initial Placement:**
- If no other bids exist, the proxy bid places an automatic bid at `starting price + bid increment`.
- If other bids exist, it places a bid at the current highest bid plus `bid increment`, up to its maximum amount.
- The proxy bid only places the minimum necessary bid to become the highest bidder.

**Automatic Bidding:**
- When a competing manual bid or proxy bid is placed/updated, the system checks if any proxy bids can respond.
- If the new bid amount plus `bid increment` is within the proxy bid's maximum, an automatic counter-bid is placed.
- The counter-bid amount is set to the competing bid plus `bid increment`.

**Proxy bids Competition:**
- When two proxy bids compete, they incrementally raise each other until one reaches its maximum.
- The proxy bid with the higher maximum wins, placing a bid at the losing proxy's maximum plus `bid increment`.
- If both proxy bids have equal maximums, the one placed first (earlier timestamp) wins at that maximum amount.

**Termination:**
- A proxy bid stops placing automatic bids once its maximum amount is reached or exceeded.
- It remains in the system but becomes inactive until updated with a higher maximum or deleted.
- Updating a proxy bid's maximum triggers re-evaluation against the current auction state.

### 2.3.3 Notes
- The internal bidding algorithm is an implementation detail and may evolve without affecting domain guarantees

# 3. ERD
## 3.1 Diagram
```mermaid
    erDiagram
    AUCTION ||--o{ BID : "has"
    AUCTION ||--o{ PROXY_BID : "has"
    AUCTION ||--o| BID : "highest_bid"

    AUCTION {
        UUID id PK
        UUID product_id
        UUID seller_id
        string title
        decimal starting_price
        decimal reserve_price
        decimal bid_increment
        Bid highest_bid
        datetime start_time
        datetime end_time
        string status
        UUID idempotency_key
        boolean deleted
    }

    BID {
        UUID id PK
        UUID auction_id FK
        UUID bidder_id
        decimal amount
        string idempotency_key
        datetime created_at
    }

    PROXY_BID {
        UUID id PK
        UUID auction_id FK
        UUID bidder_id
        decimal max_amount
        datetime created_at
        datetime updated_at
    }

    IDEMPOTENCY_RECORD {
        UUID idempotency_key PK
        boolean processed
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
- Auctions persist a reference to the current highest bid for efficient access
- Bids are immutable and append-only
- Soft deletion is used for auctions
- Auctions and bids store idempotency keys which are used to get their associated records from the Idempotency Records table to enforce idempotency

# 4. API
The Auctions Service exposes RESTful APIs for managing auctions, bids, and proxy bids. All endpoints return JSON responses and follow REST conventions.

## 4.1 Auctions API
**Endpoints Summary:**
| Method | Path                             | Responsibility                        |
| ------ | -------------------------------- | ------------------------------------- |
| GET    | `/auctions/{id}`                 | Retrieve auction by ID                |
| GET    | `/auctions`                      | Search auctions using filter criteria |
| POST   | `/auctions`                      | Create a new auction (idempotent)     |
| PUT    | `/auctions/{id}`                 | Update auction details                |
| DELETE | `/auctions/{id}`                 | Soft-delete an auction                |
| POST   | `/auctions/{id}/cancel`          | Cancel an active auction              |
| POST   | `/auctions/{id}/pause`           | Pause an auction                      |
| POST   | `/auctions/{id}/resume`          | Resume a paused auction               |
| GET    | `/auctions/products/{productId}` | Retrieve auction by product           |
| GET    | `/auctions/exists/{productId}`   | Check if auction exists for product   |
| POST   | `/auctions/{auctionId}/restore`  | Undoes auction deletion               |

## 4.2 Bids API
**Endpoints Summary:**
| Method | Path                                 | Responsibility            |
| ------ | ------------------------------------ | ------------------------- |
| POST   | `/auctions/{auctionId}/bids`         | Place a bid (idempotent)  |
| GET    | `/auctions/{auctionId}/bids`         | Retrieve bids for auction |
| GET    | `/auctions/{auctionId}/bids/highest` | Get highest bid for an auction |
| GET    | `/auctions/bidder/{bidderId}/bids`   | Retrieve bids by bidder   |

## 4.3 Proxy Bids API
**Endpoints Summary:**
| Method | Path                                          | Responsibility             |
| ------ | --------------------------------------------- | -------------------------- |
| PUT    | `/auctions/{auctionId}/proxy-bids/{bidderId}` | Create or update proxy bid |
| GET    | `/auctions/{auctionId}/proxy-bids/{bidderId}` | Retrieve proxy bid         |
| DELETE | `/auctions/{auctionId}/proxy-bids/{bidderId}` | Delete proxy bid           |

## 4.4 Idempotency Handling
Some endpoints require a header `Idempotency-Key`, which is used to ensure idempotent operations.

## 4.5 Security
The Auctions Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](https://github.com/Mazaadak/.github/wiki/API-Gateway)).

Authorization uses the `X-User-Id` header the API Gateway attaches to the request for resource ownership enforcement.

## 4.6 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# 5. Cross-Service Workflows
## 5.1 Auction Checkout Workflow 
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service). 

The Auctions Service's participation in the workflow is as follows:  
- Publishes the event `AuctionEndedEvent` that triggers the Orders Service to start the workflow
- Provides auction top bidders info sorted by bid amount (descending), and timestamp (ascending).

## 5.2 Listing Creation Workflow
This workflow is owned by the [Product Catalog](<!-- TODO -->).

The Auctions Service's participation in the workflow is as follows:
- The `POST /auctions` endpoint is called to create an auction record in the auctions service
- If the workflow fails, this action is compensated for by calling the `DELETE /auctions/{id}` endpoint

## 5.3 Listing Deletion Workflow
This workflow is owned by the [Product Catalog](<!-- TODO -->).

The Auctions Service's participation in the workflow is as follows:
- The `GET /auctions/products/{productId}` endpoint is called to retrieve the auction listing associated with the target product
- The `DELETE /auctions/{id}` endpoint is called to delete said auction record
- If the workflow fails, this action is compensated for by calling the `POST /auctions/{auctionId}/restore` endpoint

# 6. Events & Messaging
All events are emitted using the transactional outbox pattern.

## 6.1 Published Events
| Event | Trigger | Purpose |
| --- | --- | --- |
| `AuctionStartedEvent` | Auction's start date arrives | Notify other services that auction has started |
| `AuctionEndedEvent` | Auction's end date arrives | Notify other services that auction has ended and trigger auction checkout workflow |
| `AuctionDeletedEvent` | Auction is deleted | Notify other services that auction has been deleted |

## 6.2 Consumed Events
| Event | Source Service | Trigger | Auctions Service Action |
| --- | --- | --- | --- |
| `AuctionInvalidEvent` | [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) | Auction checkout workflow fails | Move associated auction to `INVALID` state |
| `AuctionCompletedEvent` | [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) | Auction checkout workflow succeeds | Move associated auction to `COMPLETED` state |

<!-- 
The product catalog consumes the auction started event to mark the auction as started, which disallows product edit/delete

The product catalog consumes auction ended event to remove that lock

The product catalog consumes auction deleted event to remove the associated auction reference from the listing 
-->

# 7. Concurrency Handling
## 7.1 Locking Strategy

**Pessimistic Write Locking** is applied when retrieving auctions for modification through the `AuctionRepository::findByIdForUpdate()` repository method. This acquires an exclusive database-level lock that:
- Prevents concurrent transactions from reading or modifying the same auction until the lock is released
- Ensures only one bid can be processed at a time per auction
- Eliminates race conditions where multiple bids could violate the `bid increment` rule

**Design Rationale:** 

Pessimistic locking was chosen because:
- Bid placement is inherently a modification operation where conflicts are the norm, not the exception
- Ensuring bid rules (increments, reserve prices) are enforced atomically is more critical than maximizing concurrent writes
- Locks are acquired upfront rather than discovering conflicts at commit time, reducing retry complexity

## 7.2 Transaction Boundaries

**Single Transaction Scope:**

Bid placement, proxy bid evaluation, and related auction updates occur within a single database transaction. This guarantees:
- Atomic state changes across multiple entities (auction, bids, proxy bids)
- Consistent event generation through the transactional outbox pattern
- No partial updates if any validation or business rule fails

**Scheduled Jobs:** Auction state transitions (e.g., SCHEDULED → STARTED, ACTIVE → ENDED) are processed by scheduled jobs that process each auction in a **separate transaction** to limit lock duration and prevent cascading failures

## 7.3 Notes

**Indexes:** Strategic indexes on `(auction_id, amount DESC, created_at ASC)` in the `bids` table optimize the frequent queries for highest bids and proxy bid evaluation, reducing lock contention by minimizing query execution time.

# 8. Setup & Installation
<!-- TODO Local development, configuration, and dependencies -->
