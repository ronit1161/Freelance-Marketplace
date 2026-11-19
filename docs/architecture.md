# Freelance Marketplace — System Architecture

> **Document Status**: Complete & Code-Verified  
> **Target Path**: `docs/architecture.md`  
> **Source Verification Roots**: `/microservices`, `/frontend`, `/backend`, `docs/00-inventory.md`

---

## 1. Executive Summary

The **Freelance Marketplace** is an enterprise-grade, polyglot microservices platform that facilitates freelance digital service contracts, payments protected by a zero-loss financial escrow invariant, user profiles, ratings, and AI-assisted gig creation.

The repository accommodates both a legacy Spring Boot monolithic backend ([backend/](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/backend/pom.xml)) and a decoupled **Polyglot Microservices Architecture** ([microservices/](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/pom.xml)) employing a **Database-Per-Service** isolation model.

---

## 2. Mermaid Component Diagram

The following component diagram illustrates the high-level architecture, container boundaries, service discovery mechanism, inter-service HTTP/OpenFeign communication channels, and dedicated databases:

```mermaid
graph TD
    Client["React Frontend (:5173)"] -->|HTTP / REST| Gateway["Spring Cloud API Gateway (:8080)"]

    subgraph Service Discovery
        Eureka["Eureka Discovery Server (:8761)"]
    end

    subgraph Edge & Security
        Gateway
    end

    subgraph Java Microservices
        Auth["Auth Service (:8081)"]
        User["User Service (:8082)"]
        Gig["Gig Service (:8083)"]
        Order["Order Service (:8084)"]
        Wallet["Wallet Service (:8085)"]
        Review["Review Service (:8086)"]
    end

    subgraph Polyglot Services
        AISvc["AI Service (:8000)"]
        NotifApi[".NET 8 Notification API (:8088)"]
        NotifSvc[".NET 8 Notification Skeleton (:8087)"]
    end

    subgraph Databases
        AuthDB[("freelance_auth_db (MySQL)")]
        UserDB[("freelance_user_db (MySQL)")]
        GigDB[("freelance_gig_db (MySQL)")]
        OrderDB[("freelance_order_db (MySQL)")]
        WalletDB[("freelance_wallet_db (MySQL)")]
        ReviewDB[("freelance_review_db (MySQL)")]
        NotifStore[("In-Memory Store (ConcurrentDictionary)")]
    end

    subgraph External
        Gemini["Google Gemini 2.0 Flash"]
    end

    subgraph Legacy Monolith
        Mono["Monolith Backend (:8089)"]
        MonoDB[("freelance_marketplace (MySQL)")]
        Mono --> MonoDB
    end

    %% Gateway Routing
    Gateway -->|lb://AUTH-SERVICE| Auth
    Gateway -->|lb://USER-SERVICE| User
    Gateway -->|lb://GIG-SERVICE| Gig
    Gateway -->|lb://ORDER-SERVICE| Order
    Gateway -->|lb://WALLET-SERVICE| Wallet
    Gateway -->|lb://REVIEW-SERVICE| Review
    Gateway -->|http://localhost:8000| AISvc

    %% Service Discovery Registration
    Auth -.->|Register| Eureka
    User -.->|Register| Eureka
    Gig -.->|Register| Eureka
    Order -.->|Register| Eureka
    Wallet -.->|Register| Eureka
    Review -.->|Register| Eureka
    Gateway -.->|Locate| Eureka

    %% Inter-Service Feign Calls
    Auth -->|UserClient POST /users/internal/init| User
    Order -->|GigClient GET /gigs/{id}| Gig
    Order -->|WalletClient POST /wallet/escrow/*| Wallet
    Review -->|OrderClient GET /orders/{id}| Order

    %% AI Integration
    AISvc -->|GenAI SDK| Gemini

    %% Database Attachments
    Auth --> AuthDB
    User --> UserDB
    Gig --> GigDB
    Order --> OrderDB
    Wallet --> WalletDB
    Review --> ReviewDB
    NotifApi --> NotifStore
```

---

## 3. API Gateway Routing Table

The routing table below is taken directly from the Spring Cloud Gateway configuration file in [microservices/api-gateway/src/main/resources/application.yml#L15-L52](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L15-L52):

| Route ID | Path Predicate | Target URI | Protocol / Dispatch Mode | Target Service Description | Access Control / Auth Filter |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`auth-service`** | `Path=/auth/**` | `lb://AUTH-SERVICE` | Eureka Dynamic Load Balancing | User registration, login, token validation, admin user controls | Public (`/auth/login`, `/auth/register`); Protected (`/auth/me`, `/auth/admin/**`) |
| **`user-service`** | `Path=/users/**` | `lb://USER-SERVICE` | Eureka Dynamic Load Balancing | Freelancer & Client profiles, bio, skills, and internal profile seeding | Public GET (`/users/freelancers`, `/users/profile/{id}`); Protected (`/users/profile`, `PUT`) |
| **`gig-service`** | `Path=/gigs/**` | `lb://GIG-SERVICE` | Eureka Dynamic Load Balancing | Marketplace gig listings, search, freelancer gig queries | Public GET (`/gigs`, `/gigs/{id}`, `/gigs/freelancer/**`); Protected (`POST`, `PUT`, `DELETE`) |
| **`category-route`** | `Path=/categories/**` | `lb://GIG-SERVICE` | Eureka Dynamic Load Balancing | Category taxonomy and administrative category management | Public GET (`/categories`, `/categories/{id}`); Protected (`POST`, `PUT`, `DELETE` - Admin) |
| **`order-service`** | `Path=/orders/**` | `lb://ORDER-SERVICE` | Eureka Dynamic Load Balancing | Order creation, status transitions (`accept`, `start`, `complete`, `cancel`) | Protected (Client & Freelancer roles) |
| **`wallet-service`** | `Path=/wallet/**` | `lb://WALLET-SERVICE` | Eureka Dynamic Load Balancing | User wallet balances, deposits, escrow locks, releases, and transaction history | Protected (Client & Freelancer roles) |
| **`review-service`** | `Path=/reviews/**` | `lb://REVIEW-SERVICE` | Eureka Dynamic Load Balancing | Rating and review submissions for completed orders | Public GET (`/reviews/**`); Protected (`POST /reviews`, `DELETE /reviews/{id}`) |
| **`notification-service`** | `Path=/notifications/**` | `lb://NOTIFICATION-SERVICE` | Eureka Dynamic Load Balancing *(Fails: not registered in Eureka)* | Notification inbox queries and read-status updates | Protected (JWT required) |
| **`ai-service`** | `Path=/api/v1/ai/**` | `${AI_SERVICE_URL:http://localhost:8000}` | Direct HTTP Reverse Proxy | Gemini 2.0 Flash automated gig generator and fallback engine | Public (`/api/v1/ai/health`, `/api/v1/ai/generate`, `/api/v1/ai/task`) |

### 3.1 Gateway Security & Identity Header Injection
The gateway implements a global reactive filter [JwtAuthenticationFilter.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L17-L78):
1. **Public Whitelist Bypass**:
   - Skips authentication for `/auth/login`, `/auth/register`, `/actuator/**`, `/api/v1/ai/**` ([lines 84-86](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84-L86)).
   - Skips authentication for HTTP `GET` requests on `/categories/**`, `/reviews/**`, `/gigs/**`, `/users/freelancers`, and `/users/profile/{id}` ([lines 88-98](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L88-L98)).
2. **Cryptographic Validation**:
   - Validates HMAC-SHA256 signature and expiration using `jwt.secret` ([application.yml:78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L78)).
3. **Downstream Header Mutation**:
   - Injects authenticated user context into downstream request headers ([lines 60-72](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L60-L72)):
     - `X-User-Id`: Extracted user database ID (`Long`).
     - `X-User-Role`: Extracted user authority (`ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN`).
     - `X-User-Email`: Extracted user email address (`sub`).
     - `X-User-Name`: Extracted username.

### 3.2 Global Cross-Origin Resource Sharing (CORS)
Configured in [application.yml#L53-L68](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L53-L68):
- **Allowed Origins**: `*` (via `allowedOriginPatterns`)
- **Allowed Methods**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`
- **Allowed Headers**: `*`
- **Allow Credentials**: `true`
- **Header Deduplication**: `DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials Access-Control-Allow-Methods Access-Control-Allow-Headers, RETAIN_FIRST` ([line 10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L10)).

---

## 4. Microservices Component Specifications

### 4.1 Core Infrastructure Components

#### Discovery Server (`microservices/discovery-server/`)
- **Language / Framework**: Java 21, Spring Boot 3.3.5, Spring Cloud Netflix Eureka Server ([pom.xml:17-20](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/discovery-server/pom.xml#L17-L20)).
- **Port**: `8761` ([application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/discovery-server/src/main/resources/application.yml#L2)).
- **Database**: None (In-memory registry).
- **Primary Responsibility**: Maintains heartbeat and instance registry for Spring Cloud microservices.

#### API Gateway (`microservices/api-gateway/`)
- **Language / Framework**: Java 21, Spring Boot 3.3.5, Spring Cloud Gateway (Reactive WebFlux) ([pom.xml:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/pom.xml#L18)).
- **Port**: `8080` ([application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L2)).
- **Database**: None (Stateless proxy).
- **Primary Responsibility**: Central entrypoint, JWT authentication, downstream header injection, route proxying.

---

### 4.2 Domain Microservices (Java 21 / Spring Boot 3.3.5)

| Service Name | Port Config | Database Config | Primary Entity | Outbound OpenFeign Clients |
| :--- | :--- | :--- | :--- | :--- |
| **`auth-service`** | `8081` ([app.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L2)) | `freelance_auth_db` ([app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8)) | `AuthUser` ([AuthUser.java:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/entity/AuthUser.java#L18)) | `UserClient` $\to$ `USER-SERVICE` `POST /users/internal/init` ([UserClient.java:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/client/UserClient.java#L12)) |
| **`user-service`** | `8082` ([app.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L2)) | `freelance_user_db` ([app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L8)) | `UserProfile` ([UserProfile.java:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/entity/UserProfile.java#L18)) | None |
| **`gig-service`** | `8083` ([app.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L2)) | `freelance_gig_db` ([app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L8)) | `Gig` ([Gig.java:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/entity/Gig.java#L18)), `Category` ([Category.java:14](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/entity/Category.java#L14)) | None |
| **`order-service`** | `8084` ([app.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L2)) | `freelance_order_db` ([app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L8)) | `Order` ([Order.java:17](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/entity/Order.java#L17)) | `GigClient` $\to$ `GIG-SERVICE` `GET /gigs/{id}` ([GigClient.java:13](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/client/GigClient.java#L13)); `WalletClient` $\to$ `WALLET-SERVICE` `POST /wallet/escrow/*` ([WalletClient.java:15](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/client/WalletClient.java#L15)) |
| **`wallet-service`** | `8085` ([app.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L2)) | `freelance_wallet_db` ([app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L8)) | `Wallet` ([Wallet.java:16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Wallet.java#L16)), `Escrow` ([Escrow.java:16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Escrow.java#L16)), `WalletTransaction` ([WalletTransaction.java:16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/WalletTransaction.java#L16)) | None |
| **`review-service`** | `8086` ([app.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L2)) | `freelance_review_db` ([app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L8)) | `Review` ([Review.java:16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/entity/Review.java#L16)) | `OrderClient` $\to$ `ORDER-SERVICE` `GET /orders/{id}` ([OrderClient.java:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/client/OrderClient.java#L12)) |

---

### 4.3 Polyglot Services

#### AI Service (`microservices/ai-service/`)
- **Language / Framework**: Python 3.11+, FastAPI, Uvicorn, Google GenAI SDK (`google-genai`) ([requirements.txt:1-8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/requirements.txt#L1-L8)).
- **Port**: `8000` ([app/config.py:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L10), [main.py:73](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L73)).
- **Database**: None (Stateless).
- **Environment Variables**:
  - `GEMINI_API_KEY`: API key for Google Gemini ([app/config.py:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L18)).
  - `DEFAULT_MODEL`: Defaults to `gemini-2.0-flash` ([app/config.py:19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L19)).
- **Routes**:
  - `GET /` and OpenAPI docs `/docs`, `/redoc` ([main.py:42-66](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L42-L66)).
  - `GET /api/v1/ai/health`: Microservice health check ([ai_controller.py:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/controllers/ai_controller.py#L12)).
  - `POST /api/v1/ai/generate`: Structured JSON gig generation using `google.genai.types.GenerateContentConfig` and fallback heuristic generator across 5 domains ([gemini_service.py:38-260](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/services/gemini_service.py#L38-L260)).
  - `POST /api/v1/ai/task`: Specialized domain task processor ([ai_controller.py:38](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/controllers/ai_controller.py#L38)).

#### Notification Engine (`microservices/notification-api/`)
- **Language / Framework**: C# / .NET 8.0 Web API ([NotificationApi.csproj:4](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/NotificationApi.csproj#L4)).
- **Port**: `8088` ([appsettings.json:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/appsettings.json#L12)).
- **Database / Store**: In-Memory `ConcurrentDictionary<long, Notification>` ([NotificationsController.cs:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L12)).
- **Routes**:
  - `GET /health` ([Program.cs:21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Program.cs#L21))
  - `GET /api/notifications/{userId:long}` ([NotificationsController.cs:26](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L26))
  - `POST /api/notifications` ([NotificationsController.cs:41](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L41))
  - `PUT /api/notifications/{id:long}/read` ([NotificationsController.cs:75](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L75))
  - `GET /api/notifications` ([NotificationsController.cs:94](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L94))
  - `DELETE /api/notifications/{id:long}` ([NotificationsController.cs:104](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L104))

---

## 5. Escrow & Financial Lifecycle Architecture

The platform enforces a zero-loss financial escrow invariant across orders:

$$\text{Total Balance} = \text{Available Balance} + \text{Escrow Balance}$$

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Gateway as API Gateway (:8080)
    participant OrderSvc as Order Service (:8084)
    participant GigSvc as Gig Service (:8083)
    participant WalletSvc as Wallet Service (:8085)
    actor Freelancer

    Client->>Gateway: POST /orders (gigId, requirements)
    Gateway->>OrderSvc: POST /orders (X-User-Id, X-User-Role)
    OrderSvc->>GigSvc: OpenFeign GET /gigs/{gigId} (Validate price & freelancerId)
    GigSvc-->>OrderSvc: Gig snapshot (Price, FreelancerId)
    OrderSvc->>WalletSvc: OpenFeign POST /wallet/escrow/lock (clientId, amount)
    WalletSvc-->>OrderSvc: Escrow locked (Status: HELD)
    OrderSvc-->>Gateway: Order created (Status: PENDING)
    Gateway-->>Client: 201 Created

    Freelancer->>Gateway: PATCH /orders/{id}/accept
    Gateway->>OrderSvc: PATCH /orders/{id}/accept
    OrderSvc-->>Freelancer: Order accepted (Status: IN_PROGRESS)

    Freelancer->>Gateway: PATCH /orders/{id}/complete
    Gateway->>OrderSvc: PATCH /orders/{id}/complete
    OrderSvc->>WalletSvc: OpenFeign POST /wallet/escrow/release (orderId)
    WalletSvc-->>OrderSvc: Escrow released (Credit Freelancer available balance)
    OrderSvc-->>Gateway: Order completed (Status: COMPLETED)
```

1. **Order Creation (`Lock`)**:
   - `OrderServiceImpl.createOrder` calls `WalletClient.lockEscrow` ([OrderServiceImpl.java:49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L49)).
   - Client's available balance is decremented and escrow balance is incremented by order amount ([EscrowServiceImpl.java:41-47](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/EscrowServiceImpl.java#L41-L47)).
2. **Order Completion (`Release`)**:
   - `OrderServiceImpl.completeOrder` calls `WalletClient.releaseEscrow` ([OrderServiceImpl.java:107](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L107)).
   - Funds are deducted from Client's escrow balance and credited to Freelancer's available balance ([EscrowServiceImpl.java:68-80](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/EscrowServiceImpl.java#L68-L80)).
3. **Order Cancellation (`Refund`)**:
   - `OrderServiceImpl.cancelOrder` calls `WalletClient.refundEscrow` ([OrderServiceImpl.java:125](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L125)).
   - Funds return from Client's escrow balance back into Client's available balance ([EscrowServiceImpl.java:101-111](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/EscrowServiceImpl.java#L101-L111)).

---

## 6. Architectural Discrepancies & Open Questions

The following issues are identified between configuration, code, and documentation (see detailed audit in [docs/00-inventory.md](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/docs/00-inventory.md)):

1. **Gateway Notification Route Failure**:
   - [application.yml line 45](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L45) routes `/notifications/**` to `lb://NOTIFICATION-SERVICE`.
   - Neither [notification-service](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-service/NotificationService.csproj) nor [notification-api](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/NotificationApi.csproj) registers with Eureka. Gateway requests to `/notifications` return `503 Service Unavailable`.
   - *Open Question*: Should `notification-api` be given a direct HTTP route in Gateway (`http://localhost:8088`) with path rewriting from `/notifications` to `/api/notifications`?
2. **Missing Inter-Service Notification Feign Clients**:
   - Root README and audit docs claim `OrderServiceImpl` and `ReviewServiceImpl` call notification services via non-blocking OpenFeign.
   - *Open Question*: Should notification events be sent via synchronous Feign or an asynchronous message broker (RabbitMQ / Apache Kafka)?
3. **Monolith Status**:
   - The legacy backend ([backend/](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/backend/pom.xml)) remains fully functional on port `8089`.
   - *Open Question*: When will the monolith be deprecated and tagged for removal?
