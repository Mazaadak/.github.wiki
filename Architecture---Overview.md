# Architecture Overview

This document provides a high-level view of how Mazadak's microservices architecture works. For detailed information about specific services or platform components, follow the links to their dedicated documentation pages.

# 1. Architectural Style

Mazadak follows a **microservices architecture** with these core principles:

- **Database per service**: Each service owns its data, no shared databases
- **Event-driven communication**: Kafka for async messaging (notifications, read-model updates)
- **Orchestration over choreography**: Temporal workflows for distributed transactions, not event-based sagas
- **Centralized authentication**: JWT validation at API Gateway
- **Decentralized authorization**: Services enforce their own access control
- **Outbox pattern**: Reliable event delivery without distributed transactions

# 2. System Landscape

## 2.1 Service Map
<!-- TODO: diagram should go here -->

## 2.2 Service Inventory

### Business (Core) Services

| Service | Responsibility |
|---------|---------------|
| [User Service](<!-- TODO -->) | Authentication, user accounts, addresses |
| [Product Catalog](<!-- TODO -->) | Products, categories, ratings, listing workflows |
| [Auctions Service](<!-- TODO -->) | Auction lifecycle, bidding, proxy bids |
| [Inventory Service](<!-- TODO -->) | Stock tracking, reservations |
| [Cart Service](<!-- TODO -->) | Shopping cart management |
| [Orders Service](<!-- TODO -->) | Checkout workflows, order management |
| [Payment Service](<!-- TODO -->) | Stripe payment processing |
| [Notifications Service](<!-- TODO -->) | Transactional emails |

### Infrastructure Services

| Service | Responsibility |
|---------|---------------|
| [API Gateway](<!-- TODO -->) | Routing, auth, rate limiting, resilience |
| [Eureka Server](<!-- TODO -->) | Service discovery & registration |
| [Config Server](<!-- TODO -->) | Centralized configuration |

### Platform Components

| Component | Purpose |
|-----------|---------|
| **Temporal** | Distributed workflow orchestration |
| **Kafka** | Event bus for async messaging |
| **Redis** | Rate limiting state |
| **PostgreSQL** | Per-service databases |

# 3. Core Architectural Patterns

## 3.1 Request Flow

All external requests flow through the API Gateway which handles authentication and routing.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Eureka as Eureka Server
    participant Service as Business Service
    participant DB as Service Database

    Client->>Gateway: HTTP Request + JWT
    
    Gateway->>Gateway: Validate JWT
    Gateway->>Gateway: Extract user-id
    Gateway->>Gateway: Inject X-User-Id header
    
    Gateway->>Eureka: Resolve service instance
    Eureka-->>Gateway: Service address
    
    Gateway->>Service: Forward request + X-User-Id
    
    Service->>Service: Enforce authorization
    Service->>DB: Query/update data
    DB-->>Service: Result
    
    Service-->>Gateway: Response
    Gateway-->>Client: Response
```

**Key points:**
- Gateway validates JWT and injects `X-User-Id` header (trusted identity propagation)
- Services trust `X-User-Id` and enforce authorization locally
- Eureka provides service discovery (no hardcoded URLs)
- See [Platform - Security Model](<!-- TODO -->) for details

## 3.2 Service Communication Patterns

### Synchronous (REST)
Services call each other synchronously using OpenFeign clients with Eureka service discovery.

**When used:** Activities within Temporal workflows, direct service queries

**Example:** Orders Service calls Inventory Service to reserve stock during checkout Saga

### Asynchronous (Events)
Services publish events to Kafka topics for two purposes:

1. **Notifications**: Triggering transactional emails
2. **Read-model updates**: Keeping denormalized data in sync

**When used:** Non-blocking operations that don't require immediate response

**Example:** Auction ends, event published, Notifications Service sends winner email

**Important:** Events are not used for distributed transactions. See [Platform - Eventing Model](<!-- TODO -->).

### Workflow (Saga) Orchestration (Temporal)
Multi-service operations requiring consistency and compensation are orchestrated via Temporal workflows.

**When used:** Distributed transactions (checkout, listing creation/deletion)

**Example:** Fixed-price checkout coordinates cart, inventory, payment, and order services

See [Platform - Workflow Orchestration](<!-- TODO -->) for details.

## 3.3 Data Management

**Within Service:** ACID transactions (PostgreSQL)

**Across Services:**
- **Eventual consistency**: Events update read models asynchronously
- **Strong consistency**: Temporal workflows with explicit compensation (Saga pattern)

**Outbox Pattern:** Critical events (auction lifecycle, user registration) use the transactional outbox pattern to guarantee at-least-once delivery.

See [Platform - Eventing Model](<!-- TODO -->) for event catalog.

# 4. Key Workflows

The platform has four major distributed workflows, all orchestrated by Temporal:

| Workflow | Owner | Trigger | Purpose |
|----------|-------|---------|---------|
| **Listing Creation** | Product Catalog | Seller creates product listing | Coordinates product creation, auction/inventory setup | 
| **Listing Deletion** | Product Catalog | Seller deletes listing | Removes auction/inventory before deleting product |
| **Fixed-Price Checkout** | Orders | Buyer checks out cart | Handles cart lock, inventory reservation, payment, order completion |
| **Auction Checkout** | Orders | Auction ends | Attempts checkout with highest bidder, cascades to next if payment fails |

**Workflow characteristics:**
- Single owner service defines workflow logic
- Other services expose activities (idempotent operations)
- Compensation activites run in case of failure
- Signals used for external events (payment authorized, address provided)

Example flow for Fixed-Price Checkout:

```mermaid
graph LR
    A[Buyer initiates<br/>checkout] --> B[Deactivate cart]
    B --> C[Reserve<br/>inventory]
    C --> D[Wait for<br/>payment intent]
    D --> E[Wait for<br/>payment auth]
    E --> F[Confirm<br/>reservations]
    F --> G[Capture<br/>payment]
    G --> H[Clear cart]
    H --> I[Order<br/>complete]
```

If any step fails, compensation runs backward (e.g., release inventory, reactivate cart).

See individual service docs for detailed workflow documentation:
- [Orders - Checkout Workflows](<!-- TODO -->)
- [Orders - Auction Checkout](<!-- TODO -->)
- [Product Catalog - Listing Workflows](<!-- TODO -->)

# 5. Technology Stack

| Layer | Technology |
|-------|-----------|
| **Language & Runtime** | Java 21 |
| **Framework** | Spring Boot 3.x |
| **API & Communication** | REST (Spring Web) & Spring Clout OpenFeign |
| **Service Discovery** | Spring Cloud Netflix Eureka |
| **Config Management** | Spring Cloud Config |
| **API Gateway** | Spring Cloud Gateway |
| **Eventing** | Apache Kafka (Spring Cloud Stream) |
| **Workflow Orchestration** | Temporal |
| **Data Storage** | PostgreSQL (per service) |
| **Rate Limiting** | Redis |
| **Containerization** | Docker, Jib |
| **CI/CD** | GitHub Actions |
| **Container Registry** | GitHub Container Registry (GHCR) |
| **External Integration** | Stripe (payments), Cloudinary (images) |

# 6. Deployment Architecture

Currently deployed using **Docker Compose** for local/dev environments.

All services, databases, and infrastructure run as containers, you can find them in [this organization's GitHub Container Registry](<!-- TODO -->).

**Networking:** All containers run on the same Docker network, services communicate via service names.

**Configuration:** Services pull config from Config Server on startup, which reads from a Git repository.

**CI/CD:** GitHub Actions builds and pushes Docker images on every push to `main`. See [Platform - CI/CD](<!-- TODO -->).

# 7. Security Model

```mermaid
graph LR
    subgraph "Untrusted"
        Client[Client<br/>Browser/Mobile]
    end
    
    subgraph "Trust Boundary"
        Gateway[API Gateway<br/>JWT Validation]
    end
    
    subgraph "Trusted Zone"
        Services[Services<br/>Trust X-User-Id]
    end
    
    Client -->|JWT in Authorization header| Gateway
    Gateway -->|X-User-Id header| Services
```

**Trust model:**
- **Gateway**: Single trust boundary, validates JWTs, injects `X-User-Id`
- **Services**: Trust `X-User-Id` header (only gateway can set it), enforce authorization
- **Clients**: Untrusted, cannot spoof `X-User-Id` (gateway strips any incoming attempts)

**Authentication:** JWT tokens issued by User Service, validated by Gateway

**Authorization:** Each service enforces resource ownership checks (e.g., user can only see their own orders)

See [Platform - Security Model](<!-- TODO -->) for complete details.