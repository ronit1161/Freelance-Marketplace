# Repository Inventory & Discrepancy Audit

> **Document Status**: Complete & Code-Verified  
> **Target Path**: `docs/00-inventory.md`  
> **Source Verification Roots**: `/backend`, `/frontend`, `/microservices`, `README.md`, `microservices/README.md`

---

## 1. Executive Summary & Repository Structure

The Freelance Marketplace repository consists of three architectural tiers:
1. **Frontend**: A modern single-page application (React 18, Vite, Tailwind CSS).
2. **Monolithic Backend (`/backend`)**: The original full-stack Spring Boot application running on Java 21, Spring Boot 3.3.5, and MySQL.
3. **Microservices Ecosystem (`/microservices`)**: A polyglot microservices migration workspace comprising Spring Cloud services, two C# / .NET 8 services, a Python FastAPI GenAI service, and shared libraries.

```mermaid
graph TD
    subgraph Client Layer
        FE[frontend :5173]
    end

    subgraph Edge & Registry
        GW[api-gateway :8080]
        Eureka[discovery-server :8761]
    end

    subgraph Java Microservices
        Auth[auth-service :8081]
        User[user-service :8082]
        Gig[gig-service :8083]
        Order[order-service :8084]
        Wallet[wallet-service :8085]
        Review[review-service :8086]
    end

    subgraph Polyglot Services
        AISvc[ai-service :8000]
        NotifSvc[notification-service :8087]
        NotifApi[notification-api :8088]
    end

    subgraph Legacy Monolith
        Mono[backend :8089]
    end

    FE -->|HTTP :8080| GW
    GW --> Auth
    GW --> User
    GW --> Gig
    GW --> Order
    GW --> Wallet
    GW --> Review
    GW --> AISvc
```

---

## 2. Global Services & Modules Inventory Matrix

| Module Name | Path | Language / Stack | Default Port | Database / Storage | Primary Responsibility |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`frontend`** | `frontend/` | React 18.3.1, Vite 8.0.12, Tailwind CSS | `5173` | None (`localStorage` for JWT tokens) | Client SPA for Freelancers, Clients, and Platform Administrators |
| **`backend`** (Monolith) | `backend/` | Java 21, Spring Boot 3.3.5, Hibernate | `8089` | `freelance_marketplace` (MySQL 8.0) | Complete legacy monolithic platform implementing all core domain logic |
| **`discovery-server`** | `microservices/discovery-server/` | Java 21, Spring Cloud Netflix Eureka Server | `8761` | None (In-memory registry) | Service registration & dynamic discovery registry (`@EnableEurekaServer`) |
| **`api-gateway`** | `microservices/api-gateway/` | Java 21, Spring Cloud Gateway (WebFlux) | `8080` | None (Stateless routing & filter) | Reverse proxy, JWT signature verification, CORS handling, identity header injection |
| **`auth-service`** | `microservices/auth-service/` | Java 21, Spring Boot 3.3.5, Spring Security | `8081` | `freelance_auth_db` (MySQL 8.0) | Registration, BCrypt password hashing, credential validation, JWT token issuance |
| **`user-service`** | `microservices/user-service/` | Java 21, Spring Boot 3.3.5, Spring Data JPA | `8082` | `freelance_user_db` (MySQL 8.0) | Profile management, bios, user roles, skills, and experience tracking |
| **`gig-service`** | `microservices/gig-service/` | Java 21, Spring Boot 3.3.5, Spring Data JPA | `8083` | `freelance_gig_db` (MySQL 8.0) | Gig creation, marketplace search, category management, pricing, soft delete |
| **`order-service`** | `microservices/order-service/` | Java 21, Spring Boot 3.3.5, OpenFeign | `8084` | `freelance_order_db` (MySQL 8.0) | Order lifecycle management (`PENDING` $\to$ `COMPLETED`), price locking |
| **`wallet-service`** | `microservices/wallet-service/` | Java 21, Spring Boot 3.3.5, Spring Data JPA | `8085` | `freelance_wallet_db` (MySQL 8.0) | Balance bookkeeping, deposits, zero-loss escrow locks, releases, and refunds |
| **`review-service`** | `microservices/review-service/` | Java 21, Spring Boot 3.3.5, OpenFeign | `8086` | `freelance_review_db` (MySQL 8.0) | Ratings (1-5 stars) and client reviews enforcement (1 review per completed order) |
| **`notification-service`** | `microservices/notification-service/` | C# / .NET 8.0 Web API | `8087` | None (Skeleton) | Minimal .NET 8 skeleton service; contains health endpoint only |
| **`notification-api`** | `microservices/notification-api/` | C# / .NET 8.0 Web API | `8088` | In-Memory `ConcurrentDictionary` | In-memory notification storage and retrieval engine |
| **`ai-service`** | `microservices/ai-service/` | Python 3.11+, FastAPI, Uvicorn, Google GenAI | `8000` | None (Stateless) | Automated gig generation powered by Google Gemini 2.0 Flash + fallback generator |
| **`common-dto`** | `microservices/shared/common-dto/` | Java 21 (Library JAR) | N/A | N/A | Shared DTO records (`ApiResponse`, `InitializeProfileRequest`, `Role`) |
| **`common-exception`** | `microservices/shared/common-exception/` | Java 21 (Library JAR) | N/A | N/A | Standard exception classes (`ApiException`, `ResourceNotFoundException`, etc.) |

---

## 3. Detailed Module Specifications

### 3.1 Frontend (`frontend/`)
- **Path**: `frontend/`
- **Language / Runtime**: JavaScript (JSX), Node.js 18+, React 18.3.1 (`frontend/package.json:15`), Vite 8.0.12 (`frontend/package.json:32`), Tailwind CSS 3.4.4 (`frontend/package.json:31`), React Router DOM 7.11.0 (`frontend/package.json:17`).
- **Port**: `5173` (Default Vite development server port; cited in `README.md:29, 183` and `frontend/vite.config.js`).
- **Database / Client Storage**: Browser `localStorage` for `jwt_token` and `auth_user` (`frontend/src/services/apiClient.js:12, 27-28`).
- **Base API Endpoint**: Configured via `import.meta.env.VITE_API_BASE_URL` with default fallback to `http://localhost:8080` (`frontend/src/services/apiClient.js:4`).
- **Route Definition Files**:
  - `frontend/src/app/routes.jsx:40-86`:
    - Public:
      - `GET /login` $\to$ `LoginPage` (`frontend/src/app/routes.jsx:41`)
      - `GET /signup` $\to$ `RegisterPage` (`frontend/src/app/routes.jsx:42`)
      - `GET /terms` $\to$ `Terms` (`frontend/src/app/routes.jsx:43`)
      - `GET /register` $\to$ `RegisterPage` (`frontend/src/app/routes.jsx:44`)
      - `GET /` $\to$ `HomePage` (`frontend/src/app/routes.jsx:47`)
      - `GET /gigs` $\to$ `GigMarketplacePage` (`frontend/src/app/routes.jsx:50`)
      - `GET /gigs/:id` $\to$ `GigDetailsPage` (`frontend/src/app/routes.jsx:51`)
    - Freelancer Console (`ProtectedRoute allowedRoles={["FREELANCER"]}`):
      - `GET /freelancer` $\to$ `FreelancerDashboard` (`frontend/src/app/routes.jsx:55`)
      - `GET /freelancer/gigs` $\to$ `MyGigsPage` (`frontend/src/app/routes.jsx:56`)
      - `GET /freelancer/my-gigs` $\to$ `MyGigsPage` (`frontend/src/app/routes.jsx:57`)
      - `GET /freelancer/orders` $\to$ `FreelancerOrdersPage` (`frontend/src/app/routes.jsx:58`)
      - `GET /freelancer/reviews` $\to$ `FreelancerReviewsPage` (`frontend/src/app/routes.jsx:59`)
      - `GET /freelancer/wallet` $\to$ `FreelancerWalletPage` (`frontend/src/app/routes.jsx:60`)
      - `GET /freelancer/create-gig` $\to$ `CreateGig` (`frontend/src/app/routes.jsx:61`)
      - `GET /freelancer/edit-profile` $\to$ `EditProfile` (`frontend/src/app/routes.jsx:62`)
      - `GET /freelancer/profile` $\to$ `FreelancerProfile` (`frontend/src/app/routes.jsx:63`)
    - Client Console (`ProtectedRoute allowedRoles={["CLIENT"]}`):
      - `GET /client` $\to$ `ClientDashboard` (`frontend/src/app/routes.jsx:68`)
      - `GET /client/wallet` $\to$ `WalletPage` (`frontend/src/app/routes.jsx:69`)
      - `GET /client/profile` $\to$ `ClientProfile` (`frontend/src/app/routes.jsx:70`)
      - `GET /client/orders` $\to$ `OrdersPage` (`frontend/src/app/routes.jsx:71`)
      - `GET /client/projects` $\to$ `OrdersPage` (`frontend/src/app/routes.jsx:72`)
    - Admin Console (`ProtectedRoute allowedRoles={["ADMIN"]}`):
      - `GET /admin` $\to$ `Dashboard` (`frontend/src/app/routes.jsx:77`)
      - `GET /admin/categories` $\to$ `CategoryManagementPage` (`frontend/src/app/routes.jsx:78`)
      - `GET /admin/gigs` $\to$ `AdminGigManagementPage` (`frontend/src/app/routes.jsx:79`)
      - `GET /admin/orders` $\to$ `AdminOrderManagementPage` (`frontend/src/app/routes.jsx:80`)
      - `GET /admin/profile` $\to$ `AdminProfilePage` (`frontend/src/app/routes.jsx:81`)
    - Fallback:
      - `GET *` $\to$ `NotFoundPage` (`frontend/src/app/routes.jsx:85`)

---

### 3.2 Monolith Backend (`backend/`)
- **Path**: `backend/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5 (`backend/pom.xml:13, 21`).
- **Port**: `8089` (Configured via `server.port=8089` in `backend/src/main/resources/application.properties:2`).
- **Database**: MySQL 8.0, database name `freelance_marketplace` (Configured via `spring.datasource.url=jdbc:mysql://localhost:3306/freelance_marketplace?createDatabaseIfNotExist=true` in `backend/src/main/resources/application.properties:4`).
- **Entities**:
  - `User` (`backend/src/main/java/com/freelancemarketplace/modules/user/entity/User.java:27`)
  - `Gigs` (`backend/src/main/java/com/freelancemarketplace/modules/gigs/entity/Gigs.java:23`)
  - `Category` (`backend/src/main/java/com/freelancemarketplace/modules/category/entity/Category.java:20`)
  - `Order` (`backend/src/main/java/com/freelancemarketplace/modules/order/entity/Order.java:23`)
  - `Wallet` (`backend/src/main/java/com/freelancemarketplace/modules/wallet/entity/Wallet.java:22`)
  - `Transaction` (`backend/src/main/java/com/freelancemarketplace/modules/transactions/entity/Transaction.java:23`)
  - `WalletTransaction` (`backend/src/main/java/com/freelancemarketplace/modules/walletTransactions/entity/WalletTransaction.java:23`)
  - `Review` (`backend/src/main/java/com/freelancemarketplace/modules/review/entity/Review.java:18`)
- **Route Definition Files**:
  - `backend/src/main/java/com/freelancemarketplace/modules/auth/controller/AuthController.java`:
    - `POST /auth/login` (line 22)
    - `POST /auth/register` (line 28)
  - `backend/src/main/java/com/freelancemarketplace/modules/user/controller/UserController.java`:
    - `POST /users` (line 36)
    - `GET /users/me` (line 42)
    - `GET /users/{userId}` (line 48)
    - `PUT /users/{userId}` (line 54)
    - `PUT /users/{userId}/profile` (line 61)
    - `DELETE /users/{userId}` (line 68)
  - `backend/src/main/java/com/freelancemarketplace/modules/gigs/controller/GigController.java`:
    - `GET /gigs` (line 28)
    - `GET /gigs/freelancer/{freelancerId}` (line 34)
    - `GET /gigs/{id}` (line 40)
    - `POST /gigs` (line 46)
    - `PUT /gigs/{id}` (line 68)
    - `DELETE /gigs/{id}` (line 90)
  - `backend/src/main/java/com/freelancemarketplace/modules/category/controller/CategoryController.java`:
    - `GET /categories` (line 29)
    - `GET /categories/{id}` (line 35)
    - `POST /categories` (line 41)
    - `PUT /categories/{id}` (line 49)
    - `DELETE /categories/{id}` (line 57)
  - `backend/src/main/java/com/freelancemarketplace/modules/order/controller/OrderController.java`:
    - `POST /orders` (line 38)
    - `GET /orders` (line 64)
    - `GET /orders/{orderId}` (line 76)
    - `PUT /orders/{orderId}/complete` (line 84)
    - `PUT /orders/{orderId}/accept` (line 92)
    - `PUT /orders/{orderId}/reject` (line 100)
    - `DELETE /orders/{orderId}` (line 108)
  - `backend/src/main/java/com/freelancemarketplace/modules/wallet/controller/WalletController.java`:
    - `GET /wallet/me` (line 33)
    - `GET /wallet` (line 41)
    - `POST /wallet/add` (line 51)
    - `POST /wallet/withdraw` (line 62)
  - `backend/src/main/java/com/freelancemarketplace/modules/walletTransactions/controller/WalletTransactionController.java`:
    - `GET /wallet/transactions` (line 33)
    - `GET /wallet/transactions/{transactionId}` (line 53)
  - `backend/src/main/java/com/freelancemarketplace/modules/review/controller/ReviewController.java`:
    - `POST /reviews` (line 28)
    - `GET /reviews/freelancer/{freelancerId}` (line 46)
    - `GET /reviews/gig/{gigId}` (line 51)
    - `GET /reviews/client/{clientId}` (line 56)
    - `DELETE /reviews/{id}` (line 61)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/DashboardController.java`:
    - `GET /admin/dashboard` (line 28)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/AdminUserController.java`:
    - `GET /admin/users` (line 21)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/AdminGigController.java`:
    - `GET /admin/gigs` (line 24)
    - `DELETE /admin/gigs/{id}` (line 29)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/AdminOrderController.java`:
    - `GET /admin/orders` (line 25)
    - `DELETE /admin/orders/{orderId}` (line 31)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/AdminCategoryController.java`:
    - `GET /admin/categories` (line 31)
    - `POST /admin/categories` (line 37)
    - `PUT /admin/categories/{id}` (line 43)
    - `DELETE /admin/categories/{id}` (line 49)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/AdminTransactionController.java`:
    - `GET /admin/wallet-transactions` (line 35)
    - `GET /admin/wallet-transactions/{id}` (line 57)
  - `backend/src/main/java/com/freelancemarketplace/modules/admin/controller/AdminReviewController.java`:
    - `GET /admin/reviews` (line 30)
    - `DELETE /admin/reviews/{id}` (line 39)

---

### 3.3 Discovery Server (`microservices/discovery-server/`)
- **Path**: `microservices/discovery-server/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Cloud Netflix Eureka Server (`microservices/discovery-server/pom.xml:17-20`).
- **Port**: `8761` (Configured via `server.port=8761` in `microservices/discovery-server/src/main/resources/application.yml:2`).
- **Database**: None (Stateless, in-memory peer discovery registry).
- **Environment Variables**:
  - `EUREKA_INSTANCE_HOSTNAME` (Default: `localhost`, `application.yml:10`)
  - `DISCOVERY_SERVER_PORT` (Default: `8761`, `microservices/docker-compose.yml:41`)
- **Route Definition Files**:
  - `microservices/discovery-server/src/main/java/com/freelancemarketplace/discoveryserver/DiscoveryServerApplication.java:9` (`@EnableEurekaServer` activates default Eureka server routes):
    - `GET /` (Eureka Web Dashboard)
    - `GET /eureka/apps` (Registered service instances registry)
    - `GET /eureka/apps/{appId}` (Application instance details)
  - `microservices/discovery-server/src/main/resources/application.yml:17-21` (Actuator endpoints):
    - `GET /actuator/health`
    - `GET /actuator/info`
    - `GET /actuator/metrics`

---

### 3.4 API Gateway (`microservices/api-gateway/`)
- **Path**: `microservices/api-gateway/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Cloud Gateway (`microservices/api-gateway/pom.xml:18`).
- **Port**: `8080` (Configured via `server.port=8080` in `microservices/api-gateway/src/main/resources/application.yml:2`).
- **Database**: None (Stateless reactive reverse proxy).
- **Environment Variables**:
  - `API_GATEWAY_PORT` (Default: `8080`, `microservices/docker-compose.yml:229`)
  - `AI_SERVICE_URL` (Default: `http://localhost:8000`, `application.yml:49`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:72`)
  - `EUREKA_INSTANCE_HOSTNAME` (Default: `localhost`, `application.yml:74`)
  - `EUREKA_INSTANCE_PREFER_IP_ADDRESS` (Default: `false`, `application.yml:75`)
  - `JWT_SECRET` (Default: `404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970`, `application.yml:78`)
- **Route Definition Files**:
  - `microservices/api-gateway/src/main/resources/application.yml:15-52` (Dynamic Spring Cloud Gateway routes):
    - `Path=/auth/**` $\to$ `lb://AUTH-SERVICE` (`application.yml:16-19`)
    - `Path=/users/**` $\to$ `lb://USER-SERVICE` (`application.yml:20-23`)
    - `Path=/gigs/**` $\to$ `lb://GIG-SERVICE` (`application.yml:24-27`)
    - `Path=/categories/**` $\to$ `lb://GIG-SERVICE` (`application.yml:28-31`)
    - `Path=/orders/**` $\to$ `lb://ORDER-SERVICE` (`application.yml:32-35`)
    - `Path=/wallet/**` $\to$ `lb://WALLET-SERVICE` (`application.yml:36-39`)
    - `Path=/reviews/**` $\to$ `lb://REVIEW-SERVICE` (`application.yml:40-43`)
    - `Path=/notifications/**` $\to$ `lb://NOTIFICATION-SERVICE` (`application.yml:44-47`)
    - `Path=/api/v1/ai/**` $\to$ `${AI_SERVICE_URL:http://localhost:8000}` (`application.yml:48-51`)
  - `microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java:31-72` (Global gateway filter that intercepts requests, checks public whitelist, validates JWT, and injects `X-User-Id`, `X-User-Role`, and `X-User-Email` headers).

---

### 3.5 Auth Service (`microservices/auth-service/`)
- **Path**: `microservices/auth-service/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Security, JJWT 0.12.5 (`microservices/auth-service/pom.xml:21-65`).
- **Port**: `8081` (Configured via `server.port=8081` in `microservices/auth-service/src/main/resources/application.yml:2`).
- **Database**: MySQL 8.0, database name `freelance_auth_db` (Configured via `jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB_AUTH:freelance_auth_db}` in `microservices/auth-service/src/main/resources/application.yml:8`).
- **Entities**:
  - `AuthUser` (`microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/entity/AuthUser.java:18`)
- **Environment Variables**:
  - `MYSQL_HOST` (Default: `localhost`, `application.yml:8`)
  - `MYSQL_PORT` (Default: `3306`, `application.yml:8`)
  - `MYSQL_DB_AUTH` (Default: `freelance_auth_db`, `application.yml:8`)
  - `MYSQL_USER` (Default: `root`, `application.yml:9`)
  - `MYSQL_PASSWORD` (Default: `manager`, `application.yml:10`)
  - `JWT_SECRET` (Default: `404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970`, `application.yml:24`)
  - `JWT_EXPIRATION_MS` (Default: `86400000`, `application.yml:25`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:30`)
- **Inter-Service Clients**:
  - `UserClient` (`microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/client/UserClient.java:12` calls `user-service` `POST /users/internal/init`).
- **Route Definition Files**:
  - `microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java`:
    - `POST /auth/register` (line 24)
    - `POST /auth/login` (line 33)
    - `GET /auth/validate` (line 41)
    - `GET /auth/me` (line 51)
    - `GET /auth/admin/users` (line 61)
    - `PATCH /auth/admin/users/{userId}/toggle-block` (line 76)

---

### 3.6 User Service (`microservices/user-service/`)
- **Path**: `microservices/user-service/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Data JPA (`microservices/user-service/pom.xml:21-49`).
- **Port**: `8082` (Configured via `server.port=8082` in `microservices/user-service/src/main/resources/application.yml:2`).
- **Database**: MySQL 8.0, database name `freelance_user_db` (Configured via `jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB_USER:freelance_user_db}` in `microservices/user-service/src/main/resources/application.yml:8`).
- **Entities**:
  - `UserProfile` (`microservices/user-service/src/main/java/com/freelancemarketplace/userservice/entity/UserProfile.java:18`)
- **Environment Variables**:
  - `MYSQL_HOST` (Default: `localhost`, `application.yml:8`)
  - `MYSQL_PORT` (Default: `3306`, `application.yml:8`)
  - `MYSQL_DB_USER` (Default: `freelance_user_db`, `application.yml:8`)
  - `MYSQL_USER` (Default: `root`, `application.yml:9`)
  - `MYSQL_PASSWORD` (Default: `manager`, `application.yml:10`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:24`)
- **Route Definition Files**:
  - `microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java`:
    - `GET /users/profile/{userId}` (line 24)
    - `GET /users/profile` (line 30)
    - `PUT /users/profile` (line 38)
    - `POST /users/internal/init` (line 47)
    - `GET /users/freelancers` (line 58)

---

### 3.7 Gig Service (`microservices/gig-service/`)
- **Path**: `microservices/gig-service/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Data JPA (`microservices/gig-service/pom.xml:21-49`).
- **Port**: `8083` (Configured via `server.port=8083` in `microservices/gig-service/src/main/resources/application.yml:2`).
- **Database**: MySQL 8.0, database name `freelance_gig_db` (Configured via `jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB_GIG:freelance_gig_db}` in `microservices/gig-service/src/main/resources/application.yml:8`).
- **Entities**:
  - `Gig` (`microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/entity/Gig.java:18`)
  - `Category` (`microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/entity/Category.java:14`)
- **Environment Variables**:
  - `MYSQL_HOST` (Default: `localhost`, `application.yml:8`)
  - `MYSQL_PORT` (Default: `3306`, `application.yml:8`)
  - `MYSQL_DB_GIG` (Default: `freelance_gig_db`, `application.yml:8`)
  - `MYSQL_USER` (Default: `root`, `application.yml:9`)
  - `MYSQL_PASSWORD` (Default: `manager`, `application.yml:10`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:24`)
- **Route Definition Files**:
  - `microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java`:
    - `GET /categories` (line 23)
    - `GET /categories/{id}` (line 29)
    - `POST /categories` (line 35)
    - `PUT /categories/{id}` (line 44)
    - `DELETE /categories/{id}` (line 54)
  - `microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java`:
    - `POST /gigs` (line 24)
    - `GET /gigs/{id}` (line 34)
    - `GET /gigs` (line 40)
    - `GET /gigs/freelancer/{freelancerId}` (line 52)
    - `GET /gigs/my` (line 58)
    - `PUT /gigs/{id}` (line 67)
    - `DELETE /gigs/{id}` (line 78)

---

### 3.8 Order Service (`microservices/order-service/`)
- **Path**: `microservices/order-service/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Data JPA, OpenFeign (`microservices/order-service/pom.xml:21-53`).
- **Port**: `8084` (Configured via `server.port=8084` in `microservices/order-service/src/main/resources/application.yml:2`).
- **Database**: MySQL 8.0, database name `freelance_order_db` (Configured via `jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB_ORDER:freelance_order_db}` in `microservices/order-service/src/main/resources/application.yml:8`).
- **Entities**:
  - `Order` (`microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/entity/Order.java:17`)
  - `OrderStatus` (`microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/entity/OrderStatus.java:3`)
- **Environment Variables**:
  - `MYSQL_HOST` (Default: `localhost`, `application.yml:8`)
  - `MYSQL_PORT` (Default: `3306`, `application.yml:8`)
  - `MYSQL_DB_ORDER` (Default: `freelance_order_db`, `application.yml:8`)
  - `MYSQL_USER` (Default: `root`, `application.yml:9`)
  - `MYSQL_PASSWORD` (Default: `manager`, `application.yml:10`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:24`)
- **Inter-Service Clients**:
  - `GigClient` (`microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/client/GigClient.java:13` calls `GIG-SERVICE` `GET /gigs/{id}`).
  - `WalletClient` (`microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/client/WalletClient.java:15` calls `WALLET-SERVICE` `POST /wallet/escrow/lock`, `POST /wallet/escrow/release`, `POST /wallet/escrow/refund`).
- **Route Definition Files**:
  - `microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java`:
    - `POST /orders` (line 22)
    - `GET /orders/{id}` (line 32)
    - `GET /orders` (line 42)
    - `GET /orders/my` (line 51)
    - `PATCH, PUT /orders/{id}/accept` (line 60)
    - `PATCH, PUT /orders/{id}/start` (line 70)
    - `PATCH, PUT /orders/{id}/complete` (line 80)
    - `PATCH, PUT, DELETE /orders/{id}/cancel` (line 90)
    - `PATCH, PUT, DELETE /orders/{id}/reject` (line 90)

---

### 3.9 Wallet Service (`microservices/wallet-service/`)
- **Path**: `microservices/wallet-service/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Data JPA (`microservices/wallet-service/pom.xml:21-49`).
- **Port**: `8085` (Configured via `server.port=8085` in `microservices/wallet-service/src/main/resources/application.yml:2`).
- **Database**: MySQL 8.0, database name `freelance_wallet_db` (Configured via `jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB_WALLET:freelance_wallet_db}` in `microservices/wallet-service/src/main/resources/application.yml:8`).
- **Entities**:
  - `Wallet` (`microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Wallet.java:16`)
  - `WalletTransaction` (`microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/WalletTransaction.java:16`)
  - `Escrow` (`microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Escrow.java:16`)
  - `TransactionType` (`microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/TransactionType.java:3`)
  - `EscrowStatus` (`microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/EscrowStatus.java:3`)
- **Environment Variables**:
  - `MYSQL_HOST` (Default: `localhost`, `application.yml:8`)
  - `MYSQL_PORT` (Default: `3306`, `application.yml:8`)
  - `MYSQL_DB_WALLET` (Default: `freelance_wallet_db`, `application.yml:8`)
  - `MYSQL_USER` (Default: `root`, `application.yml:9`)
  - `MYSQL_PASSWORD` (Default: `manager`, `application.yml:10`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:24`)
- **Route Definition Files**:
  - `microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java`:
    - `GET /wallet` (line 28)
    - `GET /wallet/me` (line 28)
    - `GET /wallet/{userId}` (line 36)
    - `POST /wallet/deposit` (line 46)
    - `POST /wallet/add` (line 46)
    - `GET /wallet/transactions` (line 55)
    - `POST /wallet/escrow/lock` (line 63)
    - `POST /wallet/escrow/release` (line 71)
    - `POST /wallet/escrow/refund` (line 79)

---

### 3.10 Review Service (`microservices/review-service/`)
- **Path**: `microservices/review-service/`
- **Language / Runtime**: Java 21, Spring Boot 3.3.5, Spring Data JPA, OpenFeign (`microservices/review-service/pom.xml:21-53`).
- **Port**: `8086` (Configured via `server.port=8086` in `microservices/review-service/src/main/resources/application.yml:2`).
- **Database**: MySQL 8.0, database name `freelance_review_db` (Configured via `jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB_REVIEW:freelance_review_db}` in `microservices/review-service/src/main/resources/application.yml:8`).
- **Entities**:
  - `Review` (`microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/entity/Review.java:16`)
- **Environment Variables**:
  - `MYSQL_HOST` (Default: `localhost`, `application.yml:8`)
  - `MYSQL_PORT` (Default: `3306`, `application.yml:8`)
  - `MYSQL_DB_REVIEW` (Default: `freelance_review_db`, `application.yml:8`)
  - `MYSQL_USER` (Default: `root`, `application.yml:9`)
  - `MYSQL_PASSWORD` (Default: `manager`, `application.yml:10`)
  - `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`, `application.yml:24`)
- **Inter-Service Clients**:
  - `OrderClient` (`microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/client/OrderClient.java:12` calls `ORDER-SERVICE` `GET /orders/{id}`).
- **Route Definition Files**:
  - `microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java`:
    - `POST /reviews` (line 22)
    - `GET /reviews/{id}` (line 32)
    - `GET /reviews/gig/{gigId}` (line 38)
    - `GET /reviews/freelancer/{freelancerId}` (line 44)
    - `GET /reviews/client/{clientId}` (line 50)
    - `DELETE /reviews/{id}` (line 56)

---

### 3.11 Notification Service (`microservices/notification-service/`)
- **Path**: `microservices/notification-service/`
- **Language / Runtime**: C# / .NET 8.0 Web API (`microservices/notification-service/NotificationService.csproj:4`).
- **Port**: `8087` (Configured via Kestrel endpoint in `microservices/notification-service/appsettings.json:12`).
- **Database**: None. (README mentions future `freelance_notification_db`, but not configured in code).
- **Current Implementation State**: Minimal skeleton project containing no business logic or notification controllers.
- **Route Definition Files**:
  - `microservices/notification-service/Program.cs`:
    - `GET /health` (line 23)

---

### 3.12 Notification API (`microservices/notification-api/`)
- **Path**: `microservices/notification-api/`
- **Language / Runtime**: C# / .NET 8.0 Web API (`microservices/notification-api/NotificationApi.csproj:4`).
- **Port**: `8088` (Configured via Kestrel endpoint in `microservices/notification-api/appsettings.json:12`).
- **Database**: In-memory `ConcurrentDictionary<long, Notification>` (`microservices/notification-api/Controllers/NotificationsController.cs:12`).
- **Entities / Models**:
  - `Notification` (`microservices/notification-api/Models/Notification.cs:3`)
  - `CreateNotificationDto` (`microservices/notification-api/Models/CreateNotificationDto.cs:5`)
- **Route Definition Files**:
  - `microservices/notification-api/Program.cs`:
    - `GET /health` (line 21)
  - `microservices/notification-api/Controllers/NotificationsController.cs`:
    - `GET /api/notifications/{userId:long}` (line 26)
    - `POST /api/notifications` (line 41)
    - `PUT /api/notifications/{id:long}/read` (line 75)
    - `GET /api/notifications` (line 94)
    - `DELETE /api/notifications/{id:long}` (line 104)

---

### 3.13 AI Service (`microservices/ai-service/`)
- **Path**: `microservices/ai-service/`
- **Language / Runtime**: Python 3.11+, FastAPI, Uvicorn, Google GenAI SDK (`google-genai`), `py-eureka-client` (`microservices/ai-service/requirements.txt:1-8`).
- **Port**: `8000` (Configured in `microservices/ai-service/app/config.py:10` and `main.py:73`).
- **Database**: None (Stateless GenAI prompt processor).
- **Environment Variables**:
  - `GEMINI_API_KEY` (Default: `""`, `microservices/ai-service/app/config.py:18`)
  - `DEFAULT_MODEL` (Default: `gemini-2.0-flash`, `microservices/ai-service/app/config.py:19`)
  - `PORT` (Default: `8000`, `microservices/ai-service/app/config.py:10`)
  - `HOST` (Default: `0.0.0.0`, `microservices/ai-service/app/config.py:9`)
  - `EUREKA_SERVER` (Default: `http://localhost:8761/eureka/`, `microservices/ai-service/app/config.py:13`)
  - `EUREKA_APP_NAME` (Default: `AI-SERVICE`, `microservices/ai-service/app/config.py:14`)
  - `EUREKA_INSTANCE_HOST` (Default: `localhost`, `microservices/ai-service/app/config.py:15`)
- **Route Definition Files**:
  - `microservices/ai-service/main.py`:
    - `GET /` (line 60)
    - `GET /docs` (Swagger UI, line 42)
    - `GET /redoc` (ReDoc, line 43)
  - `microservices/ai-service/app/controllers/ai_controller.py`:
    - `GET /api/v1/ai/health` (line 12)
    - `POST /api/v1/ai/generate` (line 22)
    - `POST /api/v1/ai/task` (line 38)

---

### 3.14 Shared Java Libraries (`microservices/shared/`)
- **Common DTO (`microservices/shared/common-dto/`)**:
  - Language: Java 21 (`microservices/shared/common-dto/pom.xml`).
  - Port / Database / Routes: None (Dependency JAR).
  - Classes: `ApiResponse` (`ApiResponse.java:7`), `InitializeProfileRequest` (`InitializeProfileRequest.java:10`), `Role` (`Role.java:3`).
- **Common Exception (`microservices/shared/common-exception/`)**:
  - Language: Java 21 (`microservices/shared/common-exception/pom.xml`).
  - Port / Database / Routes: None (Dependency JAR).
  - Classes: `ApiException`, `BadRequestException`, `ResourceNotFoundException`, `ForbiddenException`, `ConflictException`, `UnauthorizedException`, `AccountDisabledException`, `AccountBlockedException`, `ErrorResponse`.

---

## 4. Discrepancy & Unsupported Claims Audit

This section flags every claim in the repository README files (`./README.md` and `./microservices/README.md`) that is contradicted by, or unsupported in, the codebase.

```mermaid
graph TD
    subgraph Unsupported README Claims
        C1["Notification Service is Spring Boot :8087 adapter"]
        C2["Order/Review services invoke NotifSvc via OpenFeign"]
        C3["Gateway routes to AI Service via lb://AI-SERVICE"]
        C4["Gateway routes to Notification Service via lb://NOTIFICATION-SERVICE"]
        C5["PATCH /orders/{id}/status endpoint exists"]
        C6["docker-compose runs entire ecosystem"]
        C7["common-security and common-utils shared modules"]
        C8["Cloudinary SDK in gig and user services"]
    end

    subgraph Actual Code Reality
        R1["notification-service is a .NET 8 skeleton with 1 GET /health endpoint"]
        R2["Zero notification clients, Feign, or try-catch blocks in Order/Review"]
        R3["Gateway uses static URL: http://localhost:8000"]
        R4["No Eureka registration in .NET services; endpoint path mismatch"]
        R5["Discrete action endpoints: /accept, /start, /complete, /cancel, /reject"]
        R6["docker-compose omits AI, notification-service, and notification-api"]
        R7["Only common-dto and common-exception exist"]
        R8["Entities store plain string URLs; no Cloudinary SDK dependencies"]
    end

    C1 -.->|Contradicts| R1
    C2 -.->|Contradicts| R2
    C3 -.->|Contradicts| R3
    C4 -.->|Contradicts| R4
    C5 -.->|Contradicts| R5
    C6 -.->|Contradicts| R6
    C7 -.->|Contradicts| R7
    C8 -.->|Contradicts| R8
```

### Discrepancy 1: Notification Service Tech Stack & Execution Commands
- **README Claims**:
  - `README.md:74`: *"Notification Service | Java 21 / Spring Boot | 8087 | Adapter | Spring REST adapter routing notifications from Java services to the .NET engine"*
  - `README.md:164-166`: Startup command instructs:  
    ```bash
    # Terminal 9: Notification Service (:8087)
    cd microservices/notification-service && mvn spring-boot:run
    ```
- **Code Reality**:
  - `microservices/notification-service` is **not** a Java or Spring Boot project. It contains `NotificationService.csproj` (`TargetFramework: net8.0`, line 4) and a 25-line C# file `Program.cs`.
  - There is **no** `pom.xml` in `microservices/notification-service`, nor is it declared in the parent Maven POM (`microservices/pom.xml:30-40`). Running `mvn spring-boot:run` fails immediately.
  - There is no adapter logic, no `RestClient`, and no routing mechanism to the .NET engine.

### Discrepancy 2: Phantom OpenFeign Notification Calls & "Graceful Degradation"
- **README Claims**:
  - `README.md:46-48`: Architecture diagram shows:
    - `Order -.->|Non-blocking Feign| NotifSvc`
    - `Review -.->|Non-blocking Feign| NotifSvc`
  - `README.md:98-101`: Section 4 states:
    > *"Inter-service notification triggers inside `OrderServiceImpl` and `ReviewServiceImpl` are wrapped in non-fatal `try-catch` blocks. If the Notification Service is slow or unreachable, the primary financial transaction (order completion/payment) proceeds without rolling back."*
- **Code Reality**:
  - Neither `OrderServiceImpl.java` (`microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java`) nor `ReviewServiceImpl.java` (`microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java`) contains any notification client, dependency injection, call, or `try-catch` block for notifications.
  - The only Feign clients in `order-service` are `GigClient` (`GigClient.java:13`) and `WalletClient` (`WalletClient.java:15`).
  - The only Feign client in `review-service` is `OrderClient` (`OrderClient.java:12`).

### Discrepancy 3: API Gateway Load Balancing for AI Service
- **README Claims**:
  - `README.md:42`: Architecture diagram shows `Gateway -->|lb://AI-SERVICE| AISvc[AI Service :8000]`.
- **Code Reality**:
  - In `microservices/api-gateway/src/main/resources/application.yml:48-51`, the gateway is configured to route via direct HTTP URL, not Eureka dynamic load balancing:
    ```yaml
    - id: ai-service
      uri: ${AI_SERVICE_URL:http://localhost:8000}
      predicates:
        - Path=/api/v1/ai/**
    ```

### Discrepancy 4: Broken Gateway Route & Path Mismatch for Notifications
- **README & Gateway Config Claims**:
  - `microservices/api-gateway/src/main/resources/application.yml:44-47`:
    ```yaml
    - id: notification-service
      uri: lb://NOTIFICATION-SERVICE
      predicates:
        - Path=/notifications/**
    ```
  - `README.md:223`: `GET /notifications` is listed as a protected gateway endpoint.
- **Code Reality**:
  - Neither `microservices/notification-service` nor `microservices/notification-api` registers with the Eureka Discovery Server (neither `.csproj` includes Eureka client libraries, and neither `Program.cs` contains registration code). As a result, `lb://NOTIFICATION-SERVICE` cannot resolve in Eureka and fails with `503 Service Unavailable`.
  - Furthermore, `microservices/notification-api/Controllers/NotificationsController.cs:8` defines the controller route as `[Route("api/[controller]")]` (`/api/notifications`), while the frontend (`frontend/src/services/notificationApi.js:10, 23`) calls `/notifications` directly through the gateway. Even if routing succeeded, the path would mismatch without a `RewritePath` gateway filter.

### Discrepancy 5: Order Status Update Endpoint Mismatch
- **README Claims**:
  - `README.md:218`: Endpoints overview table lists:  
    `| PATCH | /orders/{id}/status | Freelancer | Accept, start, or complete an order |`
- **Code Reality**:
  - `OrderController.java` (`microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java:60-98`) does **not** implement `/orders/{id}/status`.
  - Instead, order transitions require dedicated action sub-routes:
    - `PATCH, PUT /orders/{id}/accept` (`OrderController.java:60`)
    - `PATCH, PUT /orders/{id}/start` (`OrderController.java:70`)
    - `PATCH, PUT /orders/{id}/complete` (`OrderController.java:80`)
    - `PATCH, PUT, DELETE /orders/{id}/cancel` and `/{id}/reject` (`OrderController.java:90`)

### Discrepancy 6: Incomplete Docker Compose Ecosystem
- **README Claims**:
  - `README.md:195-203`:  
    > *"To run the entire microservices ecosystem using Docker Compose:*  
    > `cd microservices && docker-compose up --build`*"
- **Code Reality**:
  - `microservices/docker-compose.yml:1-249` contains 9 services: `mysql`, `discovery-server`, `auth-service`, `user-service`, `gig-service`, `order-service`, `wallet-service`, `review-service`, and `api-gateway`.
  - It completely omits `ai-service`, `notification-service`, and `notification-api`. Running Docker Compose does not launch the AI service or the notification engine.

### Discrepancy 7: Non-Existent Shared Modules Listed in `microservices/README.md`
- **README Claims**:
  - `microservices/README.md:36-41, 65-72`: Lists four shared modules:
    - `common-dto`
    - `common-security`
    - `common-utils`
    - `common-exception`
- **Code Reality**:
  - In `microservices/shared/`, only two modules exist on disk and in Maven:
    - `microservices/shared/common-dto` (`microservices/shared/pom.xml:18`)
    - `microservices/shared/common-exception` (`microservices/shared/pom.xml:19`)
  - `common-security` and `common-utils` do not exist in the repository.

### Discrepancy 8: Omission of Monolithic Backend (`/backend`) in Root README
- **README Claims**:
  - `README.md:25`: Mentions that *"The system transitions from a monolithic architecture to a decoupled, polyglot microservices architecture..."*, but fails to document port, database, or run commands for the monolith.
- **Code Reality**:
  - `/backend` contains a fully functional, complete Spring Boot 3 monolith running on port `8089` (`backend/src/main/resources/application.properties:2`) using MySQL database `freelance_marketplace` (`application.properties:4`) with 15 controllers and its own security implementation (`backend/src/main/java/com/freelancemarketplace/security/SecurityConfig.java:30`).

### Discrepancy 9: Cloudinary Integration Claims in `microservices/README.md`
- **README Claims**:
  - `microservices/README.md:57, 93`:  
    *"Gig Service ... Search & Cloudinary Image References"*  
    *"Phase 4: Integrate Cloudinary SDK into gig-service and user-service"*
- **Code Reality**:
  - Neither `gig-service/pom.xml` nor `user-service/pom.xml` imports the Cloudinary SDK or any media storage library.
  - Gigs and profiles simply store raw string URLs (`Gig.java:37` has `private String image;`, `UserProfile.java:31` has `private String avatarUrl;`).

---

## 5. Open Questions & Architectural Gaps

1. **Intended Role of `notification-service` vs `notification-api`**:
   - `microservices/notification-service` is a bare .NET 8 Web API skeleton (port `8087`) with no controllers.
   - `microservices/notification-api` is an active .NET 8 Web API (port `8088`) with an in-memory store and full CRUD controller.
   - *Open Question*: Should `notification-service` be deleted and `notification-api` promoted as the sole notification service, or was a Java Spring Cloud Feign adapter planned to sit between Java services and `notification-api`?
2. **Notification Service Eureka Registration & Gateway Routing**:
   - The Gateway routes `/notifications/**` to `lb://NOTIFICATION-SERVICE`.
   - Neither .NET project registers with Eureka, and `notification-api` expects routes at `/api/notifications`.
   - *Open Question*: Should `notification-api` be registered with Eureka (e.g. via Steeltoe Discovery Client), or should the Gateway configure a direct URL route (`http://localhost:8088`) with a `RewritePath=/notifications(?<segment>/?.*), /api/notifications$\{segment}` filter?
3. **Event-Driven Notification Architecture**:
   - Inter-service notification calls are absent in `order-service` and `review-service`.
   - *Open Question*: Should notification triggers be added via synchronous OpenFeign clients, or should an asynchronous message broker (RabbitMQ / Apache Kafka) be introduced as suggested in `docs/interview-questions.md:522`?
4. **Monolith vs Microservices Deprecation Roadmap**:
   - `/backend` and `/microservices` share overlapping database models and duplicate domain functionality.
   - *Open Question*: Is the monolithic `/backend` intended for archival or eventual deletion once the microservices migration reaches parity?
