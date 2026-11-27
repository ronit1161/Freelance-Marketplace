# Microservices Backend Audit
## Freelance Marketplace

**Scope and evidence.** Inspected `microservices/` as the current microservice implementation, plus the separate legacy `backend/` project and project docs. Findings cite paths relative to repository root. Audited source/config statically. Maven test invocation was attempted but Maven could not access its local repository (`~/.m2` operation not permitted); no source was changed. Where runtime behavior requires executing services, it is identified as not verified.

### 1. Executive Summary

The repository contains a real Spring Cloud microservices implementation, but it is still a college/demo architecture with several material integrity and security gaps. The six Java domain services have separate database/schema names and use API contracts instead of cross-service JPA entities. Eureka and Gateway are present; Feign is used for order-to-gig/wallet, auth-to-user, and review-to-order calls. No Config Server, broker, or separate Admin service is present. A Python AI service is also in Compose/Gateway, while notification service appears in docs/routes but is absent from Compose and the Java reactor.

Boundaries are mostly understandable, with auth/user split creating a synchronous registration dependency and user/admin management capabilities incomplete. Database isolation is logical (separate schemas on one MySQL instance and one shared DB credential), not infrastructure isolation. Order and wallet updates span independent transactions; wallet idempotency helps, but there is no durable recovery mechanism for partial failures. The Gateway validates JWTs, and services perform important role/ownership checks, but service-level JWT validation/configuration is inconsistent and wallet internal endpoints appear callable by any authenticated user. The default shared JWT secret and MySQL credentials are unsafe for deployment.

Docker Compose is plausibly intended to run the Java stack, but has an actionable startup configuration defect: Eureka waits only for `service_started`, while Docker profile/configuration and dependency readiness have not been runtime-verified. Maven build/test status is blocked by sandbox access to `~/.m2`; it is not evidence of a code compilation failure. AWS readiness is low-to-moderate: images and environment variables exist, but secrets, DB topology, public exposure, health checks and service discovery need work.

Issue counts in this report: **2 critical, 6 high, 8 medium, 5 low**. These reflect findings below and classify the most consequential verified risks; they are not a static-analysis score.

### 2. Current Microservices Architecture

```mermaid
flowchart TD
  FE[React frontend] --> GW[API Gateway :8080]
  GW --> E[Eureka :8761]
  GW --> A[Auth Service :8081]
  GW --> U[User Service :8082]
  GW --> G[Gig / Category Service :8083]
  GW --> O[Order Service :8084]
  GW --> W[Wallet Service :8085]
  GW --> R[Review Service :8086]
  GW --> AI[Python AI service :8000]
  A -->|Feign profile init| U
  O -->|Feign gig lookup| G
  O -->|Feign lock/release/refund| W
  R -->|Feign order validation| O
  A --> DA[(freelance_auth_db)]
  U --> DU[(freelance_user_db)]
  G --> DG[(freelance_gig_db)]
  O --> DO[(freelance_order_db)]
  W --> DW[(freelance_wallet_db)]
  R --> DR[(freelance_review_db)]
  DA & DU & DG & DO & DW & DR --> MYSQL[(One MySQL container / server)]
  E -. registrations .- A
  E -. registrations .- U
  E -. registrations .- G
  E -. registrations .- O
  E -. registrations .- W
  E -. registrations .- R
  E -. registrations .- GW
```

Frontend presence is based on repository docs; the actual frontend runtime call configuration was not verified here. Notification is not drawn because only stale/documentary references were found, not a running service in Compose.

### 3. Service Inventory

| Service | Responsibility | Database | Status |
|---|---|---|---|
| Auth | Credentials, login, JWT, admin user listing/blocking | `freelance_auth_db` | Implemented; sync profile initialization |
| User | Public profile/freelancer profile | `freelance_user_db` | Implemented; identity duplicated by ID |
| Gig | Gigs and categories | `freelance_gig_db` | Implemented; combines closely related catalog domains |
| Order | Order lifecycle and workflow orchestration | `freelance_order_db` | Implemented; calls Gig and Wallet |
| Wallet | Balances, transactions, escrow | `freelance_wallet_db` | Implemented; internal escrow endpoints need trust controls |
| Review | Reviews and order eligibility check | `freelance_review_db` | Implemented; calls Order |
| API Gateway | Routing, CORS, JWT validation | None | Implemented |
| Discovery Server | Eureka registry | None | Implemented |
| AI service | AI endpoints | None identified | Python service referenced by Gateway; Compose presence unclear (not in shown Compose) |
| Notification | Documentation/API route reference | Unable to verify | No Java module or Compose service found |

The six Java services are reasonable for the stated domain, though Auth and User could be combined to reduce registration coupling. Category correctly shares Gig's catalog boundary. Admin is a role/capability, not a distinct service.

### 4. Service Boundary Analysis

- **Auth** (`microservices/auth-service`): owns `AuthUser` credentials, role, active/block state, JWT issuance. Should not own profile details or gig/order data. Depends on User during registration. Boundary is understandable but registration becomes distributed and can leave an orphan credential if profile initialization fails.
- **User** (`microservices/user-service`): owns profile details keyed by auth user ID. Must not own credentials or wallet balance. No cross-service JPA links found. Separation is technically clean but currently thin and synchronously provisioned.
- **Gig** (`microservices/gig-service`): owns Gig and Category; no user entity relation, stores freelancer ID. Order depends on gig lookup. Good boundary; no user profile enrichment call identified.
- **Order** (`microservices/order-service`): owns order lifecycle and agreed-price snapshot; stores client/freelancer/gig IDs, not their entities. Depends on Gig for pricing/owner and Wallet for escrow. Sensible orchestration role, but external side effects in local DB transactions are not atomic.
- **Wallet** (`microservices/wallet-service`): owns Wallet, Escrow, WalletTransaction. User/order references are IDs and no cross-service foreign keys are evident. Good ownership. Escrow operations should be internal/trusted and authenticated as service-level operations.
- **Review** (`microservices/review-service`): owns review records, stores IDs; validates order by calling Order. Good boundary; synchronous validation is appropriate at this scale.
- **Gateway/Discovery**: infrastructure only; no evidence of domain persistence. Gateway currently has custom auth logic and routes.

### 5. Database-per-Service Analysis

Each Java service has a different database name in its `application.yml`; Compose starts a single MySQL container and init script. Thus schema ownership is separated, but services share one server, credentials and operational failure domain. I found no cross-service JPA relationships, shared repositories or direct cross-database queries in inspected code. References across domains are scalar IDs, which is appropriate. There is no proof that separate MySQL users/grants restrict each service to its own schema; Compose supplies the same `MYSQL_USER`/password to all. Hibernate `ddl-auto: update` is enabled across services, with no migration tool observed. This is a **logical database-per-service** arrangement, not independent database infrastructure.

### 6. Inter-Service Communication

| Caller | Target | Purpose | Communication | Failure Handling |
|---|---|---|---|---|
| Auth | User | Create profile during registration | OpenFeign `POST /users/internal/init` | Catches broad exception; returns 503; auth row may already be saved because remote DB is not rolled back |
| Order | Gig | Fetch gig, owner, price and active state | OpenFeign `GET /gigs/{id}` | Maps 404 and general Feign failures; no explicit timeout/fallback observed |
| Order | Wallet | Lock escrow, release on completion, refund on cancel | OpenFeign `POST /wallet/escrow/{lock,release,refund}` | Broad exception handling; create attempts local delete; completion/cancel may have ambiguous outcome |
| Review | Order | Check order visibility/status/owner | OpenFeign `GET /orders/{id}` with caller identity headers | Handles 404/403 and general Feign failures; no explicit timeout/fallback observed |
| Gateway | AI | Route AI API | HTTP URI from `AI_SERVICE_URL`, default localhost | Runtime resolution not verified |

Feign clients use Eureka service IDs. No circular dependency found: Auth→User, Order→Gig/Wallet, Review→Order. Calls are synchronous and limited. Default localhost fallbacks in application config are appropriate for local execution, but Docker overrides Eureka and MySQL hosts. Explicit connection/read timeouts are not apparent in configuration. No messaging found.

### 7. Eureka Analysis

Eureka server is in `microservices/discovery-server`; Java apps declare service names matching Gateway IDs (`auth-service`, `user-service`, `gig-service`, `order-service`, `wallet-service`, `review-service`). Compose sets `EUREKA_SERVER_URL=http://discovery-server:8761/eureka/` and per-container host names. Gateway uses `lb://...` routes. Local defaults point to localhost, as expected outside containers. Compose waits for `service_started`, not registry readiness; Eureka healthcheck is absent. Actual registration/health status cannot be confirmed without running the stack. Eureka is not present in `backend/` monolith by evidence inspected.

### 8. API Gateway Analysis

Gateway routes `/auth/**`, `/users/**`, `/gigs/**`, `/categories/**`, `/orders/**`, `/wallet/**`, `/reviews/**`, `/notifications/**`, and `/api/v1/ai/**`. First seven Java routes align with controller base paths; notification route target is unresolved because service is absent from Compose/reactor. AI route defaults to `localhost:8000`, which points inside the Gateway container in Compose unless overridden; Compose does not set `AI_SERVICE_URL` in the inspected file. This is a **likely Docker routing bug**. Discovery locator is also enabled, potentially exposing discovery-generated routes beyond explicitly declared routes.

CORS permits any origin pattern with credentials, a risky production combination. Gateway JWT filter protects most paths, but methods/role-specific access should remain enforced in services. No gateway-specific standardized error body was verified.

| Public Path | Target Service | Method | Authentication |
|---|---|---|---|
| `/auth/**` | Auth | Controller methods | Login/register public; current-user/admin routes protected |
| `/users/**` | User | Controller methods | Depends on Gateway public-path logic; service-level checks require inspection/runtime verification |
| `/gigs/**`, `/categories/**` | Gig | GET/POST/PUT/DELETE | Public browse likely; mutations require freelancer/admin checks in service/controller |
| `/orders/**` | Order | GET/POST/PUT etc. | JWT plus explicit role/ownership checks |
| `/wallet/**` | Wallet | GET/POST | JWT; escrow internal operation access needs strengthening |
| `/reviews/**` | Review | GET/POST/DELETE | JWT on writes; role/ownership checks in service |
| `/notifications/**` | Missing target | Any | Unresolved route |
| `/api/v1/ai/**` | Python AI | Any | Runtime and auth behavior not verified |

### 9. Security Architecture Analysis

Auth uses BCrypt and rejects public ADMIN registration (`AuthServiceImpl`). JWT generation and Gateway validation use the same environment-backed secret, but both have an insecure committed default in their YAML files and Compose fallback. Gateway validates tokens and forwards identity headers. Several business services enforce roles/ownership in their services; this is good defense in depth. However, backend service JWT validation is not consistently evident in all services: downstream identity is derived from Gateway headers, making direct service access trust-sensitive. Compose does not publish domain-service ports, which helps locally, but network access still exists between containers. Wallet escrow controller methods must not trust mere caller-provided IDs; no service-to-service credential or signed internal identity is apparent. Exact per-service security config should be reviewed further before deployment.

Role vocabulary is `ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN` internally. JWT includes user identity, username/email and role; no password claim observed. Token revocation after block is limited to login-time checks unless downstream rechecks account state (not observed), so already issued tokens may remain valid until expiration.

### 10. Authentication & JWT Flow

Register: Gateway public route → Auth validates role/uniqueness, BCrypt hashes and saves `AuthUser` → Feign initializes profile in User → Auth generates JWT. Profile failure returns 503 but cannot undo committed/independently persisted profile state atomically. Login verifies password and account state, then issues JWT. Gateway verifies signature/expiry and adds identity headers for protected requests. Backend should validate JWT itself or accept identity only from a network-restricted, authenticated Gateway; the latter trust assumption is not robustly enforced in code/config.

### 11. Order Workflow Analysis

Create order fetches Gig, checks active/self-order, persists `PENDING` with agreed price, then asks Wallet to lock funds. On wallet failure, it deletes the saved order and returns an error. The order DB transaction cannot atomically coordinate Wallet's transaction; cleanup can fail or the request outcome can be ambiguous. `accept` and `start` enforce assigned freelancer and status transitions. `complete` releases escrow first, then marks order completed. If DB commit fails after release, funds are paid while order is not completed; retries rely on wallet idempotency. Cancellation similarly refunds first then saves cancelled status. Cancellation is allowed to either party/admin in any nonterminal status; verify desired business policy. No explicit concurrency/version locking was identified in the reviewed path, leaving simultaneous transitions a potential race.

### 12. Wallet / Escrow Workflow Analysis

Wallet owns available/escrow balances, escrow row and transaction rows in local transactions. Lock moves client funds and creates escrow/transaction; duplicate order lock returns existing locked escrow. Release subtracts client escrow and credits freelancer, updates escrow and records freelancer transaction. Refund shifts escrow back to client and records transaction. Local `@Transactional` protects wallet's own DB updates. It does not make Order and Wallet atomic. No transaction status pending/failure record model or recovery/reconciliation path is evident; wallet transaction statuses in the original concept are not obviously represented. Deposit endpoint is a virtual balance operation and must be treated as demo-only.

Potential correctness issues include concurrent balance modification without optimistic/pessimistic locking, and weak authorization on escrow endpoints. Idempotent escrow status checks reduce duplicate effects but do not authenticate the caller or verify request amount/client against stored escrow on release/refund in all fields. Refund/release accept request data while using escrow amount; client ID mismatch handling must be verified (release lookup uses supplied client wallet). This is an important integrity surface.

### 13. Review Workflow Analysis

Review service checks one-review-per-order, calls Order, verifies completed status and client ownership, then stores IDs/rating/comment. Request validation should enforce rating 1–5 at DTO boundary; exact annotations require runtime/test validation. A duplicate check followed by insert can race unless database uniqueness exists; inspect schema/entity uniqueness before relying on once-only rule. Read endpoints appear public by Gateway pattern logic; delete owner/admin authorization is in service. Review and average-rating integration back into Gig browsing was not established.

### 14. Admin Architecture Analysis

There is no Admin service. Admin is a seeded/authenticated role (`AdminDataInitializer`) and admin user listing/blocking lives in Auth; category management in Gig; order management in Order; review management in Review; wallet views in Wallet. No evidence of one Admin service directly querying other DBs. Admin coverage is incomplete against the requested scope: user deletion, wallet/transaction administrative views and service-wide data aggregation need verification. Keeping admin operations within owning services is appropriate.

### 15. DTO/API Contract Analysis

Services have request/response DTOs and Feign-local DTO copies, which avoid persistence entity leakage. Shared modules contain common response/role/exceptions and profile initialization DTO. Sharing small stable primitives is acceptable; shared mutable domain entities/repositories were not found. Feign DTO contracts can drift from target service DTOs and need contract tests. Sensitive password hash appears excluded from response mapping by reviewed code. API error consistency is undermined by service-specific handlers and mixed shared exception usage; inspect handler behavior below.

### 16. Error Handling Analysis

Each domain service has `GlobalExceptionHandler`; shared exception module contains `ErrorResponse` and typed exceptions. Order/Review explicitly map selected Feign statuses to 404/403/503. Auth maps profile initialization failure to 503. No comprehensive gateway Feign/route error contract was demonstrated. Broad `catch (Exception)` can hide programming errors as service-unavailable responses. Runtime validation and exact status mapping were not exhaustively executed. Avoid exposing stack traces; source review did not establish leakage.

### 17. Configuration Analysis

No Config Server found. Service properties are environment-overridable, but default MySQL credentials (`root`/`manager`), JWT secret, Compose MySQL credentials, and shared JWT fallback are committed. Compose fallback values make the system easy to start but unsuitable for AWS. `ddl-auto: update` is enabled for each service; no migration directory/tool found. This creates startup-time schema mutation and weakens repeatable deployment. Application configuration is service-local and manageable for this project.

### 18. Docker Analysis

`microservices/docker-compose.yml` includes one MySQL, Eureka, six Java services and Gateway; all share a bridge network. MySQL healthcheck exists and services wait for its health. Eureka has no healthcheck and consumers wait only for `service_started`, so initial registration/discovery can race. Only Gateway and Eureka expose host ports; internal services remain unbound. Compose AI route has no explicit AI container or override, so AI calls likely fail in the container. Notification route is not backed by a listed service. Actual `docker compose config/up` could not be verified. `init.sql` and Dockerfiles exist. The same MySQL login is used by all apps; schema grants are not demonstrated.

### 19. AWS Deployment Readiness

Container packaging and environment configuration provide a starting point. Before AWS deployment: replace defaults with managed secrets, configure an external managed MySQL database and per-service least-privilege credentials, use reachable service discovery or explicit internal service endpoints appropriate to target platform, restrict internal service access, define health/readiness checks and startup behavior, configure AI endpoint or remove stale route, and set production CORS. No Kubernetes/EKS is required. Whether Eureka is operationally useful on the chosen AWS hosting model is a deployment choice.

### 20. Microservice Anti-Patterns

Major issues counted: insecure shared/default secrets; distributed registration/order-wallet workflows without recovery; Wallet internal escrow trust surface; one shared MySQL instance/credential; Gateway auth trust propagated as headers; stale Gateway routes/configuration. No shared JPA entities/repos, direct cross-service DB access, or circular service dependencies found. Six domain services are not excessive for this domain, although Auth/User split is debatable. No Kafka/event sourcing recommendation is warranted.

### 21. Code Quality Issues

Order service combines orchestration, validation, status transitions and Feign error translation; this is acceptable at current scale but `OrderServiceImpl` is a growing workflow class. Broad exception catches can mask unexpected faults. `AuthServiceImpl` contains auth and admin user operations. Shared module is small. Static source listing indicates notification API docs and AI code are not aligned with Java Compose inventory. Exact dead-code/dependency analysis was not completed.

### 22. Testing Analysis

Tests exist for Auth, Gateway JWT filter, Gig, Order, Wallet and Review (test resources and test source trees found); coverage of User and integration behavior appears thinner. Unit tests cannot prove Docker discovery, cross-service timeout/failure behavior, authorization at direct service endpoints, concurrent wallet updates, or partial failure recovery. Highest-value gaps: order-wallet failure/retry tests, escrow idempotency/concurrency and mismatch authorization, order transition/ownership tests, registration profile initialization failure, review duplicate/rating validation, and Compose smoke/integration checks. Do not target 100% coverage.

### 23. Build Results

Attempted `mvn -q test` from `microservices/`. Maven failed before project build because it could not write tracking data in `/Users/naveen/.m2/repository/...` (`Operation not permitted`). **Build/test status: not verified due to environment permissions**, not a code failure. No dependencies were installed and no application code was modified. Legacy `backend/` build was not run.

### 24. Critical Problems

#### CRITICAL-001
**Location:** `microservices/auth-service/src/main/resources/application.yml`, `microservices/api-gateway/src/main/resources/application.yml`, `microservices/docker-compose.yml`
**Problem:** JWT signing secret has a committed fallback shared by Auth and Gateway.
**Impact:** Anyone with repository access can forge tokens in environments that retain defaults.
**Recommended Fix:** Require a strong deployment secret through secret management; fail startup when missing outside local profile.

#### CRITICAL-002
**Location:** `microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java`; Gateway filter/config
**Problem:** Escrow mutation endpoints are routed publicly and rely on caller-supplied IDs; no distinct service authentication is evident.
**Impact:** Authenticated callers may attempt to trigger or manipulate escrow operations for arbitrary orders/users if role/ownership checks are absent at the endpoint/service boundary.
**Recommended Fix:** Restrict escrow methods to trusted Order service identity and validate all request IDs/amounts against stored escrow; retain user-facing wallet authorization separately.

### 25. High Priority Problems

#### HIGH-001
**Location:** `microservices/order-service/.../OrderServiceImpl.java`, `microservices/wallet-service/.../EscrowServiceImpl.java`
**Problem:** Order state and wallet escrow mutations are separate database transactions with side effects before local commit.
**Impact:** Partial failures can leave order and money state inconsistent.
**Recommended Fix:** Keep the simple synchronous design but add durable operation state/retry/reconciliation and verify idempotency for each terminal transition.

#### HIGH-002
**Location:** all `microservices/*-service/src/main/resources/application.yml`; `microservices/docker-compose.yml`
**Problem:** All services share one MySQL account and Hibernate `ddl-auto: update`.
**Impact:** Weak service-level isolation and non-repeatable schema changes.
**Recommended Fix:** Use per-service DB users/grants and versioned migrations for demo deployment.

#### HIGH-003
**Location:** service controllers/security and `microservices/api-gateway/src/main/java/.../JwtAuthenticationFilter.java`
**Problem:** Downstream services appear to trust forwarded identity headers; direct-service authentication boundary is not consistently enforced.
**Impact:** If a service is reachable outside Gateway or a caller can supply spoofed headers, authorization can be bypassed.
**Recommended Fix:** Validate JWT in each service or enforce private networking plus authenticated gateway-to-service identity; strip untrusted identity headers at Gateway.

#### HIGH-004
**Location:** `microservices/docker-compose.yml`; `microservices/api-gateway/src/main/resources/application.yml`
**Problem:** AI route defaults to localhost from inside Gateway container, and no AI container/URL override appears in Compose.
**Impact:** AI route is likely unreachable in Docker.
**Recommended Fix:** Add/configure the intended AI target or disable the route in the Compose profile.

#### HIGH-005
**Location:** `microservices/auth-service/.../AuthServiceImpl.java`
**Problem:** Registration saves credentials before remote profile initialization; remote service failure cannot roll back the other database.
**Impact:** Orphaned auth accounts and retries blocked by duplicate email/username.
**Recommended Fix:** Implement compensation/retry with a clear pending registration state, or combine profile and credentials for this project.

#### HIGH-006
**Location:** `microservices/docker-compose.yml`, discovery config
**Problem:** Eureka consumers start after server process start, not health/readiness; startup race is possible.
**Impact:** Initial service discovery and Gateway routing can fail intermittently.
**Recommended Fix:** Add Eureka readiness healthcheck and use healthy dependency condition or bounded client retry.

### 26. Medium Priority Problems

- **MED-001** (`microservices/api-gateway/src/main/resources/application.yml`): permissive wildcard CORS with credentials; restrict origins for deployment.
- **MED-002** (Gateway routes and Compose): `/notifications/**` targets an absent service; remove or implement the route.
- **MED-003** (`microservices/order-service`): no explicit Feign timeouts/fallbacks observed; bound waits and map errors consistently.
- **MED-004** (`OrderServiceImpl`, `EscrowServiceImpl`): possible concurrent order transitions/balance lost updates; add version/locking and tests.
- **MED-005** (`microservices/*/application.yml`): default local DB credentials remain in service config; require environment-provided credentials in deployment.
- **MED-006** (`microservices/auth-service`): blocked users' already-issued JWTs may remain valid until expiry.
- **MED-007** (API DTO/entity validation): ensure request validation (especially rating 1–5, amount positivity, required requirements) is enforced and tested.
- **MED-008** (`microservices`): docs/Compose/reactor inventory mismatch around AI/notifications; correct operational documentation.

### 27. Low Priority Problems

- **LOW-001:** Auth/User split adds registration call coupling for limited domain complexity.
- **LOW-002:** `ddl-auto: update` should be limited to local development (also noted high for deployment impact).
- **LOW-003:** Gateway discovery locator may create routes in addition to explicit routes; disable if unused.
- **LOW-004:** Shared common DTO module can create version coupling; keep contracts small and stable.
- **LOW-005:** Admin service aggregation screens may require multiple frontend calls; acceptable for project scale unless usability demands aggregation.

### 28. Recommended Architecture

Keep Gateway, Auth/User (combine if simplifying registration is more important than separate scaling), Gig+Category, Order, Wallet, and Review. Keep Admin as a role enforced in owning services. Keep separate schemas and scalar cross-service IDs. Use Gateway for routing and JWT validation, while each service enforces domain authorization and either validates JWT or receives identity through a private, trusted boundary. Order can synchronously orchestrate Gig and Wallet at this scale; add idempotent operations and a small persisted recovery state rather than a broker. Retain Eureka only if it materially helps local/AWS runtime; do not introduce Config Server or Kafka for this project.

### 29. Recommended Service Dependency Diagram

```mermaid
flowchart LR
  Gateway --> Auth
  Gateway --> User
  Gateway --> Catalog[Gig + Category]
  Gateway --> Order
  Gateway --> Wallet
  Gateway --> Review
  Auth --> User
  Order --> Catalog
  Order --> Wallet
  Review --> Order
```

No circular dependencies were found.

### 30. Recommended Development/Refactoring Order

- **P0:** Replace JWT/MySQL default secrets; lock down escrow endpoints and verify ownership against persisted escrow.
- **P0:** Add integration tests for create/complete/cancel order partial failures and retry behavior.
- **P1:** Add bounded Feign timeouts, Eureka readiness, and reliable Docker AI/notification route configuration.
- **P1:** Enforce database least privilege and introduce migration-based schema changes before shared/demo deployment.
- **P1:** Ensure service-side JWT/identity trust boundary and authorization coverage.
- **P2:** Decide whether to combine Auth/User; reconcile docs and test coverage; tighten CORS and disable unused locator routes.

### 31. Interview Readiness

The project is explainable as a microservice demo: clear ownership, discovery, gateway routing, Feign contracts, and a separated wallet/order flow are present. It is not yet strong enough to claim production-ready independence or financial consistency. An interviewer is likely to ask: How can the gateway identity headers be trusted? What happens if escrow succeeds but order commit fails? How do duplicate requests avoid double payment? Why do all services share one MySQL credential? What happens when Eureka is not ready? Why is Auth split from User if registration requires both? How are schema changes and service contracts tested? Be ready to describe these limitations and the simple fixes above.
