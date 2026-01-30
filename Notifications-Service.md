# 1. Overview
The Notifications service delivers transactional emails to users. Unlike other services, it owns no domain entities and maintains no persistent state. It is purely event-driven infrastructure.

**Key characteristics:**
- Stateless: No database, no persistence layer
- Event-driven: Consumes events from Kafka topics
- Template-based: Renders HTML emails using Thymeleaf
- Asynchronous: Email sending doesn't block event processing
- REST client: Fetches user data from other services via OpenFeign

**Tech stack:**
- Spring Boot 3.5.6 (Java 21)
- Spring Cloud Stream with Kafka
- Spring Mail
- Thymeleaf templating engine
- MailDev for local SMTP

# 2. Email Templates
All email content is rendered using Thymeleaf templates stored in `src/main/resources/templates/`. Templates receive dynamic data from events and external service calls.

| Template | Purpose |
| --- | --- |
| `registrationEmail` | Email verification OTP |
| `forgotPasswordEmail` | Password reset OTP |
| `auctionCheckoutStartedEmail` | Winner checkout reminder |
| `checkoutSuccessfulEmail` | Order confirmation |

# 3. Cross-Service Workflows & Scenarios
The Notifications service participates in workflows by sending emails at key lifecycle points.

## 3.1 User Authentication Flows
Sends OTP emails for registration verification and password resets. Triggered by [User Service](<!-- TODO -->) events.

## 3.2 Auction Lifecycle
Notifies winners to complete checkout.

## 3.3 Order Confirmation
Sends order confirmation emails after successful checkout completion in the [Orders Service](<!-- TODO -->).

# 4. Events & Messaging
## 4.1 Published Events
This service publishes no events.

## 4.2 Consumed Events
| Event | Source Service | Trigger | Action |
| --- | --- | --- | --- |
| `UserRegistrationEvent` | [User Service](<!-- TODO -->) | User registers | Send verification OTP |
| `ForgotPasswordEvent` | [User Service](<!-- TODO -->) | Password reset requested | Send reset OTP |
| `AuctionCheckoutStartedEvent` | [Auctions Service](<!-- TODO -->) | Winner checkout initiated | Remind winner to checkout |
| `CheckoutSuccessfulEvent` | [Orders Service](<!-- TODO -->) | Order completed | Send order confirmation |

All events are consumed via Spring Cloud Stream function bindings defined in `NotificationConfig.java`. Email sending is asynchronous to avoid blocking event consumption.

# 5. Setup & Installation