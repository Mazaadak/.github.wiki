# 1. Overview
The Users Service is responsible for managing user accounts, authentication, authorization, and user-related operations in the Mazadak platform.

# 2. Domain Model
This service models user accounts with authentication, profile management, address management, and feedback/rating system.

The core domain concepts are **User**, **Role**, **Address**, **Feedback**, and **Token**.

## 2.1 User
A User represents a platform account that can act as a buyer, seller, or both.

### 2.1.1 Characteristics & Invariants
- Has a unique username and email
- Contains personal information (name, phone, birth date, gender, profile picture)
- Has a password (hashed) for authentication
- Can have multiple roles (buyer, seller, admin)
- Can have multiple addresses
- Has an enabled/disabled state (email verification required to enable)
- Can give and receive feedback ratings
- Has an optional "about me" description

### 2.1.2 User Lifecycle
**States:**

| State | What it Models |
| --- | --- |
| Disabled (`enabled = false`) | Newly registered user who has not verified their email |
| Enabled (`enabled = true`) | User with verified email who can fully use the platform |

**Lifecycle:**
1. User registers via `/users/register` - Account created with `enabled = false`
2. OTP sent to user's email for verification
3. User verifies OTP via `/users/verification` - Account transitions to `enabled = true`
4. Enabled user can login and use the platform

### 2.1.3 Notes
- Users implement Spring Security's `UserDetails` interface for authentication
- Email verification is required before users can login
- Users can have multiple roles simultaneously (e.g., both buyer and seller)

## 2.2 Role
A Role represents a set of permissions assigned to users.

### 2.2.1 Characteristics & Invariants
- Has a unique name (e.g., "BUYER", "SELLER", "ADMIN")
- Roles are pre-defined and managed at system level
- Roles are used for authorization and access control

## 2.3 Address
An Address represents a physical address associated with a user for shipping and billing.

### 2.3.1 Characteristics & Invariants
- Belongs to exactly one user
- Contains street, city, state, country, and postal code
- Can be marked as primary address
- A user can have multiple addresses
- Only the address owner can modify or delete their addresses

### 2.3.2 Notes
- Users manage their own address book
- Primary address designation helps users set a default shipping address

## 2.4 Feedback
A Feedback represents a rating and review from one user to another.

### 2.4.1 Characteristics & Invariants
- Has a reviewer (the user giving the feedback)
- Has a reviewed user (the user receiving the feedback)
- Contains a rating (numerical value) and optional feedback text
- Belongs to exactly one reviewer and one reviewed user
- Only the reviewer can modify or delete their own feedback
- Users can give feedback to other users (e.g., buyers rating sellers)

## 2.5 Token
A Token represents authentication/authorization tokens and OTP tokens.

### 2.5.1 Characteristics & Invariants
- Belongs to exactly one user
- Has an expiration date
- Used for refresh tokens and OTP verification
- Automatically removed when user is deleted (cascade)

### 2.5.2 Notes
- Refresh tokens enable JWT token renewal without re-authentication
- OTP tokens are used for email verification and password reset

# 3. ERD
## 3.1 Diagram
```mermaid
erDiagram
    USER ||--o{ TOKEN : "has"
    USER ||--o{ ADDRESS : "has"
    USER ||--o{ FEEDBACK : "gives"
    USER ||--o{ FEEDBACK : "receives"
    USER }o--o{ ROLE : "has"

    USER {
        UUID id PK
        string username
        string first_name
        string last_name
        string email
        string password
        string phone_number
        string profile_picture
        date birth_date
        string gender
        string about_me
        boolean enabled
        datetime created_at
        datetime updated_at
    }

    ROLE {
        UUID id PK
        string name
        datetime created_at
        datetime updated_at
    }

    ADDRESS {
        UUID id PK
        UUID user_profile_id FK
        string street
        string city
        string state
        string country
        string postal_code
        boolean is_primary
        datetime created_at
        datetime updated_at
    }

    FEEDBACK {
        UUID id PK
        UUID reviewer_id FK
        UUID reviewed_id FK
        string feedback
        short rating
        datetime created_at
        datetime updated_at
    }

    TOKEN {
        UUID id PK
        UUID user_id FK
        string token
        datetime expiration_date
        datetime created_at
        datetime updated_at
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
- User-Role relationship is many-to-many via `user-roles` join table
- Addresses, Tokens, and Feedbacks cascade delete when their parent user is deleted
- Feedback has two foreign keys to User: `reviewer_id` and `reviewed_id`
- Passwords are hashed before storage (never stored in plain text)
- Profile pictures are stored as URIs (actual images are stored using Cloudinary)
- `OUTBOX_EVENT` stores events before publishing to Kafka using the transactional outbox pattern

# 4. API
The Users Service exposes RESTful APIs for user management, authentication, addresses, and feedback. All endpoints return JSON responses and follow REST conventions.

## 4.1 Authentication API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/auth/login` | Authenticate user with username/password |
| POST | `/auth/logout` | Logout user and invalidate refresh token |
| POST | `/auth/refresh` | Refresh JWT token using refresh token |
| POST | `/auth/forget-password` | Initiate password reset flow |
| POST | `/auth/verify-otp` | Verify OTP for password reset |
| POST | `/auth/reset-password` | Reset password with token |

### 4.1.1 Login Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant UsersService as Users Service
    participant DB as User Database
    participant TokenStore as Token Store

    Client->>Gateway: POST /auth/login<br/>{username, password}
    Gateway->>UsersService: Forward request
    
    UsersService->>DB: Find user by username/email
    DB-->>UsersService: User entity
    
    UsersService->>UsersService: Verify password (BCrypt)
    UsersService->>UsersService: Check enabled status
    
    alt User not verified
        UsersService-->>Client: 403 Forbidden<br/>{error: "EMAIL_NOT_VERIFIED"}
    else User verified
        UsersService->>UsersService: Generate JWT access token<br/>(15-60 min, HS384)
        UsersService->>UsersService: Generate refresh token
        UsersService->>TokenStore: Store refresh token<br/>(7 days expiration)
        TokenStore-->>UsersService: Stored
        
        UsersService-->>Gateway: 200 OK<br/>{accessToken}<br/>Set-Cookie: refresh_token (HttpOnly)
        Gateway-->>Client: Response unchanged
    end
```

### 4.1.2 Logout Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant UsersService as Users Service
    participant TokenStore as Token Store

    Client->>Gateway: POST /auth/logout<br/>Cookie: refresh_token
    Gateway->>UsersService: Forward request
    
    UsersService->>TokenStore: Delete refresh token
    TokenStore-->>UsersService: Token invalidated
    
    UsersService-->>Gateway: 200 OK<br/>Set-Cookie: refresh_token (maxAge=0)
    Gateway-->>Client: Response unchanged
    
    Note over Client: Refresh token cookie cleared<br/>Client should discard access token
```

### 4.1.3 Forgot Password Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant UsersService as Users Service
    participant DB as User Database
    participant TokenStore as Token Store
    participant OutboxDB as Outbox Event Store
    participant Notifications as Notifications Service

    Client->>Gateway: POST /auth/forget-password<br/>{email}
    Gateway->>UsersService: Forward request
    
    UsersService->>DB: Find user by email
    DB-->>UsersService: User entity
    
    UsersService->>UsersService: Generate 6-digit OTP
    UsersService->>TokenStore: Store OTP token<br/>(expiration time)
    TokenStore-->>UsersService: Stored
    
    UsersService->>OutboxDB: Save ForgotPasswordEvent<br/>{email, otp}
    OutboxDB-->>UsersService: Saved
    
    UsersService-->>Gateway: 200 OK
    Gateway-->>Client: Response unchanged
    
    Note over OutboxDB,Notifications: Transactional outbox pattern
    OutboxDB->>Notifications: Publish ForgotPasswordEvent
    Notifications->>Notifications: Send password reset email with OTP
    
    Client->>Gateway: POST /auth/verify-otp<br/>{email, otp}
    Gateway->>UsersService: Forward request
    
    UsersService->>TokenStore: Validate OTP<br/>(check expiration)
    TokenStore-->>UsersService: Valid
    
    UsersService->>UsersService: Generate reset token (JWT)
    UsersService-->>Gateway: 200 OK<br/>{accessToken: resetToken}
    Gateway-->>Client: Response unchanged
    
    Client->>Gateway: POST /auth/reset-password<br/>{token, newPassword}
    Gateway->>UsersService: Forward request
    
    UsersService->>UsersService: Validate reset token
    UsersService->>DB: Update user password (BCrypt hash)
    DB-->>UsersService: Updated
    
    UsersService->>UsersService: Generate new access & refresh tokens
    UsersService-->>Gateway: 200 OK<br/>{accessToken}<br/>Set-Cookie: refresh_token
    Gateway-->>Client: Response unchanged
```

## 4.2 User Management API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/users/register` | Register new user account |
| POST | `/users/verification` | Verify email with OTP and enable account |
| POST | `/users/new-otp/{email}` | Request new OTP for email verification |
| POST | `/users/get-otp/{email}` | Generate OTP for authenticated user |
| POST | `/users/upload` | Upload user profile picture |
| GET | `/users/{user-id}` | Retrieve user profile |
| PATCH | `/users/{user-id}` | Update user profile |
| DELETE | `/users` | Delete user account |
| GET | `/users/found/{user-id}` | Check if user exists |
| GET | `/users/email/{user-id}` | Get user email by ID |
| POST | `/users/change-password` | Change user password (authenticated) |

### 4.2.1 Registration & Verification Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant UsersService as Users Service
    participant DB as User Database
    participant TokenStore as Token Store
    participant OutboxDB as Outbox Event Store
    participant Notifications as Notifications Service

    Client->>Gateway: POST /users/register<br/>{username, email, password, ...}
    Gateway->>UsersService: Forward request
    
    UsersService->>DB: Check username/email uniqueness
    DB-->>UsersService: Available
    
    UsersService->>UsersService: Hash password (BCrypt)
    UsersService->>DB: Create user<br/>(enabled = false)
    DB-->>UsersService: User created
    
    UsersService->>UsersService: Generate 6-digit OTP
    UsersService->>TokenStore: Store OTP token<br/>(expiration time)
    TokenStore-->>UsersService: Stored
    
    UsersService->>OutboxDB: Save OtpEvent<br/>{email, otp, name}
    OutboxDB-->>UsersService: Saved
    
    UsersService-->>Gateway: 201 Created
    Gateway-->>Client: Response unchanged
    
    Note over OutboxDB,Notifications: Transactional outbox pattern
    OutboxDB->>Notifications: Publish OtpEvent
    Notifications->>Notifications: Send verification email with OTP
    
    Client->>Gateway: POST /users/verification<br/>{email, otp}
    Gateway->>UsersService: Forward request
    
    UsersService->>TokenStore: Validate OTP<br/>(check expiration)
    TokenStore-->>UsersService: Valid
    
    UsersService->>DB: Update user<br/>(enabled = true)
    DB-->>UsersService: Updated
    
    UsersService->>UsersService: Generate JWT access token
    UsersService->>UsersService: Generate refresh token
    UsersService->>TokenStore: Store refresh token
    TokenStore-->>UsersService: Stored
    
    UsersService-->>Gateway: 200 OK<br/>{accessToken}<br/>Set-Cookie: refresh_token
    Gateway-->>Client: Response unchanged
    
    Note over Client: User account now enabled<br/>Can login with credentials
```

## 4.3 Address Management API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| GET | `/address` | Retrieve all addresses for authenticated user |
| POST | `/address` | Add new address |
| PUT | `/address/update/{address-id}` | Update existing address |
| DELETE | `/address/{address-id}` | Delete address |

## 4.4 Feedback API
**Endpoints Summary:**
| Method | Path | Responsibility |
| ------ | ---- | -------------- |
| POST | `/feedback/add` | Add feedback/rating for a user |
| GET | `/feedback/{user-id}` | Get all feedback for a user (paginated) |
| GET | `/feedback/get/{feedback-id}` | Get specific feedback by ID |
| PUT | `/feedback/{feedback-id}` | Update feedback |
| DELETE | `/feedback/{feedback-id}` | Delete feedback |

## 4.5 Security
See [Security Model](https://github.com/Mazaadak/.github/wiki/Platform---Security-Model) for complete authentication and authorization architecture.

**Users Service Responsibilities:**
- Issues JWT access tokens (15-60 min, HS384) with `user-id` claim
- Issues refresh tokens (7 days, HttpOnly cookie) stored in database for revocation
- Validates credentials and rotates refresh tokens (single-use)
- Hashes passwords using BCrypt

**Authorization:**
- Endpoints requiring authentication include `@RequestHeader("X-User-Id")` parameter
- Missing `X-User-Id` returns 400 (unauthenticated)
- Resource ownership verified by comparing `X-User-Id` with resource owner, returns 403 if mismatch

## 4.6 Error Handling
Errors are returned using `application/problem+json`, mapped using Spring's `ProblemDetails` objects.


# 5. Cross-Service Workflows

## 5.1 Auction Checkout Workflow
This workflow is owned by the [Orders Service](https://github.com/Mazaadak/.github/wiki/Orders-Service).

The Users Service's participation in the workflow is as follows:
- The `GET /users/email/{user-id}` endpoint is called to retrieve the auction winner's email address for sending checkout notifications

# 6. Events & Messaging
All events are emitted using the transactional outbox pattern.

## 6.1 Published Events
| Event | Trigger | Purpose |
| --- | --- | --- |
| `OtpEvent` | User registers or requests new OTP | Send email with OTP code for account verification |
| `ForgotPasswordEvent` | User initiates password reset | Send email with OTP code for password reset verification |

## 6.2 Consumed Events
This service does not consume any events.

# 8. Setup & Installation
<!-- TODO -->
