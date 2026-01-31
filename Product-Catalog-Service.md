# 1. Overview
The Product Catalog service is responsible for managing products, categories, ratings, and product listings in the Mazadak marketplace.

# 2. Domain Model
This service models products that can be listed for sale through different selling mechanisms (auction or fixed-price).

The core domain concepts are **Product**, **Category**, **ProductRating**, and **ProductImage**.

## 2.1 Product
A Product represents an item that a seller wants to sell on the platform.

### 2.1.1 Characteristics & Invariants
- Owned by a single seller
- Belongs to exactly one category
- Has a title, description, and optional price
- Has a type that indicates its listing status
- Can have multiple images and ratings
- Cannot be edited or deleted while an associated auction is active
- Supports soft deletion via `isDeleted` flag
- Once a product has an active listing, concurrent listing creation is prevented

### 2.1.2 Product Types & Lifecycle
**Types:**

| Type | What it Models |
| --- | --- |
| `NONE` | A product that has no associated listing (draft or unlisted state) |
| `AUCTION` | A product listed through an auction mechanism |
| `FIXED` | A product listed at a fixed price with inventory |

**Type Transitions:**

A product begins in the `NONE` state when first created. It has no associated listing and exists only in the catalog.

When a listing is created through the Listing Creation Workflow, the product transitions:
- To `AUCTION` if an auction listing is created
- To `FIXED` if a fixed-price listing with inventory is created

When a listing is deleted through the Listing Deletion Workflow, the product transitions back to `NONE`.

**Listing Lock:**
- When an auction starts (`AuctionStartedEvent`), the product is locked for editing
- When an auction ends (`AuctionEndedEvent`), the product is unlocked
- This prevents modifications to product details while bidders are actively participating

### 2.1.3 Notes
- The product type represents the current listing state, not the product's inherent nature
- A product can transition between types over its lifetime (e.g., auction → none → fixed price)
- Image storage uses external infrastructure (Cloudinary) but the concept of images is domain-relevant

## 2.2 Category
A Category organizes products into a hierarchical classification system.

### 2.2.1 Characteristics & Invariants
- Has a unique name
- Contains multiple products (one-to-many relationship)
- Cannot be deleted if it contains products (enforced by cascade rules)

### 2.2.2 Notes
- Categories provide browsing and filtering capabilities
- Categories are global to the platform, not seller-specific
- Categories are read-only; a client cannot add/remove/update categories, they're set up system-level

## 2.3 ProductRating
A ProductRating represents customer feedback and reviews for a product.

### 2.3.1 Characteristics & Invariants
- Belongs to exactly one product
- Belongs to exactly one user (reviewer)
- Has a numerical rating (1-5) and optional review text
- A user can only submit one rating per product
- Sellers cannot rate their own products
- Deleting a rating is only allowed by the original reviewer

### 2.3.2 Notes
- Ratings contribute to product reputation and influence buyer decisions
- Rating constraints enforce fairness and prevent gaming the system

## 2.4 ProductImage
A ProductImage represents a visual representation of a product.

### 2.4.1 Characteristics & Invariants
- Belongs to exactly one product
- Has a URI pointing to the stored image
- Can be designated as the primary image
- Has a position/order for display purposes
- Maximum of 10 images per product
- Image files are stored externally (Cloudinary), only URIs are persisted

### 2.4.2 Notes
- The concept of product images is domain-relevant (products need visual representation)
- The storage mechanism (Cloudinary, URIs) is an infrastructure concern
- Primary image designation and ordering are domain concepts that affect how products are presented

# 3. ERD
## 3.1 Diagram
```mermaid
    erDiagram
    PRODUCT ||--o{ PRODUCT_IMAGE : "has"
    PRODUCT ||--o{ PRODUCT_RATING : "has"
    PRODUCT }o--|| CATEGORY : "belongs to"
    PRODUCT ||--o| IDEMPOTENCY_RECORD : "has"
    PRODUCT ||--o| PRODUCT_AUCTION : "has"

    PRODUCT {
        UUID product_id PK
        UUID seller_id
        string title
        string description
        decimal price
        string type
        bigint category_id FK
        boolean is_deleted
    }

    CATEGORY {
        bigint category_id PK
        string name
    }

    PRODUCT_IMAGE {
        bigint image_id PK
        UUID product_id FK
        string image_uri
        boolean is_primary
        integer position
    }

    PRODUCT_RATING {
        bigint rating_id PK
        UUID product_id FK
        UUID user_id
        integer rating
        text review_text
    }

    IDEMPOTENCY_RECORD {
        string idempotency_key PK
        UUID product_id FK
        string request_hash
        string status
    }

    PRODUCT_AUCTION {
        UUID id PK
        UUID product_id
        UUID auction_id
        boolean is_active
    }

    OUTBOX_EVENT {
        UUID id PK
        string aggregate_type
        string aggregate_id
        string event_type
        text payload
        boolean processed
    }
```

## 3.2 Notes
- Products are soft-deleted using the `is_deleted` flag
- `IDEMPOTENCY_RECORD` ensures idempotent product creation operations using idempotency keys and request hashes
- `PRODUCT_AUCTION` is a technical coordination table that caches auction state (active/inactive) from the Auctions service to enforce product editing constraints
- `OUTBOX_EVENT` stores events before publishing to Kafka to ensure transactional consistency
- Product images store URIs to externally hosted images (Cloudinary)
- Product ratings enforce one rating per user per product at the application level

# 4. API
The Product Catalog Service exposes RESTful APIs for managing products, categories, ratings, and listings. All endpoints return JSON responses and follow REST conventions.

## 4.1 Products API
**Endpoints Summary:**
| Method | Path                             | Responsibility                              |
| ------ | -------------------------------- | ------------------------------------------- |
| GET    | `/products/{productId}`          | Retrieve product by ID                      |
| GET    | `/products`                      | Search products using filter criteria       |
| GET    | `/products/my-listings`          | Retrieve current user's products            |
| POST   | `/products`                      | Create a new product (idempotent)           |
| PUT    | `/products/{productId}`          | Update product details                      |
| DELETE | `/products/{productId}`          | Delete product (starts Temporal workflow)   |
| POST   | `/products/batch`                | Get multiple products by IDs                |
| POST   | `/products/listings`             | Create a listing (starts Temporal workflow) |
| GET    | `/products/listings/{productId}/status` | Get listing creation workflow status |

## 4.2 Categories API
**Endpoints Summary:**
| Method | Path                      | Responsibility             |
| ------ | ------------------------- | -------------------------- |
| GET    | `/categories`             | Retrieve all categories    |
| GET    | `/categories/{categoryId}`| Retrieve category by ID    |
| POST   | `/categories`             | Create a new category      |
| PUT    | `/categories/{categoryId}`| Update category details    |
| DELETE | `/categories/{categoryId}`| Delete category            |

## 4.3 Ratings API
**Endpoints Summary:**
| Method | Path                               | Responsibility                      |
| ------ | ---------------------------------- | ----------------------------------- |
| POST   | `/products/{productId}/ratings`    | Create a rating (idempotent)        |
| GET    | `/products/{productId}/ratings`    | Retrieve ratings for a product      |
| GET    | `/products/ratings/{ratingId}`     | Retrieve rating by ID               |
| PUT    | `/products/ratings/{ratingId}`     | Update rating                       |
| DELETE | `/products/ratings/{ratingId}`     | Delete rating                       |
| GET    | `/products/ratings/user/{userId}`  | Retrieve ratings by user            |

## 4.4 Idempotency Handling
Some endpoints require an `Idempotency-Key` header, which is used to ensure idempotent operations

The service uses request hashing to detect replay attacks with different payloads using the same idempotency key.

## 4.5 Security
The Product Catalog Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](https://github.com/Mazaadak/.github/wiki/API-Gateway)).

Authorization uses the `X-User-Id` header the API Gateway attaches to the request for resource ownership enforcement.

## 4.6 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# 5. Cross-Service Workflows

## 5.1 Listing Creation Workflow
This workflow is owned by the Product Catalog Service and orchestrates the creation of product listings (auction or fixed-price).

**Trigger:**
Seller initiates listing creation via `POST /products/listings` endpoint

**Steps:**
1. **Validate seller Stripe account** - Call `GET /api/onboarding/get-account/{sellerId}` from [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) to verify seller has connected payment account
   - Throws `ResourceNotFoundException` if no account found
2. **Validate product exists** - Verify product record exists in database
3. **Validate product not deleted** - Assert product `isDeleted = false`
4. **Validate no existing listing** - Ensure product has no active listing
   - Call `GET /auctions/exists/{productId}` from [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) to check for existing auction
   - Call `GET /inventories/exists/{productId}` from [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) to check for existing inventory
5. **Create listing** - Based on listing type:
   - **Auction:** Call `POST /auctions` in [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service)
     - Compensated by: `DELETE /auctions/{id}`
   - **Fixed-Price:** Call `POST /inventories` in [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) and set product `price` field
     - Compensated by: Calling `DELETE /inventories/{productId}` and resetting price to `null`
6. **Update product type** - Set product `type = AUCTION` or `type = FIXED`
   - Compensated by: Setting `type = NONE`

**Compensation:**
Uses Temporal Saga pattern to execute compensating actions in reverse order when failures occur. Failed listing creation results in product remaining in `NONE` state.

**Idempotency:**
Uses workflow ID pattern: `listing-creation-{productId}-{idempotencyKey}`

## 5.2 Listing Deletion Workflow
This workflow is owned by the Product Catalog Service and orchestrates the deletion of product listings.

**Trigger:**
Seller initiates listing deletion via `DELETE /products/{productId}` endpoint

**Steps:**
1. **Fetch product** - Retrieve product record to determine listing `type`
2. **Delete listing** - Based on listing type:
   - **Auction:** Call `DELETE /auctions/{auctionId}` in [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service)
     - Compensated by: `POST /auctions/{auctionId}/restore`
   - **Fixed-Price:** Call `DELETE /inventories/{productId}` in [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service)
     - Compensated by: `POST /inventories/{productId}/restore`
3. **Soft-delete product** - Set product `isDeleted = true`

**Compensation:**
Uses Temporal Saga pattern to execute compensating actions in reverse order when failures occur.

## 5.3 Fixed-Price Checkout Workflow
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service).

**Product Catalog Service Participation:**
- Product information (`price`, `title`, `description`, `productId`, `sellerId`) is retrieved via `POST /products/batch` endpoint when creating orders from cart items
- Product data is captured at order creation time to preserve historical accuracy

# 6. Events & Messaging
## 6.1 Published Events
This service emits no events.

## 6.2 Consumed Events
| Event | Source Service | Trigger | Product Catalog Service Action |
| --- | --- | --- | --- |
| `InventoryDeletedEvent` | [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) | Inventory is deleted | Convert associated product to unlisted state (set product's listing type to `NONE`) |
| `AuctionDeletedEvent` | [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) | Auction is deleted | Convert associated product to unlisted state (set product's listing type to `NONE`) |
| `AuctionStartedEvent` | [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) | Auction starts | Create `ProductAuction` record to cache auction state and lock deletion/modification of product |
| `AuctionEndedEvent` | [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) | Auction ends | Set `ProductAuction` record's `isActive` flag to `false`, unlocking deletion/modification of product |

# 7. Setup & Installation
<!-- TODO Local development, configuration, and dependencies -->
