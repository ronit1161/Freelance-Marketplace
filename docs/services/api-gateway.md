# API Gateway Specification

> **Service Path**: `microservices/api-gateway/`  
> **Source Verification Root**: `microservices/api-gateway`

---

## 1. Purpose

The **API Gateway** serves as the central reverse proxy, edge security enforcement point, and routing layer for the Freelance Marketplace. Built using Spring Cloud Gateway and reactive Spring WebFlux, it routes client traffic to downstream microservices, verifies incoming JWT signatures, injects authenticated user identity headers (`X-User-Id`, `X-User-Role`, `X-User-Email`), handles CORS preflight requests, and provides centralized error reporting.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Client["React Frontend (:5173)"] -->|HTTP / REST| Gateway["Spring Cloud Gateway (:8080)"]
    Gateway --> CorsFilter["CorsWebFilter"]
    Gateway --> JwtFilter["JwtAuthenticationFilter (Ordered: -1)"]
    Gateway --> Locator["Eureka Discovery Client"]
    Locator --> Eureka["discovery-server (:8761)"]
    Gateway -->|lb://AUTH-SERVICE| Auth["Auth Service (:8081)"]
    Gateway -->|lb://USER-SERVICE| User["User Service (:8082)"]
    Gateway -->|lb://GIG-SERVICE| Gig["Gig Service (:8083)"]
    Gateway -->|lb://ORDER-SERVICE| Order["Order Service (:8084)"]
    Gateway -->|lb://WALLET-SERVICE| Wallet["Wallet Service (:8085)"]
    Gateway -->|lb://REVIEW-SERVICE| Review["Review Service (:8086)"]
    Gateway -->|http://localhost:8000| AISvc["AI Service (:8000)"]
```

---

## 3. Endpoints & Gateway Routes Specification

The gateway does not implement domain controllers; instead, it defines routing rules in [application.yml#L15-L52](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L15-L52):

| Route ID | Path Predicate | Target URI | Routing Strategy | Target Microservice | Authentication Requirement |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`auth-service`** | `Path=/auth/**` | `lb://AUTH-SERVICE` | Eureka Dynamic Load Balancing | Auth Service | Public for `/auth/login`, `/auth/register`, `/auth/validate`; Protected for `/auth/me`, `/auth/admin/**` |
| **`user-service`** | `Path=/users/**` | `lb://USER-SERVICE` | Eureka Dynamic Load Balancing | User Service | Public GET `/users/freelancers`, `/users/profile/{id}`; Protected for `PUT /users/profile` |
| **`gig-service`** | `Path=/gigs/**` | `lb://GIG-SERVICE` | Eureka Dynamic Load Balancing | Gig Service | Public GET `/gigs`, `/gigs/{id}`, `/gigs/freelancer/**`; Protected for `POST`, `PUT`, `DELETE` |
| **`category-route`**| `Path=/categories/**` | `lb://GIG-SERVICE` | Eureka Dynamic Load Balancing | Gig Service | Public GET `/categories/**`; Protected for `POST`, `PUT`, `DELETE` (Admin) |
| **`order-service`** | `Path=/orders/**` | `lb://ORDER-SERVICE` | Eureka Dynamic Load Balancing | Order Service | Protected (All methods require valid JWT token) |
| **`wallet-service`**| `Path=/wallet/**` | `lb://WALLET-SERVICE` | Eureka Dynamic Load Balancing | Wallet Service | Protected (All methods require valid JWT token) |
| **`review-service`**| `Path=/reviews/**` | `lb://REVIEW-SERVICE` | Eureka Dynamic Load Balancing | Review Service | Public GET `/reviews/**`; Protected for `POST`, `DELETE` |
| **`notification-service`** | `Path=/notifications/**` | `lb://NOTIFICATION-SERVICE` | Eureka Dynamic Load Balancing | Notification Service | Protected (All methods require valid JWT token) |
| **`ai-service`** | `Path=/api/v1/ai/**` | `${AI_SERVICE_URL:http://localhost:8000}` | Static HTTP URL Reverse Proxy | AI Service | Public (Whitelisted in JWT filter) |

---

## 4. Security & Filter Pipeline

The gateway executes a custom global filter [JwtAuthenticationFilter.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L17-L107):

1. **CORS Bypass**:
   - `OPTIONS` preflight requests pass through immediately without authentication ([lines 24-26](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L24-L26)).
2. **Public Route Whitelist**:
   - `/auth/register`, `/auth/login`, `/actuator/**`, `/api/v1/ai/**` ([lines 84-86](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84-L86)).
   - HTTP `GET` requests on `/categories/**`, `/reviews/**`, `/gigs`, `/gigs/{id}`, `/gigs/freelancer/**`, `/users/freelancers`, and `/users/profile/{id}` ([lines 88-98](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L88-L98)).
3. **JWT Verification**:
   - Reads `Authorization: Bearer <token>` ([lines 28-32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L28-L32)).
   - Verifies cryptographic signature using `jwt.secret` ([JwtService.java:37-47](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/security/JwtService.java#L37-L47)). Returns `401 Unauthorized` if invalid or expired.
4. **Header Injection (Downstream Request Mutation)**:
   - Extracted JWT claims are injected into headers ([lines 59-73](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L59-L73)):
     - `X-User-Id`: Authenticated user ID (`Long`)
     - `X-User-Role`: Authority string (e.g. `ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN`)
     - `X-User-Email`: User email address
     - `X-User-Name`: Username handle

---

## 5. Entities & Data Models

The API Gateway is **stateless** and does not connect to any database or define JPA entities.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/api-gateway/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L1-L78):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8080` | Gateway HTTP listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L2) |
| `AI_SERVICE_URL` | `http://localhost:8000` | Target URL for AI service route | [application.yml:49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L49) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:72](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L72) |
| `EUREKA_INSTANCE_HOSTNAME` | `localhost` | Gateway hostname in Eureka | [application.yml:74](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L74) |
| `JWT_SECRET` | `404E635266...` (256-bit hex) | HMAC-SHA256 JWT signing key | [application.yml:78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L78) |

---

## 7. Limitations & Open Questions

1. **Unregistered `notification-service` Target**:
   - Route `id: notification-service` targets `lb://NOTIFICATION-SERVICE` ([application.yml:45](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L45)). Because neither .NET notification service registers with Eureka, requests to `/notifications/**` fail with `503 Service Unavailable`.
2. **Missing Rate Limiting**:
   - The Gateway has no RequestRateLimiter filter (e.g., Redis rate limiting) to prevent denial-of-service on public endpoints like `/auth/login` or `/api/v1/ai/generate`.
