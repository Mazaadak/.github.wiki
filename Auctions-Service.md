# Overview
The auctions service is responsible for handling all auction/bidding-related operations in the Mazadak platform.

# Domain Model
This service models time-bound auctions where users place bids to compete. 

The core domain concepts are **Auction**, **Bid**, and **Proxy Bid**.

## Auction
An auction represents a listing that accepts bids within a specified time window.

### Characteristics & Invariants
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

### Auction States & Lifecycle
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


### Notes
- The auction lifecycle is system-enforced and cannot be bypassed by client input
- `ACTIVE` auctions are locked in this state until their end time to provide fairness guarantees for bidders and disallow seller-side manipulation

## Bid
A Bid represents a monetary offer placed by a user on an auction.

### Characteristics & Invariants
- Belongs to exactly one auction
- Belongs to exactly one bidder
- Has a monetary value and a timestamp
- Is immutable once accepted
- Any placed bid has to exceed the current highest placed bid by at least `bid increment`
- Bids can be placed only on auctions in the `ACTIVE` or `STARTED` states
- Tied bids are ordered by placement time
- A rejected bid must not affect auction state

## Proxy Bid
A Proxy Bid represents a bidder’s intent to automatically place bids on their behalf up to a maximum amount.

A proxy bid is not itself a bid, but a standing instruction that may result in one or more system-generated bids.

### Characteristics & Invariants
Same as normal Bids but with some additional characteristics:
- Has maximum bid amount
- Said maximum amount has to be higher than current highest placed bid
- At most one proxy bid is allowed by bidder per auction
- A proxy bid never exceeds its maximum amount
- Must respect the auction's `bid increment`
- Evaluated deterministically to ensure fairness

### Behavior
<!-- TODO -->

### Notes
- The internal bidding algorithm is an implementation detail and may evolve without affecting domain guarantees

# ERD
## Diagram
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

## Notes
- Auctions persist a reference to the current highest bid for efficient access
- Bids are immutable and append-only
- Soft deletion is used for auctions
- Auctions and bids store idempotency keys which are used to get their associated records from the Idempotency Records table to enforce idempotency

# API
The Auctions Service exposes RESTful APIs for managing auctions, bids, and proxy bids. All endpoints return JSON responses and follow REST conventions.

## Auctions API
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

## Bids API
**Endpoints Summary:**
| Method | Path                                 | Responsibility            |
| ------ | ------------------------------------ | ------------------------- |
| POST   | `/auctions/{auctionId}/bids`         | Place a bid (idempotent)  |
| GET    | `/auctions/{auctionId}/bids`         | Retrieve bids for auction |
| GET    | `/auctions/{auctionId}/bids/highest` | Get highest bid for an auction |
| GET    | `/auctions/bidder/{bidderId}/bids`   | Retrieve bids by bidder   |

## Proxy Bids API
**Endpoints Summary:**
| Method | Path                                          | Responsibility             |
| ------ | --------------------------------------------- | -------------------------- |
| PUT    | `/auctions/{auctionId}/proxy-bids/{bidderId}` | Create or update proxy bid |
| GET    | `/auctions/{auctionId}/proxy-bids/{bidderId}` | Retrieve proxy bid         |
| DELETE | `/auctions/{auctionId}/proxy-bids/{bidderId}` | Delete proxy bid           |

## Idempotency Handling
Some endpoints require a header `Idempotency-Key`, which is used to ensure idempotent operations.

## Security
The Auctions Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](<!-- TODO -->)).

Authorization uses the `X-User-Id` header the API Gateway attaches to the request for resource ownership enforcement.

## Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# Cross-Service Workflows
## Auction Checkout Workflow 
This workflow is owned by the [Orders Service](<!-- TODO -->). 

The Auctions Service's participation in the workflow is as follows:  
- Publishes the event `AuctionEndedEvent` that triggers the Orders Service to start the workflow
- Provides auction top bidders info sorted by bid amount (descending), and timestamp (ascending).

## Listing Creation Workflow
This workflow is owned by the [Product Catalog](<!-- TODO -->).

The Auctions Service's participation in the workflow is as follows:
- The `POST /auctions` endpoint is called to create an auction record in the auctions service
- If the workflow fails, this action is compensated for by calling the `DELETE /auctions/{id}` endpoint

## Listing Deletion Workflow
This workflow is owned by the [Product Catalog](<!-- TODO -->).

The Auctions Service's participation in the workflow is as follows:
- The `GET /auctions/products/{productId}` endpoint is called to retrieve the auction listing associated with the target product
- The `DELETE /auctions/{id}` endpoint is called to delete said auction record
- If the workflow fails, this action is compensated for by calling the `POST /auctions/{auctionId}/restore` endpoint

# Events & Messaging
All events are emitted using the transactional outbox pattern.

## Published Events
- `AuctionStartedEvent`: This event is published when an auction's start date arrives.
- `AuctionEndedEvent`: This event is published when an auction's end date arrives. It also starts the auction checkout workflow.
- `AuctionDeletedEvent`: This event is published when an auction is deleted.

## Consumed Events
- `AuctionInvalidEvent`: This event is published by the [Orders Service](<!-- TODO -->) whenever the auction checkout workflow fails. The Auctions Service moves the associated auction to the `INVALID` state
- `AuctionCompletedEvent`: This event is published by the [Orders Service](<!-- TODO -->) whenever the auction checkout workflow succeeds. The Auctions Service moves the associated auction to the `COMPLETED` state

<!-- 
The product catalog consumes the auction started event to mark the auction as started, which disallows product edit/delete

The product catalog consumes auction ended event to remove that lock

The product catalog consumes auction deleted event to remove the associated auction reference from the listing 
-->

# Concurrency Handling
<!-- TODO Describe concurrency guarantees for bidding and proxy bidding -->

# Setup & Installation
<!-- TODO Local development, configuration, and dependencies -->
