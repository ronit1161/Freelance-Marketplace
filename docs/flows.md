# End-to-End System Execution Flows

> **Document Status**: Complete & Code-Verified  
> **Target Path**: `docs/flows.md`  
> **Source Verification Roots**: `/microservices/api-gateway`, `/microservices/auth-service`, `/microservices/user-service`, `/microservices/gig-service`, `/microservices/order-service`, `/microservices/wallet-service`, `/microservices/review-service`

---

## 1. Overview

This document presents the detailed end-to-end execution workflows of the Freelance Marketplace platform. Each flow is modeled with a Mermaid sequence diagram and step-by-step technical breakdown directly referencing the verified controller, service, repository, and inter-service OpenFeign client implementations.

---

## 2. Flow 1: User Registration & Authentication

This workflow captures user onboarding and credential verification. Registration coordinates synchronously between the Auth Service and User Service, while login produces a signed JWT token that the API Gateway downstream validates.

```mermaid
sequenceDiagram
    autonumber
    actor User as Client / Freelancer
    participant GW as API Gateway (:8080)
    participant Auth as Auth Service (:8081)
    participant AuthDB as freelance_auth_db (MySQL)
    participant UserSvc as User Service (:8082)
    participant UserDB as freelance_user_db (MySQL)

    %% Registration Flow
    rect rgb(240, 248, 255)
    note right of User: Phase A: User Registration
    User->>GW: POST /auth/register (username, email, password, role)
    GW->>Auth: Forward to lb://AUTH-SERVICE /auth/register
    Auth->>Auth: Validate role != ROLE_ADMIN
    Auth->>AuthDB: Check existsByEmail & existsByUsername
    Auth->>Auth: BCryptPasswordEncoder.encode(password, strength=12)
    Auth->>AuthDB: INSERT INTO auth_users (active=true, blocked=false)
    AuthDB-->>Auth: Saved AuthUser (id=userId)
    Auth->>UserSvc: OpenFeign UserClient POST /users/internal/init
    UserSvc->>UserDB: INSERT INTO user_profiles (userId, role, fullName)
    UserDB-->>UserSvc: Saved UserProfile
    UserSvc-->>Auth: 201 Created (UserProfileResponse)
    Auth->>Auth: JwtUtils.generateToken(savedUser) [24h Expiration]
    Auth-->>GW: 201 Created (ApiResponse<AuthResponse>)
    GW-->>User: 201 Created with JWT Bearer Token
    end

    %% Login Flow
    rect rgb(255, 250, 240)
    note right of User: Phase B: Authentication (Login)
    User->>GW: POST /auth/login (identifier, password)
    GW->>Auth: Forward to lb://AUTH-SERVICE /auth/login
    Auth->>AuthDB: findByIdentifier(username OR email)
    AuthDB-->>Auth: AuthUser entity
    Auth->>Auth: passwordEncoder.matches(raw, passwordHash)
    Auth->>Auth: Verify active == true && blocked == false
    Auth->>Auth: JwtUtils.generateToken(user)
    Auth-->>GW: 200 OK (ApiResponse<AuthResponse>)
    GW-->>User: 200 OK (JWT Token + User Identity)
    end
```

### Detailed Execution Steps

#### Phase A: Registration (`POST /auth/register`)
1. **Public Dispatch**: Gateway bypasses JWT filter for `/auth/register` ([JwtAuthenticationFilter.java:84](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L84)) and dispatches to `auth-service` ([application.yml:16-19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L16-L19)).
2. **Role & Uniqueness Constraints**:
   - `AuthServiceImpl.register` enforces that `ROLE_ADMIN` cannot be registered publicly ([AuthServiceImpl.java:38](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L38)).
   - Queries `authUserRepository.existsByEmail` and `existsByUsername` ([lines 43-50](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L43-L50)).
3. **Password Hashing & Persistence**:
   - Hashes password using `BCryptPasswordEncoder(12)` ([SecurityConfig.java:42](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/config/SecurityConfig.java#L42)).
   - Persists `AuthUser` in `freelance_auth_db` ([AuthServiceImpl.java:56-65](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L56-L65)).
4. **Synchronous Profile Initialization**:
   - Invokes `UserClient.initializeProfile` (`POST /users/internal/init`) targeting `user-service` ([AuthServiceImpl.java:68-78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L68-L78)).
   - `UserProfileServiceImpl.initializeProfile` creates an empty profile record in `freelance_user_db` ([UserProfileServiceImpl.java:61-79](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/service/impl/UserProfileServiceImpl.java#L61-L79)).
5. **Token Minting**:
   - Mints compact JWT with user ID, role, and username valid for 24 hours (`86,400,000 ms`) ([JwtUtils.java:37-56](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/security/JwtUtils.java#L37-L56)).

#### Phase B: Login (`POST /auth/login`)
1. **Credential Retrieval**: Looks up user by identifier (matches username or email) ([AuthServiceImpl.java:99](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L99)).
2. **Security Checks**:
   - Compares raw password with hash via `passwordEncoder.matches` ([line 103](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L103)).
   - Validates `user.isActive()` and `!user.isBlocked()` ([lines 108-115](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L108-L115)).
3. **Response**: Returns `AuthResponse` containing token string, role, user ID, and expiration metadata ([lines 120-128](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L120-L128)).

---

## 3. Flow 2: Order Placement with Escrow Lock

This workflow secures buyer funds into escrow at the moment of order placement, enforcing price snapshotting from the Gig Service and zero-loss balance partitioning in the Wallet Service.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant GW as API Gateway (:8080)
    participant OrderSvc as Order Service (:8084)
    participant OrderDB as freelance_order_db (MySQL)
    participant GigSvc as Gig Service (:8083)
    participant WalletSvc as Wallet Service (:8085)
    participant WalletDB as freelance_wallet_db (MySQL)

    Client->>GW: POST /orders (gigId, requirements) + Bearer Token
    GW->>GW: JwtAuthenticationFilter validates token & extracts claims
    GW->>GW: Mutate headers: X-User-Id, X-User-Role=ROLE_CLIENT
    GW->>OrderSvc: POST /orders (Headers + Body)

    OrderSvc->>OrderSvc: enforceClient(X-User-Role)
    OrderSvc->>GigSvc: OpenFeign GigClient GET /gigs/{gigId}
    GigSvc-->>OrderSvc: 200 OK (GigResponse: price, freelancerId, active)
    OrderSvc->>OrderSvc: Verify gig.active == true && freelancerId != clientId

    OrderSvc->>OrderDB: INSERT INTO orders (status=PENDING, agreed_price=gig.price)
    OrderDB-->>OrderSvc: Saved Order (id=orderId)

    OrderSvc->>WalletSvc: OpenFeign WalletClient POST /wallet/escrow/lock (orderId, clientId, amount)
    WalletSvc->>WalletDB: findByUserId(clientId)
    WalletDB-->>WalletSvc: Client Wallet
    WalletSvc->>WalletSvc: Verify availableBalance >= amount
    WalletSvc->>WalletSvc: availableBalance -= amount; escrowBalance += amount
    WalletSvc->>WalletDB: UPDATE wallets SET available_balance, escrow_balance
    WalletSvc->>WalletDB: INSERT INTO escrows (orderId, clientId, amount, status=LOCKED)
    WalletSvc->>WalletDB: INSERT INTO wallet_transactions (type=ESCROW_LOCK)
    WalletSvc-->>OrderSvc: 200 OK (ApiResponse<EscrowResponse>)

    OrderSvc-->>GW: 201 Created (ApiResponse<OrderResponse>)
    GW-->>Client: 201 Created (Order status: PENDING)
```

### Detailed Execution Steps

1. **Gateway Edge Ingestion**:
   - `JwtAuthenticationFilter` validates token signature ([JwtAuthenticationFilter.java:46](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L46)).
   - Gateway injects downstream identity headers: `X-User-Id`, `X-User-Role`, `X-User-Email` ([lines 59-73](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L59-L73)).
2. **Order Service Authorization & Validation**:
   - `OrderServiceImpl.createOrder` confirms caller has `ROLE_CLIENT` ([OrderServiceImpl.java:37](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L37)).
   - Invokes `GigClient.getGigById` via OpenFeign ([lines 40, 236-251](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L40)).
   - Checks `gig.isActive()` and prevents self-ordering (`freelancerId != authenticatedUserId`) ([lines 42-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L42-L49)).
3. **Pending Order Snapshot**:
   - Persists `Order` with `status=OrderStatus.PENDING` and locks `agreed_price=gig.getPrice()` ([lines 52-61](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L52-L61)).
4. **Escrow Locking Transaction**:
   - Calls `WalletClient.lockEscrow` ([lines 65-70](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L65-L70)).
   - In `EscrowServiceImpl.lockEscrow` ([EscrowServiceImpl.java:35-81](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/EscrowServiceImpl.java#L35-L81)):
     - Verifies `clientWallet.getAvailableBalance().compareTo(request.getAmount()) >= 0`.
     - Decrements `available_balance` and increments `escrow_balance` by exact order amount.
     - Saves `Escrow` entity with status `EscrowStatus.LOCKED`.
     - Records audit trail entry in `wallet_transactions` with `type=ESCROW_LOCK`.
5. **Compensating Rollback on Failure**:
   - If `WalletClient` throws `FeignException.BadRequest` (insufficient funds) or `SERVICE_UNAVAILABLE`, `OrderServiceImpl` catches the exception, deletes the pending order record, and throws a client-friendly error ([OrderServiceImpl.java:71-77](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L71-L77)).

---

## 4. Flow 3: Order Acceptance, Execution & Completion with Escrow Release

This workflow guides an order from initial acceptance through progress tracking, culminating in order completion and the transfer of locked escrow funds to the freelancer's available balance.

```mermaid
sequenceDiagram
    autonumber
    actor Freelancer
    participant GW as API Gateway (:8080)
    participant OrderSvc as Order Service (:8084)
    participant OrderDB as freelance_order_db (MySQL)
    participant WalletSvc as Wallet Service (:8085)
    participant WalletDB as freelance_wallet_db (MySQL)

    %% Step 1: Accept
    rect rgb(240, 255, 240)
    note right of Freelancer: Step 1: Order Acceptance
    Freelancer->>GW: PATCH /orders/{id}/accept + Bearer Token
    GW->>OrderSvc: PATCH /orders/{id}/accept (X-User-Id, X-User-Role=ROLE_FREELANCER)
    OrderSvc->>OrderDB: findById(orderId)
    OrderSvc->>OrderSvc: Verify freelancerId == X-User-Id && status == PENDING
    OrderSvc->>OrderDB: UPDATE orders SET status=ACCEPTED
    OrderSvc-->>GW: 200 OK (Order status: ACCEPTED)
    GW-->>Freelancer: 200 OK
    end

    %% Step 2: Start
    rect rgb(255, 255, 240)
    note right of Freelancer: Step 2: Start Execution
    Freelancer->>GW: PATCH /orders/{id}/start + Bearer Token
    GW->>OrderSvc: PATCH /orders/{id}/start
    OrderSvc->>OrderDB: findById(orderId)
    OrderSvc->>OrderSvc: Verify freelancerId == X-User-Id && status == ACCEPTED
    OrderSvc->>OrderDB: UPDATE orders SET status=IN_PROGRESS
    OrderSvc-->>GW: 200 OK (Order status: IN_PROGRESS)
    GW-->>Freelancer: 200 OK
    end

    %% Step 3: Complete & Release
    rect rgb(240, 248, 255)
    note right of Freelancer: Step 3: Completion & Escrow Release
    Freelancer->>GW: PATCH /orders/{id}/complete + Bearer Token
    GW->>OrderSvc: PATCH /orders/{id}/complete
    OrderSvc->>OrderDB: findById(orderId)
    OrderSvc->>OrderSvc: Verify freelancerId == X-User-Id && status == IN_PROGRESS

    OrderSvc->>WalletSvc: OpenFeign WalletClient POST /wallet/escrow/release (orderId, clientId, freelancerId, amount)
    WalletSvc->>WalletDB: findByOrderId(orderId)
    WalletDB-->>WalletSvc: Escrow entity (status=LOCKED)
    WalletSvc->>WalletDB: findByUserId(clientId) -> clientWallet
    WalletSvc->>WalletSvc: clientWallet.escrowBalance -= amount
    WalletSvc->>WalletDB: UPDATE wallets (Client)
    WalletSvc->>WalletDB: findByUserId(freelancerId) -> freelancerWallet
    WalletSvc->>WalletSvc: freelancerWallet.availableBalance += amount
    WalletSvc->>WalletDB: UPDATE wallets (Freelancer)
    WalletSvc->>WalletDB: UPDATE escrows SET status=RELEASED, freelancer_id=freelancerId
    WalletSvc->>WalletDB: INSERT INTO wallet_transactions (type=ESCROW_RELEASE, walletId=freelancerWallet.id)
    WalletSvc-->>OrderSvc: 200 OK (ApiResponse<EscrowResponse>)

    OrderSvc->>OrderDB: UPDATE orders SET status=COMPLETED
    OrderSvc-->>GW: 200 OK (ApiResponse<OrderResponse>)
    GW-->>Freelancer: 200 OK (Order status: COMPLETED)
    end
```

### Detailed Execution Steps

1. **Order Acceptance (`PATCH /orders/{id}/accept`)**:
   - `OrderServiceImpl.acceptOrder` verifies caller is `ROLE_FREELANCER` and owns the order (`order.getFreelancerId().equals(authenticatedUserId)`) ([OrderServiceImpl.java:124-131](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L124-L131)).
   - Enforces transition from `PENDING` $\to$ `ACCEPTED` ([lines 133-138](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L133-L138)).
2. **Execution Start (`PATCH /orders/{id}/start`)**:
   - `OrderServiceImpl.startOrder` enforces transition from `ACCEPTED` $\to$ `IN_PROGRESS` ([lines 155-161](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L155-L161)).
3. **Completion & Escrow Release (`PATCH /orders/{id}/complete`)**:
   - Verifies `order.getStatus() == OrderStatus.IN_PROGRESS` ([lines 177-179](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L177-L179)).
   - Invokes `WalletClient.releaseEscrow` ([lines 182-192](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L182-L192)).
   - In `EscrowServiceImpl.releaseEscrow` ([EscrowServiceImpl.java:85-131](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/EscrowServiceImpl.java#L85-L131)):
     - Checks idempotency: if already `RELEASED`, returns immediately.
     - Checks status is `LOCKED`.
     - Deducts contract amount from Client's `escrow_balance`.
     - Credits contract amount to Freelancer's `available_balance`.
     - Updates `Escrow` entity to `RELEASED`.
     - Appends transaction record `TransactionType.ESCROW_RELEASE` for freelancer.
   - Updates order status to `OrderStatus.COMPLETED` in `freelance_order_db` ([OrderServiceImpl.java:194-196](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L194-L196)).

---

## 5. Flow 4: Order Cancellation with Escrow Refund

This workflow cancels an active order (requested by client, freelancer, or administrator) and guarantees that reserved escrow funds return to the client's available balance.

```mermaid
sequenceDiagram
    autonumber
    actor Participant as Client / Freelancer / Admin
    participant GW as API Gateway (:8080)
    participant OrderSvc as Order Service (:8084)
    participant OrderDB as freelance_order_db (MySQL)
    participant WalletSvc as Wallet Service (:8085)
    participant WalletDB as freelance_wallet_db (MySQL)

    Participant->>GW: PATCH /orders/{id}/cancel + Bearer Token
    GW->>OrderSvc: PATCH /orders/{id}/cancel (Headers + Path)
    OrderSvc->>OrderDB: findById(orderId)
    OrderDB-->>OrderSvc: Order entity

    OrderSvc->>OrderSvc: Check permission (isClient || isFreelancer || isAdmin)
    OrderSvc->>OrderSvc: Verify status != COMPLETED && status != CANCELLED

    OrderSvc->>WalletSvc: OpenFeign WalletClient POST /wallet/escrow/refund (orderId, clientId, amount)
    WalletSvc->>WalletDB: findByOrderId(orderId)
    WalletDB-->>WalletSvc: Escrow entity (status=LOCKED)
    WalletSvc->>WalletSvc: Check escrow.status == LOCKED
    WalletSvc->>WalletDB: findByUserId(clientId) -> clientWallet
    WalletSvc->>WalletSvc: clientWallet.escrowBalance -= amount
    WalletSvc->>WalletSvc: clientWallet.availableBalance += amount
    WalletSvc->>WalletDB: UPDATE wallets (Client)
    WalletSvc->>WalletDB: UPDATE escrows SET status=REFUNDED
    WalletSvc->>WalletDB: INSERT INTO wallet_transactions (type=ESCROW_REFUND, walletId=clientWallet.id)
    WalletSvc-->>OrderSvc: 200 OK (ApiResponse<EscrowResponse>)

    OrderSvc->>OrderDB: UPDATE orders SET status=CANCELLED
    OrderSvc-->>GW: 200 OK (ApiResponse<OrderResponse>)
    GW-->>Participant: 200 OK (Order status: CANCELLED)
```

### Detailed Execution Steps

1. **Authorization & State Validation**:
   - `OrderServiceImpl.cancelOrder` verifies that the caller is the purchasing client, assigned freelancer, or an admin ([OrderServiceImpl.java:207-213](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L207-L213)).
   - Checks that the order is not already `COMPLETED` or `CANCELLED` ([lines 215-217](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L215-L217)).
2. **Escrow Refund Coordination**:
   - Calls `WalletClient.refundEscrow` ([lines 220-229](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L220-L229)).
   - In `EscrowServiceImpl.refundEscrow` ([EscrowServiceImpl.java:135-176](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/service/impl/EscrowServiceImpl.java#L135-L176)):
     - Checks idempotency: if already `REFUNDED`, returns existing escrow.
     - Confirms `escrow.getStatus() == EscrowStatus.LOCKED`.
     - Validates client's `escrow_balance` and decrements it by the order amount.
     - Increments client's `available_balance` by the order amount.
     - Updates `Escrow` entity status to `REFUNDED`.
     - Logs `TransactionType.ESCROW_REFUND` in `wallet_transactions`.
3. **Order State Finalization**:
   - Updates order status to `OrderStatus.CANCELLED` in `freelance_order_db` ([OrderServiceImpl.java:231-233](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L231-L233)).

---

## 6. Flow 5: Review Submission & Verification

This workflow enables clients to rate and review completed gigs, verifying completion status and client ownership through an OpenFeign call to the Order Service before writing to the review database.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant GW as API Gateway (:8080)
    participant ReviewSvc as Review Service (:8086)
    participant ReviewDB as freelance_review_db (MySQL)
    participant OrderSvc as Order Service (:8084)

    Client->>GW: POST /reviews (orderId, rating, comment) + Bearer Token
    GW->>GW: JwtAuthenticationFilter validates token & injects headers
    GW->>ReviewSvc: POST /reviews (X-User-Id, X-User-Role=ROLE_CLIENT)

    ReviewSvc->>ReviewSvc: enforceClient(X-User-Role)
    ReviewSvc->>ReviewDB: existsByOrderId(orderId)
    ReviewDB-->>ReviewSvc: false (Verify strictly 1 review per order)

    ReviewSvc->>OrderSvc: OpenFeign OrderClient GET /orders/{orderId}
    OrderSvc-->>ReviewSvc: 200 OK (OrderResponse: status, clientId, freelancerId, gigId)

    ReviewSvc->>ReviewSvc: Verify order.status == "COMPLETED"
    ReviewSvc->>ReviewSvc: Verify order.clientId == X-User-Id

    ReviewSvc->>ReviewDB: INSERT INTO reviews (orderId, clientId, freelancerId, gigId, rating, comment)
    ReviewDB-->>ReviewSvc: Saved Review (id=reviewId)

    ReviewSvc-->>GW: 201 Created (ApiResponse<ReviewResponse>)
    GW-->>Client: 201 Created with Review Details
```

### Detailed Execution Steps

1. **Authentication & Invariant Validation**:
   - Gateway validates client JWT and passes `X-User-Id` and `X-User-Role` ([JwtAuthenticationFilter.java:59-73](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java#L59-L73)).
   - `ReviewServiceImpl.createReview` enforces that caller role is `ROLE_CLIENT` ([ReviewServiceImpl.java:31](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L31)).
   - Checks `reviewRepository.existsByOrderId(request.getOrderId())`: if true, throws `ConflictException("A review has already been submitted for this order")` ([lines 34-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L34-L36)).
2. **Order Verification via OpenFeign**:
   - Calls `OrderClient.getOrderById(orderId, authenticatedUserId, userRole)` targeting `order-service` ([lines 39, 111-128](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L39)).
   - Validates that `order.getStatus()` is strictly `COMPLETED` ([lines 42-44](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L42-L44)).
   - Validates client ownership: `order.getClientId().equals(authenticatedUserId)` ([lines 47-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L47-L49)).
3. **Review Persistence**:
   - Builds `Review` entity populating `freelancerId` and `gigId` directly from the verified order snapshot.
   - Saves record in `freelance_review_db` and returns HTTP `201 Created` with `ReviewResponse` ([lines 52-63](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L52-L63)).
