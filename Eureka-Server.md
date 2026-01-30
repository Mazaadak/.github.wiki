# 1. Overview
The Eureka Server provides service discovery and registration for all microservices in the Mazadak platform. Services register themselves on startup and discover other services dynamically without hardcoded hostnames or ports.

**Port:** 18050

**Note:** For development purposes, only a single Eureka Server instance is deployed.

# 2. Service Registration
All services automatically register with Eureka on startup using configuration from `common-config.yml`:

```yaml
eureka:
  instance:
    prefer-ip-address: true
  client:
    fetch-registry: true
    register-with-eureka: true
    service-url:
      defaultZone: http://localhost:18050/eureka/
```

**Registration details:**
- Service name is derived from `spring.application.name`
- Heartbeat sent every 30 seconds by default
- Instance marked down if 3 consecutive heartbeats fail
- Services are automatically deregistered on graceful shutdown

# 3. Service Discovery
Services discover each other by name rather than hardcoded URLs.

## 3.1 Gateway Routing
The Gateway uses Eureka to resolve service instances:
```yaml
uri: lb://auctions  # Resolves to available auction service instances
```

The `lb://` prefix triggers client-side load balancing across all registered instances.

## 3.2 Service-to-Service Communication
Services use OpenFeign clients with service names:
```java
@FeignClient(name = "user-service")
public interface UserClient {
    @GetMapping("/users/{id}")
    UserResponse getUser(@PathVariable UUID id);
}
```

Eureka resolves `user-service` to actual instance addresses.

# 4. Dashboard
The Eureka dashboard is available at `http://localhost:18050`.

**Features:**
- View all registered service instances
- Instance status (UP, DOWN, STARTING)
- Instance metadata (IP, port, health URL)
- Last heartbeat timestamp

Useful for debugging service communication issues and monitoring instance health.

# 5. Configuration
Eureka Server runs in standalone mode (doesn't register with itself):

```yaml
eureka:
  client:
    fetchRegistry: false
    registerWithEureka: false
```

This configuration prevents the server from trying to discover other Eureka instances.

# 6. Failure Model
Eureka Server is a non-critical dependency at runtime. When the Eureka Server becomes unavailable:

- Existing services continue operating using their locally cached service registry.
- Service-to-service communication continues based on cached instance metadata.
- New service registrations and deregistrations fail until Eureka becomes available again.
- The service registry becomes stale and no longer reflects topology changes (scaling, restarts, failures).
- System behavior degrades gradually as instances restart, scale, or fail.

Upon recovery, services automatically re-register through their regular heartbeat mechanism, and the registry is rebuilt from active service instances without manual intervention.

# 7. Setup & Installation
