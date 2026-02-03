# 1. Overview
The API Gateway is the single entry point for all client requests to the Mazadak platform. It handles routing, authentication, rate limiting, and resilience patterns before forwarding requests to downstream microservices.

**Key responsibilities:**
- Route client requests to appropriate backend (core) services
- Validate JWT tokens and inject user identity headers
- Apply rate limiting per user or IP address
- Provide circuit breaking, retry, and fallback mechanisms
- Handle CORS for browser-based clients

# 2. Routing
All requests are routed to downstream services using path-based predicates and Eureka service discovery.

## 2.1 Route Table
| Path Pattern | Service | Description |
| --- | --- | --- |
| `/auth/**`, `/users/**`, `/address/**`, `/feedback/**` | [User Service](https://github.com/Mazaadak/.github/wiki/Users-Service) | Authentication and user management |
| `/products/**`, `/categories/**` | [Product Catalog](https://github.com/Mazaadak/.github/wiki/Product-Catalog-Service) | Product browsing and categories |
| `/auctions/**` | [Auctions Service](https://github.com/Mazaadak/.github/wiki/Auctions-Service) | Auction listings and bids |
| `/inventories/**` | [Inventory Service](https://github.com/Mazaadak/.github/wiki/Inventory-Service) | Stock management |
| `/orders/**` | [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service) | Order processing and checkout |
| `/api/payments/**`, `/api/onboarding/**` | [Payment Service](https://github.com/Mazaadak/.github/wiki/Payment-Service) | Payment processing |
| `/carts/**` | [Cart Service](https://github.com/Mazaadak/.github/wiki/Cart-Service) | Shopping cart operations |

## 2.2 Service Discovery
Routes use the `lb://` (load-balanced) scheme to dynamically resolve service instances from Eureka. The gateway queries Eureka for available instances and load-balances requests across them.

**Example route:**
```yaml
- id: auction_service
  uri: lb://auctions
  predicates:
    - Path=/auctions/**
```

# 3. Security
The gateway validates JWTs and propagates identity, while authorization decisions (what a user is allowed to do) are enforced by downstream services.

See [Platform - Security](https://github.com/Mazaadak/.github/wiki/Platform---Security-Model) for the broader security model.

## 3.1 JWT Validation
The `JwtAuthGlobalFilter` intercepts all requests and:
1. Extracts the `Authorization: Bearer <token>` header
2. Decodes and validates the JWT signature using the configured secret
3. If valid, extracts the `user-id` claim from the token
4. If invalid or missing, passes the request through without modification
5. Downstream services are responsible for rejecting unauthenticated requests where authentication is required.

**Configuration:**

**Note**: This setup is temporary for development purposes only
- JWT algorithm: HS384 (HMAC with SHA-384)
- Secret: Configured via `security.jwt.secret` (base64-encoded) 

## 3.2 Identity Propagation
Once a JWT is validated, the gateway injects an `X-User-Id` header containing the authenticated user's ID. Downstream services use this header for:
- Resource ownership checks
- Audit logging
- Authorization decisions

**Spoofing prevention:**
The filter removes any preexisting `X-User-Id` headers from incoming requests to prevent client-side spoofing.

## 3.3 CORS Configuration
**Note**: This setup is temporary for development purposes only

The gateway allows cross-origin requests from browser clients:
- **Allowed origins:** All (`*` pattern)
- **Allowed methods:** GET, POST, PUT, DELETE, OPTIONS, PATCH
- **Allowed headers:** All
- **Exposed headers:** `Authorization`, `X-User-Id`
- **Credentials:** Enabled

# 4. Resilience Patterns
The gateway applies circuit breaking, retry, and timeout patterns to all routes for fault tolerance. These patterns protect the platform from cascading failures when downstream services are unhealthy.

**Note**: Thresholds are temporary and are tuned conservatively for development purposes only.

## 4.1 Circuit Breaker
Uses Resilience4j to prevent repeated calls to failing services.

**Configuration:**
- **Type:** Count-based sliding window
- **Window size:** 3 requests
- **Failure threshold:** 100% (all 3 requests must fail)
- **Wait duration (open state):** 30 seconds
- **Half-open state:** 1 permitted call to test recovery
- **Auto-transition:** Enabled (moves from open to half-open after wait duration)

**States:**
- **Closed:** Normal operation, requests pass through
- **Open:** Service is failing, requests fail immediately with fallback
- **Half-Open:** Testing if service has recovered

## 4.2 Retry
Failed requests are automatically retried with exponential backoff.

**Configuration:**
- **Retry attempts:** 3
- **Initial backoff:** 500ms
- **Max backoff:** 4 seconds
- **Backoff factor:** 2x (500ms - 1s - 2s)

## 4.3 Fallback
When circuit breakers open or requests fail after retries, requests are routed to `/fallback`.

**Response:**
```json
{
  "type": "about:blank",
  "title": "Service Unavailable",
  "status": 503,
  "detail": "A downstream service is temporarily unavailable. Please try again later.",
  "instance": "<request path>",
  "timestamp": "<timestamp>"
}
```

## 4.4 Timeouts
- **Response timeout:** 5 seconds
- **Connect timeout:** 5 seconds
- **Time limiter (circuit breaker):** 5 seconds

# 5. Rate Limiting
The gateway uses Redis to enforce per-user and per-IP rate limits, protecting backend services from abuse.

## 5.1 Strategy
- **Authenticated requests:** Rate limited by `X-User-Id` (after JWT validation)
- **Unauthenticated requests:** Rate limited by IP address

**Key format:**
- Authenticated: `user:{userId}`
- Unauthenticated: `ip:{ipAddress}`

## 5.2 Limits
- **Replenish rate:** 20 requests/second
- **Burst capacity:** 40 requests
- **Tokens per request:** 1

This allows users to burst up to 40 requests, then sustains 20 req/s thereafter.

## 5.3 Implementation
Uses Spring Cloud Gateway's built-in `RequestRateLimiter` filter with Redis as the backing store. The `userKeyResolver` bean determines the rate limit key based on request headers.

**Response when limit exceeded:**
<!-- TODO (momen): is this right? -->
```
HTTP 429 Too Many Requests
```

# 6. Setup & Installation
<!-- TODO -->