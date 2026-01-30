# 1. Overview
The Cart Service is responsible for managing shopping cart operations for users, including adding, updating, and removing items. It supports cart activation/deactivation and provides detailed cart information with product details in the Mazadak platform.

# 2. Domain Model
This service models a user's shopping cart where items can be added, updated, or removed before checkout.

The core domain concepts are **Cart** and **Cart Item**.

## 2.1 Cart
A cart represents a user's collection of products they intend to purchase.

### 2.1.1 Characteristics & Invariants
- Belongs to exactly one user
- Each user has at most one cart
- Has a status that controls whether modifications are allowed
- A cart is automatically created when a user first adds an item
- Cart items cascade with the cart (deletion of cart removes all items)

### 2.1.2 Cart States
**States:**

| State | What it Models |
| --- | --- |
| `ACTIVE` | A cart that accepts modifications (add, update, remove items) |
| `INACTIVE` | A cart that is locked during checkout processing |
| `DELETED` | A cart that has been soft-deleted |

**State Behavior:**

- A new cart starts in the `ACTIVE` state
- An `ACTIVE` cart can be deactivated when checkout begins
- An `INACTIVE` cart cannot be modified until reactivated
- An `INACTIVE` cart can be reactivated after checkout completes or fails
- Cart state transitions are controlled by external workflows (e.g., checkout)

### 2.1.3 Notes
- Cart state enforcement prevents race conditions during checkout
- Only `ACTIVE` carts allow item modifications

## 2.2 Cart Item
A Cart Item represents a product added to a user's cart with a specified quantity.

### 2.2.1 Characteristics & Invariants
- Belongs to exactly one cart
- References exactly one product (by product ID)
- Has a quantity that must be at least 1
- A cart cannot contain duplicate products (unique constraint on cart_id + product_id)
- If quantity is reduced to zero or below, the item is removed from the cart
- Quantity can be increased by adding the same product again

# 3. ERD
## 3.1 Diagram
```mermaid
erDiagram
    CART ||--o{ CART_ITEM : "contains"

    CART {
        UUID cart_id PK
        UUID user_id
        string status
        datetime created_at
        datetime updated_at
        string created_by
        string updated_by
        boolean deleted
    }

    CART_ITEM {
        UUID item_id PK
        UUID cart_id FK
        UUID product_id
        integer quantity
        datetime created_at
        datetime updated_at
        string created_by
        string updated_by
        boolean deleted
    }
```

## 3.2 Notes
- Cart has a unique index on `user_id` to enforce one cart per user
- Cart has an index on `status` for efficient status-based queries
- Cart Item has a unique constraint on `(cart_id, product_id)` to prevent duplicate products
- Cart Item has an index on `cart_id` for efficient cart item retrieval
- Both entities support soft deletion through the `deleted` flag
- Both entities include audit fields (created_at, updated_at, created_by, updated_by) inherited from `BaseEntity`
- Cart items are automatically removed when their parent cart is deleted (orphan removal)

# 4. API
The Cart Service exposes RESTful APIs for managing shopping carts and cart items. All endpoints return JSON responses and follow REST conventions.

## 4.1 Cart Management API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| GET | `/carts` | Retrieve user's cart |
| POST | `/carts/clear` | Remove all items from cart |
| POST | `/carts/activate` | Set cart status to ACTIVE |
| POST | `/carts/deactivate` | Set cart status to INACTIVE |
| GET | `/carts/is-active` | Check if cart is in ACTIVE state |

## 4.2 Cart Items API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/carts/items` | Add item to cart or increment quantity if exists |
| DELETE | `/carts/items/{productId}` | Remove item from cart |
| PUT | `/carts/items/{productId}` | Update item quantity to specific value |
| GET | `/carts/items` | Retrieve all cart items (basic info) |
| PATCH | `/carts/items/reduce/{productId}` | Reduce item quantity by specified amount |
| GET | `/carts/items/detailed` | Retrieve cart items with product details |

## 4.3 Security
The Cart Service does not perform authentication and trusts upstream identity propagation (see [API Gateway](https://github.com/Mazaadak/.github/wiki/API-Gateway))

All endpoints require the `X-User-Id` header for user identification. This header is automatically added by the API Gateway after authentication.

## 4.4 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.

# 5. Cross-Service Workflows

## 5.1 Fixed-Price Checkout Workflow
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service).

The Cart Service's participation in the workflow is as follows:
- The `POST /carts/deactivate` endpoint is called to lock the cart and prevent modifications during checkout
  - Compensated by: `POST /carts/activate`
- The `GET /carts` endpoint is called to retrieve cart items for order creation
- The `POST /carts/clear` endpoint is called to remove all items from the cart after successful checkout
- The `POST /carts/activate` endpoint is called to reactivate the cart after checkout completes (whether successful or failed)

# 6. Concurrency Handling
## 6.1 Isolation Level
The Cart Service uses `READ_COMMITTED` transaction isolation for all write operations to prevent dirty reads and prevent lost updates when multiple operations occur.

## 6.2 Transaction Boundaries
- Each API endpoint operation executes within its own transaction
- Cart and cart item modifications are atomic
- If an operation fails, all changes are rolled back

## 6.3 Notes
- Read-only operations (`getCart`, `getCartItems`) use `@Transactional(readOnly = true)` for optimization
- Cart item lookup is idempotent and safe for concurrent reads
- Cart state transitions are simple and don't require distributed locking

# 7. Setup & Installation
<!-- TODO -->