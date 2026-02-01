# 1. Overview
Authentication is centralized at the API Gateway, while authorization is decentralized per service:

- **API Gateway**: Validates JWT tokens, injects `X-User-Id` header
- **User Service**: Issues access & refresh tokens
- **Downstream Services**: Infer authentication state from `X-User-Id` and enforce authorization locally


# 2. Authentication Flow

## 2.1 Login
**Steps:**
1. Client calls `/auth/login` (user service) with credentials
2. User Service validates & generates tokens:
   - **Access Token**: Short-lived JWT (response body)
   - **Refresh Token**: 7-day HttpOnly cookie (`httpOnly`, `sameSite: Lax`)

## 2.2 Authenticated Requests
**Steps:**
1. Client sends `Authorization: Bearer <token>`
2. Gateway (`JwtAuthGlobalFilter`):
   - Removes any existing `X-User-Id` headers (anti-spoofing)
   - Validates JWT, extracts `user-id` claim
   - Injects `X-User-Id` header
3. Downstream service receives request with `X-User-Id` (or without if invalid/missing token)

**Diagram (Valid Token):**
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Service as Downstream Service
    participant DB as Service Database

    Client->>Gateway: HTTP request + Authorization: Bearer <JWT>

    Gateway->>Gateway: Strip incoming X-User-Id
    Gateway->>Gateway: Validate JWT
    Gateway->>Gateway: Extract user-id claim
    Gateway->>Gateway: Inject X-User-Id header

    Gateway->>Service: Forward request + X-User-Id

    Service->>DB: Fetch resource
    Service->>Service: Ownership check (resource.ownerId == X-User-Id)

    Service-->>Client: 200 OK (authorized)
```

**Diagram (Missing Token):**
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Service as Downstream Service

    Client->>Gateway: HTTP request (no token / invalid token)

    Gateway->>Gateway: Strip incoming X-User-Id
    Gateway->>Gateway: JWT missing or invalid
    Gateway->>Service: Forward request (no X-User-Id)

    Service->>Service: Endpoint requires authentication
    Service-->>Client: 400 (unauthenticated)
```

## 2.3 Token Refresh
**Steps:**
1. Client calls `/auth/refresh` (user service) (refresh token in cookie)
2. User Service validates & generates new tokens
3. Returns new access token + updated refresh token cookie

**Diagram:**
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant UserService as User Service
    participant TokenDB as Token Store

    Client->>Gateway: POST /auth/refresh (HttpOnly cookie)

    Gateway->>Gateway: Strip X-User-Id
    Gateway->>Gateway: No Authorization header
    Gateway->>UserService: Forward request

    UserService->>TokenDB: Validate refresh token
    UserService->>TokenDB: Rotate refresh token

    UserService-->>Gateway: New access token + refreshed cookie
    Gateway-->>Client: Response unchanged
```

## 2.4 Logout
**Steps:**
1. Client calls `/auth/logout` (user service)
2. User Service invalidates refresh token in database
3. Clears refresh token cookie (`maxAge: 0`)

# 3. API Gateway Security Filter

## 3.1 JwtAuthGlobalFilter
**Order**: `-100` (early in filter chain)

**Logic**:
1. Remove any `X-User-Id` headers
2. Extract & validate JWT from `Authorization: Bearer` header
3. If valid: inject `X-User-Id` header
4. If invalid/missing: forward without `X-User-Id`

**Properties**:
- Anti-spoofing: Clients can't fake `X-User-Id`
- Fail-open: Services decide if auth required
- Stateless


# 4. JWT Token Structure

## 4.1 Access Token (JWT)
**Claims**: `sub` (email), `user-id` (UUID), `iss`, `iat`, `exp`

**Algorithm**: HS384  
**Lifespan**: 15-60 min (configurable)  
**Secret**: Base64-encoded, shared between User Service & Gateway

## 4.2 Refresh Token
**Storage**: Database (`Token` entity) + HttpOnly cookie  
**Lifespan**: 7 days  
**Features**: Revocable, one-time use


# 5. Service-Level Security

## 5.1 Authentication
Services check `X-User-Id` header existence:
- If the endpoint requires the user to be authenticated, `@RequestHeader("X-User-Id")` should be included as an endpoint parameter
- If the incoming request is missing the `X-User-Id` header, Spring will automatically return 400 because of binding failure
- Semantically, this represents unauthenticated access

## 5.2 Authorization
Services compare `X-User-Id` against resource ownership:
1. Check `X-User-Id` exists, 400 if missing
2. Retrieve resource
3. Compare `resource.<ownerId>` with `X-User-Id`, 403 if mismatch

JWT claims are used for identity propagation only; authorization decisions are domain-specific and enforced by services.

**Diagram:**
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Service as Downstream Service
    participant DB as Service Database

    Client->>Gateway: Request + Authorization: Bearer <JWT>

    Gateway->>Gateway: Validate JWT
    Gateway->>Gateway: Inject X-User-Id
    Gateway->>Service: Forward request + X-User-Id

    Service->>DB: Fetch resource
    Service->>Service: ownerId != X-User-Id

    Service-->>Client: 403 Forbidden
```

# 6. Trust Model
- External clients are untrusted
- The API Gateway is the single trust boundary
- Downstream services trust `X-User-Id` only if it's guaranteed to be injected by the gateway

# 7. Notes
- In a production setting, the system must be only accessible via the API Gateway; other services have to be inaccessible for the security model to work properly.
- The API Gateway does not block unauthenticated requests; it only annotates requests when authentication succeeds.
