# Security Architecture & Vulnerability Audit

> **Document Status**: Complete & Code-Verified  
> **Target Path**: `docs/security.md`  
> **Source Verification Roots**: `/microservices/api-gateway`, `/microservices/auth-service`, `/microservices/user-service`, `/microservices/gig-service`, `/microservices/order-service`, `/microservices/wallet-service`, `/microservices/review-service`, `/microservices/ai-service`, `/microservices/notification-api`

---

## 1. Security Architecture Overview

The Freelance Marketplace employs a **Perimeter-Based Security Architecture** with **Stateless JWT Authentication** and **Downstream Identity Propagation**:

1. **Perimeter Authentication**: The API Gateway intercepts external client traffic, validates the cryptographic signature and expiration of incoming JSON Web Tokens (JWT), and strips invalid requests.
2. **Identity Header Propagation**: Upon successful token validation, the Gateway extracts claims from the JWT payload and injects trusted identity headers (`X-User-Id`, `X-User-Role`, `X-User-Email`, `X-User-Name`) into the downstream HTTP request.
3. **Downstream Role & Ownership Checks**: Downstream domain microservices read these injected headers via `@RequestHeader` annotations and enforce role-based access control (RBAC) and resource ownership rules directly in their service implementation layer.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant GW as API Gateway (:8080)
    participant Auth as Auth Service (:8081)
    participant Downstream as Downstream Service (:8082 - :8086)

    %% Step 1: Authentication
    Client->>GW: POST /auth/login (identifier, password)
    GW->>Auth: Forward to /auth/login
    Auth->>Auth: Verify BCrypt password & account active/blocked status
    Auth->>Auth: JwtUtils.generateToken (claims: userId, role, email)
    Auth-->>Client: 200 OK (JWT Bearer Token)

    %% Step 2: Authenticated Request
    Client->>GW: POST /orders (Authorization: Bearer <token>)
    GW->>GW: JwtService.validateToken (HMAC-SHA256 signature check)
    GW->>GW: Extract claims: userId=10, role=ROLE_CLIENT, email=client@test.com
    GW->>GW: Mutate request: attach X-User-Id, X-User-Role, X-User-Email
    GW->>Downstream: Forward /orders + Injected Identity Headers

    %% Step 3: Authorization
    Downstream->>Downstream: Read @RequestHeader("X-User-Role")
    Downstream->>Downstream: enforceClient: check X-User-Role == ROLE_CLIENT
    Downstream->>Downstream: Check resource ownership (clientId == X-User-Id)
    Downstream-->>GW: 201 Created (OrderResponse)
    GW-->>Client: 201 Created
```

---

## 2. JWT Validation Pipeline

### 2.1 Token Generation & Format
Tokens are issued by the Auth Service upon successful login or registration ([JwtUtils.java:38-54](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/security/JwtUtils.java#L38-L54)):
- **Algorithm**: HMAC-SHA256 (`Jwts.SIG.HS256`, 256-bit symmetric key).
- **Expiration**: 24 hours (`86,400,000 ms`, configured via `jwt.expiration-ms` in [application.yml:25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L25)).
- **Token Claims Payload**:
  - `sub`: Username handle (`user.getUsername()`)
  - `userId`: Numeric database primary key (`user.getId()`, `Long`)
  - `email`: User registered email address (`user.getEmail()`)
  - `role`: Authority string name (`user.getRole().name()`, e.g. `ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN`)
  - `iat`: Epoch issuance timestamp
  - `exp`: Epoch expiration timestamp

### 2.2 Gateway Token Validation
The API Gateway inspects all requests via [JwtAuthenticationFilter.java:22-78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L22-L78):
1. **CORS Bypass**: Allows `OPTIONS` preflight requests through without authentication ([lines 24-26](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L24-L26)).
2. **Public Whitelist Bypass**: Skips JWT enforcement if `isPublic(exchange)` evaluates to `true` and no token is present ([lines 34-37](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L34-L37)):
   - Paths starting with `/auth/register`, `/auth/login`, `/actuator`, `/api/v1/ai` ([lines 84-86](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84-L86)).
   - HTTP `GET` requests on `/categories/**`, `/reviews/**`, `/gigs`, `/gigs/{id}`, `/gigs/freelancer/**`, `/users/freelancers`, and `/users/profile/{id}` ([lines 88-98](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L88-L98)).
3. **Header Parsing & Signature Verification**:
   - Reads `Authorization: Bearer <token>` ([lines 28-32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L28-L32)).
   - Invokes `JwtService.validateToken(token)` ([JwtService.java:26-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/security/JwtService.java#L26-L36)).
   - If token is missing, expired, or signature verification fails against `jwt.secret`, the Gateway halts request processing immediately and returns HTTP `401 Unauthorized` ([JwtAuthenticationFilter.java:40-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L40-L49)).

---

## 3. Header Propagation Mechanism

Upon successful JWT validation, the Gateway mutates the reactive HTTP request before forwarding it across the Spring Cloud Gateway route:

```java
// Source: microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java:59-73
ServerHttpRequest.Builder requestBuilder = exchange.getRequest().mutate();
if (userId != null) {
    requestBuilder.header("X-User-Id", String.valueOf(userId));
}
if (role != null) {
    requestBuilder.header("X-User-Role", role);
}
if (email != null) {
    requestBuilder.header("X-User-Email", email);
}
if (username != null) {
    requestBuilder.header("X-User-Name", username);
}

return chain.filter(exchange.mutate().request(requestBuilder.build()).build());
```

### Injected Downstream Headers
| Header Name | Type | Value Origin | Description |
| :--- | :--- | :--- | :--- |
| `X-User-Id` | `Long` (stringified) | JWT claim `userId` | Primary key database identifier of authenticated user |
| `X-User-Role` | `String` | JWT claim `role` | Authority string (`ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN`) |
| `X-User-Email` | `String` | JWT claim `email` | Registered account email address |
| `X-User-Name` | `String` | JWT claim `sub` | Registered unique username handle |

---

## 4. Downstream Role Checks & Authorization Model

Downstream microservices ([user-service](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/pom.xml), [gig-service](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/pom.xml), [order-service](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/pom.xml), [wallet-service](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/pom.xml), [review-service](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/pom.xml)) do not validate JWT tokens directly. Instead, they extract the injected identity headers in their Spring `@RestController` methods:

```java
// Example from OrderController.java:24-27
@PostMapping
public ResponseEntity<ApiResponse<OrderResponse>> createOrder(
        @Valid @RequestBody CreateOrderRequest request,
        @RequestHeader("X-User-Id") Long authenticatedUserId,
        @RequestHeader("X-User-Role") String authenticatedUserRole
)
```

### 4.1 Programmatic Role Enforcement Pattern
Domain services implement manual assertion helper methods:
- **`enforceClient`**:
  ```java
  // Source: OrderServiceImpl.java:259-263 and ReviewServiceImpl.java:136-140
  private void enforceClient(String userRole, String action) {
      if (userRole == null || !"ROLE_CLIENT".equalsIgnoreCase(userRole)) {
          throw new ForbiddenException("Only clients are permitted to " + action);
      }
  }
  ```
- **`enforceFreelancer`**:
  ```java
  // Source: OrderServiceImpl.java:265-269 and GigServiceImpl.java
  private void enforceFreelancer(String userRole, String action) {
      if (userRole == null || !"ROLE_FREELANCER".equalsIgnoreCase(userRole)) {
          throw new ForbiddenException("Only freelancers are permitted to " + action);
      }
  }
  ```
- **`enforceAdmin`**:
  ```java
  // Source: CategoryServiceImpl.java:68-72
  private void enforceAdmin(String userRole) {
      if (userRole == null || !"ROLE_ADMIN".equalsIgnoreCase(userRole)) {
          throw new ForbiddenException("Only administrators can perform this operation");
      }
  }
  ```

### 4.2 Resource Ownership Verification
In addition to role checks, services verify that the calling user owns the target record:
- **Order Viewing / Cancellation**: Validates that `authenticatedUserId.equals(order.getClientId())`, `authenticatedUserId.equals(order.getFreelancerId())`, or caller is `ROLE_ADMIN` ([OrderServiceImpl.java:89-95, 207-213](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L89-L95)).
- **Order State Transitions (`accept`, `start`, `complete`)**: Strictly checks `order.getFreelancerId().equals(authenticatedUserId)` ([OrderServiceImpl.java:129, 151, 173](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L129)).
- **Review Submission**: Asserts that `order.getClientId().equals(authenticatedUserId)` ([ReviewServiceImpl.java:47-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L47-L49)).
- **Gig Editing / Deletion**: Enforces `gig.getFreelancerId().equals(authenticatedUserId)` ([GigServiceImpl.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/service/impl/GigServiceImpl.java)).
- **Wallet Access**: Validates `authenticatedUserId.equals(targetUserId)` or `ROLE_ADMIN` ([WalletServiceImpl.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/WalletServiceImpl.java)).

---

## 5. Security Gaps & Vulnerabilities Identified in Code

An audit of the codebase reveals several critical security weaknesses, architectural assumptions, and missing defenses:

### Gap 1: Downstream Microservices Lack Spring Security & Trust Unsigned Headers
- **Code Reality**: Only `auth-service` imports `spring-boot-starter-security` ([auth-service/pom.xml:33](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/pom.xml#L33)). None of `user-service`, `gig-service`, `order-service`, `wallet-service`, or `review-service` have Spring Security installed.
- **Vulnerability**: Downstream services operate in an unauthenticated "open door" mode. They perform zero cryptographic signature checks, do not require mTLS, and blindly trust any HTTP header matching `X-User-Id` and `X-User-Role`. If an attacker discovers internal service ports (e.g., `http://localhost:8084` or `http://localhost:8085` in Docker/AWS VPC), they can send raw HTTP requests with arbitrary forged headers (`X-User-Id: 1`, `X-User-Role: ROLE_ADMIN`) and completely bypass authorization.

### Gap 2: Header Spoofing Vulnerability on Gateway Public Endpoints
- **Code Reality**: In [JwtAuthenticationFilter.java:35-37](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L35-L37):
  ```java
  if (isPublic(exchange) && token == null) {
      return chain.filter(exchange);
  }
  ```
- **Vulnerability**: If an external client calls a public endpoint (e.g. `GET /categories` or `GET /users/freelancers`) and attaches custom headers like `X-User-Id: 1` and `X-User-Role: ROLE_ADMIN`, the Gateway does **not** strip or sanitize these incoming headers before forwarding the request downstream. If downstream endpoints combine public and protected logic, spoofed headers pass through intact.

### Gap 3: Default Hardcoded JWT Secret Key in Source Control
- **Code Reality**: The default HMAC-SHA256 secret key is hardcoded across multiple configuration files:
  - `microservices/api-gateway/src/main/resources/application.yml:78`:  
    `jwt.secret: ${JWT_SECRET:404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970}`
  - `microservices/auth-service/src/main/resources/application.yml:24`:  
    `jwt.secret: ${JWT_SECRET:404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970}`
  - `microservices/docker-compose.yml:73, 238` and `microservices/.env.example:25`.
- **Vulnerability**: If an environment is deployed without setting `JWT_SECRET`, any third party with read access to the repository can sign valid tokens containing `role: "ROLE_ADMIN"` and gain full platform administrator privileges.

### Gap 4: Hardcoded Administrator Credentials Seeded at Startup
- **Code Reality**: [AdminDataInitializer.java:23-52](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/config/AdminDataInitializer.java#L23-L52) seeds an administrator user on startup if not already in MySQL:
  - Username: `admin` ([line 26](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/config/AdminDataInitializer.java#L26))
  - Email: `admin@marketplace.com` ([line 25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/config/AdminDataInitializer.java#L25))
  - Password: `Admin@12345` ([line 32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/config/AdminDataInitializer.java#L32))
- **Vulnerability**: These static default credentials expose any freshly deployed instance to immediate takeover unless manually updated in the database.

### Gap 5: Absence of Token Invalidation / Revocation on Logout or Account Suspension
- **Code Reality**: JWT tokens are completely stateless and valid for 24 hours ([JwtUtils.java:25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/security/JwtUtils.java#L25)).
- **Vulnerability**:
  - When an administrator suspends a user via `PATCH /auth/admin/users/{userId}/toggle-block` ([AuthController.java:76](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L76)), the user's previously minted token remains valid at the Gateway for up to 24 hours. The Gateway checks only the signature and timestamp—it does not query the database or an in-memory Redis blacklist.
  - User logout simply clears `localStorage` on the frontend ([apiClient.js:27-28](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/apiClient.js#L27-L28)); the token remains valid if intercepted.

### Gap 6: Completely Unauthenticated Polyglot Services
- **Code Reality**:
  - **AI Service**: In [JwtAuthenticationFilter.java:84](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84), `path.startsWith("/api/v1/ai")` is whitelisted as public. An anonymous caller can execute `POST /api/v1/ai/generate` and `POST /api/v1/ai/task`, consuming Google Gemini API quotas without having an account.
  - **Notification API**: [NotificationsController.cs:7-115](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L7-L115) defines zero authentication filters or authorization attributes. Anyone who can reach port `8088` can query, create, or delete notifications for any user.

### Gap 7: Overly Permissive CORS Configuration
- **Code Reality**: Both the Gateway filter ([CorsConfig.java:17-20](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/config/CorsConfig.java#L17-L20)) and Gateway YAML ([application.yml:56-67](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L56-L67)) set:
  - `allowedOriginPatterns: List.of("*")`
  - `allowCredentials: true`
- **Vulnerability**: Allowing credentials (`Authorization` headers or cookies) in conjunction with wildcard origin patterns exposes the API to Cross-Origin Resource Sharing security risks. Origin patterns should be locked to known frontend domains.

### Gap 8: Sensitive Spring Boot Actuator Endpoints Exposed Publicly
- **Code Reality**: [JwtAuthenticationFilter.java:84](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84) whitelists `path.startsWith("/actuator")` as public.
- **Vulnerability**: Unauthenticated callers can scrape internal operational metrics, JVM statistics, health details, and uptime via `/actuator/health`, `/actuator/metrics`, and `/actuator/info` ([discovery-server application.yml:17-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/discovery-server/src/main/resources/application.yml#L17-L21)).

### Gap 9: Lack of Rate Limiting & Brute-Force Protection
- **Code Reality**: No Spring Cloud Gateway `RequestRateLimiter` or token bucket filter is configured in [application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml).
- **Vulnerability**: Sensitive endpoints such as `POST /auth/login`, `POST /auth/register`, and `POST /api/v1/ai/generate` are completely unprotected against credential stuffing, automated brute-force attacks, and denial-of-service spikes.

---

## 6. Open Questions & Recommendations

1. **Internal Header Sanitization**:
   - *Recommendation*: The API Gateway should explicitly strip any incoming `X-User-*` headers from external client requests before executing the filter chain.
2. **Downstream Service Network Isolation**:
   - *Recommendation*: Ensure Docker Compose and cloud deployment network policies block external ingress to ports `8081`–`8088`, exposing strictly port `8080` (API Gateway).
3. **Distributed Token Invalidation**:
   - *Recommendation*: Introduce a Redis-backed distributed cache to track revoked tokens and blocked user IDs upon logout or administrative action.
4. **Protection for AI Service**:
   - *Recommendation*: Remove `/api/v1/ai` from the public whitelist in [JwtAuthenticationFilter.java:84](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84) so that gig generation requires an authenticated `ROLE_FREELANCER` account.
