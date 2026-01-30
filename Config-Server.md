# 1. Overview
The Config Server provides centralized configuration management for all microservices in the Mazadak platform. It serves configuration files from a Git repository, allowing services to retrieve their settings at startup without hardcoding environment-specific values.

**Key responsibilities:**
- Serve configuration files to all microservices
- Pull latest config from Git repository
- Support environment-specific profiles (default, dev, prod)
- Provide configuration refresh capabilities
- Encrypt sensitive configuration values

# 2. Configuration Architecture
## 2.1 Service Configuration Loading
Services import configuration from the Config Server at startup using:
```yaml
spring:
  config:
    import: optional:configserver:http://localhost:18071
```

The `optional:` prefix allows services to start even if the Config Server is unavailable (falls back to local application.yml).

## 2.2 Configuration Hierarchy
Configuration is loaded in the following order (later values override earlier ones):
1. `common-config.yml` - Shared by all services
2. `{service-name}.yml` - Service-specific default configuration
3. `{service-name}-{profile}.yml` - Profile-specific overrides (e.g., `user-service-dev.yml`)

## 2.3 Common Configuration
The `common-config.yml` file provides shared settings for:
- Kafka bootstrap servers
- Eureka service discovery
- Actuator endpoints
- Health checks and probes
- Distributed tracing (OpenTelemetry with W3C propagation)
- Log pattern with trace/span IDs

Services import this file using:
```yaml
spring:
  config:
    import: "common-config.yml"
```

**Note:** Importing `common-config.yml` is optional; with the current setup, all services are configured to import it.

# 3. Git Backend
The Config Server uses a Git repository as its configuration source.

**Repository details:**
- You can find the repository [here](https://github.com/Mazaadak/mazaadak-configs.git).
- Clone strategy: Clone on start with force pull
- Timeout: 30 seconds

**Behavior:**
- Clones repository on server startup
- Force pulls to ensure latest configuration
- SSL validation disabled for development
- Changes pushed to the repository are available to services after restart or refresh

# 4. Configuration Files
All configuration files are stored in the [mazadak-configs](https://github.com/Mazaadak/mazaadak-configs) repository.

## 4.1 Naming Convention
Files must follow the pattern: `{spring.application.name}-{profile}.yml`
- Without profile suffix: Loaded with default profile
- With profile suffix: Loaded when specific profile is active

## 4.2 Configuration File Inventory
| File | Purpose |
| --- | --- |
| `common-config.yml` | Shared configuration (Kafka, Eureka, observability) |
| `gateway.yml` | Gateway routing, resilience, rate limiting |
| `auctions.yml` | Auctions service configuration |
| `cart-service.yml` | Cart service configuration |
| `inventory-service.yml` | Inventory service configuration |
| `notifications-service.yml` | Notifications service configuration |
| `orders.yml` | Orders service configuration |
| `payment.yml` | Payment service configuration |
| `product-catalog.yml` | Product catalog configuration |
| `user-service.yml` | User service default configuration |
| `user-service-dev.yml` | User service development overrides |
| `eurekaserver.yml` | Eureka server configuration |

# 5. API
The Config Server exposes endpoints for configuration retrieval and encryption.

## 5.1 Configuration Retrieval API
**Endpoints Summary:**
| Method | Path | Responsibility |
| --- | --- | --- |
| GET | `/{application}/{profile}` | Retrieve configuration for service |
| GET | `/{application}/{profile}/{label}` | Retrieve configuration from specific Git branch |

**Path parameters:**
- `application`: Service name (e.g., `gateway`, `auctions`)
- `profile`: Active profile (e.g., `default`, `dev`, `prod`)
- `label`: Git branch or tag (defaults to `main`)

**Examples:**
- `GET /gateway/default`
- `GET /user-service/dev`
- `GET /auctions/default/main`

## 5.2 Encryption API
**Endpoints Summary:**
| Method | Path | Responsibility |
| --- | --- | --- |
| POST | `/encrypt` | Encrypt a plaintext value |
| POST | `/decrypt` | Decrypt an encrypted value |

# 6. Configuration Encryption
The Config Server supports symmetric encryption for sensitive configuration values.

**Note:** This setup is temporary for development purposes only.

## 6.1 Encryption Key
Configured via:
```yaml
encrypt:
  key: "57CD4EC2CEE43229E4CFAE6B18BA5"
```

## 6.2 Encrypting Values
Use the `/encrypt` endpoint to encrypt sensitive values:
```bash
curl -X POST http://localhost:18071/encrypt -d "my-secret-value"
```

Returns:
```
{cipher}AQA7gF3x8...encrypted-value
```

## 6.3 Using Encrypted Values
Place encrypted values in configuration files with the `{cipher}` prefix:
```yaml
spring:
  datasource:
    password: "{cipher}AQA7gF3x8...encrypted-value"
```

The Config Server automatically decrypts these values when serving configuration to clients.

## 6.4 Decrypting Values
Use the `/decrypt` endpoint to decrypt values:
```bash
curl -X POST http://localhost:18071/decrypt -d "{cipher}AQA7gF3x8...encrypted-value"
```

# 7. Setup & Installation
<!-- TODO -->