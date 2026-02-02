# Mazadak - Platform Overview

## What is Mazadak?

Mazadak is a microservices-based e-commerce platform focused on auction-based commerce. Sellers can list products through auctions or fixed-price listings, buyers can bid or purchase directly, and the platform handles the entire transaction lifecycle.

**What it does:**
- Time-bound auctions with bidding and proxy bid support
- Fixed-price product listings with inventory management
- Shopping cart and checkout workflows
- Payment processing via Stripe
- Email notifications for important events


## Core Capabilities

**Auctions:**
- Bidding with proxy bid automation
- Reserve pricing and anti-sniping
- Cascading winner selection if payment fails

**Shopping:**
- Product catalog with categories and ratings
- Shopping cart
- Fixed-price inventory with reservation system

**Platform Infrastrcture:**
- Event-driven architecture (Kafka)
- Distributed workflows (Temporal)
- Centralized config (Spring Cloud Config)
- Service discovery (Eureka)
- API Gateway with JWT auth and rate limiting


## System Architecture

Mazadak is composed of 11 Spring Boot services, supported by Kafka for messaging, Temporal for workflows, and a full observability stack.

**Services:**
- 8 business services (Auctions, Orders, Cart, Inventory, Product Catalog, Payment, Users, Notifications)
- 3 infrastructure services (API Gateway, Eureka, Config Server)
- Kafka for async events
- Temporal for distributed workflows
- Postgres for persistence (Database per-service)
- Observability stack (Prometheus, Grafana, Tempo, Loki)
- External integrations (Stripe, Cloudinary)

**Design principles:**
- Services own their data and communicate via REST + events
- Temporal orchestrates distributed transactions, not events
- Outbox pattern for reliable event delivery
- JWT auth at gateway, authorization per service
- Config externalized to Config Server

See [Architecture Overview](#) <!-- TODO --> for details.

## Repository Structure

The platform is split into multiple repositories to enforce clear ownership boundaries and independent development lifecycles.

**Business Services:**

| Repository | Purpose | Tech |
|------------|---------|------|
| [`auctions`](#) <!-- TODO --> | Auction lifecycle, bidding | Spring Boot, Postgres, Kafka |
| [`orders`](#) <!-- TODO --> | Order processing, checkout workflows | Spring Boot, Postgres, Kafka, Temporal |
| [`cart`](#) <!-- TODO --> | Shopping cart | Spring Boot, Kafka, Postgres |
| [`inventory`](#) <!-- TODO --> | Inventory tracking, reservations | Spring Boot, Postgres, Kafka |
| [`product-catalog`](#) <!-- TODO --> | Products, categories, ratings | Spring Boot, Postgres, Kafka, Temporal |
| [`payment-service`](#) <!-- TODO --> | Payment processing (Stripe) | Spring Boot, Postgres, Kafka, Stripe |
| [`user-service`](#) <!-- TODO --> | Users, auth | Spring Boot, Postgres, Kafka |
| [`notifications`](#) <!-- TODO --> | Email delivery | Spring Boot, Kafka, Thymeleaf |

**Infrastructure Services:**

| Repository | Purpose | Tech |
|------------|---------|------|
| [`gateway`](#) <!-- TODO --> | API Gateway, auth, rate limiting | Spring Cloud Gateway, Resilience4j |
| [`eureka-server`](#) <!-- TODO --> | Service discovery | Spring Cloud Eureka |
| [`config-server`](#) <!-- TODO --> | Config management | Spring Cloud Config |

**Supporting Repositories:**

| Repository | Purpose |
|------------|---------|
| [`common-module`](#) <!-- TODO --> | Shared libraries (exceptions, utilities) published to GitHub Packages |
| [`configs`](#) <!-- TODO --> | YAML configs for all services, read by Config Server |
| [`infrastructure`](#) <!-- TODO --> | Docker Compose files for deployment |
| [`UI`](#) <!-- TODO --> | React frontend |
| [`.github`](#) <!-- TODO --> | Shared GitHub Actions workflows + this wiki |
| [`project-management`](#) <!-- TODO --> | GitHub Project board for tracking work |

**Notes:**
- `common-module` is published to GitHub Packages Maven registry and imported by all services
- `configs` is a Git repo that Config Server reads from
- `infrastructure` contains the Docker Compose setup which is currently the primary deployment setup 
- `.github` is the organization repo that holds shared CI/CD workflows and this wiki

## Deployment

The project is to be deployed with Docker Compose. All services, infra (Postgres, Kafka, Temporal, Eureka, Config Server), and observability (Prometheus, Grafana, Tempo, Loki) run as containers.

- Deployment files are in the `infrastructure` repo
- Docker images published to GitHub Container Registry: `ghcr.io/mazaadak/<service-name>`
- Built automatically via CI/CD on push to main


## Where to Go Next
**Overview:**
- [Architecture Overview](#) <!-- TODO --> - System design and data flows

**Platform:**
- [Eventing Model](#) <!-- TODO --> - Kafka, outbox pattern, event catalog
- [Workflow Orchestration](#) <!-- TODO --> - Temporal workflows
- [Security Model](#) <!-- TODO --> - JWT auth and authorization
- [CI/CD](#) <!-- TODO --> - Build pipelines and deployment

**Services:**
- [Auctions](#) <!-- TODO --> - Bidding, proxy bids, auction lifecycle
- [Orders](#) <!-- TODO --> - Checkout workflows
- [Product Catalog](#) <!-- TODO --> - Products, categories, listings
- [Cart](#) <!-- TODO --> - Shopping cart
- [Inventory](#) <!-- TODO --> - Stock tracking
- [Payment](#) <!-- TODO --> - Stripe integration
- [Users](#) <!-- TODO --> - Auth and user management
- [Notifications](#) <!-- TODO --> - Email delivery
- [API Gateway](#) <!-- TODO --> - Routing, auth, rate limiting
- [Service Discovery](#) <!-- TODO --> - Eureka Service discovery
- [Config Server](#) <!-- TODO --> - Config management

**Contributing:** <!-- TODO -->
- [Getting Started](#) <!-- TODO --> - Local setup
- [Local Development](#) <!-- TODO --> - Running services
- [Coding Standards](#) <!-- TODO --> - Code style

**About:**
- [About the Team](#) <!-- TODO --> - Contributors and maintainers