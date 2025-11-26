# Cart Service 

## 1. Service Description
The Cart Service manages shopping cart operations for users, including adding, updating, and removing items. It supports cart activation/deactivation and provides detailed cart information with product details.

## 2. API Endpoints

### Cart Operations
| Method | Endpoint | Description | Headers | Request Body | Response |
|--------|----------|-------------|---------|--------------|----------|
| GET | `/carts` | Get user's cart | X-User-Id: UUID | - | `CartResponseDTO` |
| GET | `/carts/items` | Get cart items | X-User-Id: UUID | - | `List<CartItemResponseDTO>` |
| GET | `/carts/items/detailed` | Get detailed cart items | X-User-Id: UUID | - | `List<DetailedCartItemResponseDTO>` |
| POST | `/carts/items` | Add item to cart | X-User-Id: UUID | `AddItemRequest` | `CartItemResponseDTO` |
| PUT | `/carts/items/{productId}` | Update item quantity | X-User-Id: UUID | `UpdateItemRequest` | `CartItemResponseDTO` |
| PATCH | `/carts/items/reduce/{productId}` | Reduce item quantity | X-User-Id: UUID | - | `CartItemResponseDTO` |
| DELETE | `/carts/items/{productId}` | Remove item from cart | X-User-Id: UUID | - | 204 No Content |
| POST | `/carts/clear` | Clear cart | X-User-Id: UUID | - | 204 No Content |
| POST | `/carts/activate` | Activate cart | X-User-Id: UUID | - | 204 No Content |
| POST | `/carts/deactivate` | Deactivate cart | X-User-Id: UUID | - | 204 No Content |
| GET | `/carts/is-active` | Check if cart is active | X-User-Id: UUID | - | `Boolean` |

## 3. Sequence Diagrams
### Add Item to Cart
```mermaid
   sequenceDiagram
    participant C as Client
    participant CS as Cart Service
    participant DB as Database

    C->>CS: POST /carts/items
    CS->>DB: Find active cart or create new
    alt Item exists
        CS->>DB: Update quantity
    else New item
        CS->>DB: Add new item
    end
    DB-->>CS: Return updated cart
    CS-->>C: Return cart item
```
### Get Detailed Cart
```mermaid
sequenceDiagram
    participant C as Client
    participant CS as Cart Service
    participant PC as Product Client
    participant DB as Database

    C->>CS: GET /carts/items/detailed
    CS->>DB: Get cart items
    loop For each item
        CS->>PC: Get product details
        PC-->>CS: Return product info
    end
    CS->>CS: Calculate totals
    CS-->>C: Return detailed cart
```
## 4. ER Diagram
```mermaid
erDiagram
    CART ||--o{ CART_ITEM : contains
    CART {
        uuid cart_id PK
        uuid user_id
        string status
        timestamp created_at
        timestamp updated_at
    }
    
    CART_ITEM {
        uuid item_id PK
        uuid cart_id FK
        uuid product_id
        integer quantity
        timestamp created_at
        timestamp updated_at
    }
    
```