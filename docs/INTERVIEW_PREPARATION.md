# Freelance Marketplace — Technical Interview Preparation Handbook

> **Source-grounded guide.** Project claims below are based on files under `backend/`, `microservices/`, and `frontend/` as inspected in this repository. General interview answers are labeled **General**; repository-specific facts are labeled **Project**. Secrets and credential values are intentionally omitted. The repository contains both a legacy/standalone Spring application and a newer service-oriented implementation; do not describe them as one deployed application without qualification.

## Table of Contents

1. [Project overview](#1-project-overview)
2. [Core Java](#2-core-java)
3. [Data structures and algorithms](#3-data-structures-and-algorithms)
4. [Spring Framework and Spring Boot](#4-spring-framework-and-spring-boot)
5. [REST API and HTTP](#5-rest-api-and-http)
6. [Spring Security and JWT](#6-spring-security-and-jwt)
7. [Hibernate and Spring Data JPA](#7-hibernate-and-spring-data-jpa)
8. [Microservices and distributed systems](#8-microservices-and-distributed-systems)
9. [Database, SQL and DBMS](#9-database-sql-and-dbms)
10. [JavaScript](#10-javascript)
11. [React.js](#11-reactjs)
12. [Docker and deployment](#12-docker-and-deployment)
13. [AI integration and GenAI](#13-ai-integration-and-genai)
14. [Project-specific interview questions](#14-project-specific-interview-questions)
15. [Scenario-based and system design questions](#15-scenario-based-and-system-design-questions)
16. [Debugging and code review](#16-debugging-and-code-review)
17. [Cybersecurity product fundamentals](#17-technical-fundamentals-for-a-cybersecurity-product-company)
18. [Coding round practice](#18-coding-round-practice)
19. [Interview follow-up questions](#19-interview-follow-up-questions)
20. [Rapid revision](#20-rapid-revision)

---

## 1. Project overview

### 1.1 Introduction and problem statement

**Project.** Freelance Marketplace supports client and freelancer accounts, service listings (“gigs”), orders, wallet/escrow operations, reviews, administrative management, and AI-assisted gig text generation. The browser UI is a React/Vite application. The repository has a modular Spring Boot backend at `backend/` and a distinct microservices stack at `microservices/`. The latter includes Java services, Eureka, Spring Cloud Gateway, a FastAPI AI service, and .NET notification components. These two backend implementations overlap in domain scope and should be treated as separate implementation generations until deployment wiring proves otherwise.

**Problem.** A marketplace needs discovery of services, role-appropriate workflows, order lifecycle management, payment-like accounting, and trust signals. This repository implements these workflows as application features; it does not establish that real external payment processing or production-grade settlement is present.

### 1.2 Requirements

| Type | Requirements represented in the code |
|---|---|
| Functional | Register/login; profile management; browse and manage gigs/categories; place and manage orders; wallet operations and transaction history; reviews; admin screens/APIs; AI-generated gig draft; notifications API surface. |
| Roles | `CLIENT`, `FREELANCER`, `ADMIN` appear in frontend and Java role models. Exact enforcement varies by service and route; frontend route guards alone are not security controls. |
| Non-functional goals | Separate deployment units, discoverable services, JWT-based stateless calls, persistent relational data, API validation/exception mapping, containerized local deployment. These are design goals, not proof of production availability, observability, or resilience. |

### 1.3 Technology stack and layout

| Area | Verified technologies / locations |
|---|---|
| UI | React, JavaScript, React Router, Axios, Vite, Tailwind-related configuration; `frontend/src/app`, `features`, `components`, `context`, `hooks`, `services`. |
| Legacy backend | Java/Spring Boot, Spring Data JPA, Hibernate, MySQL, JWT; `backend/src/main/java/com/freelancemarketplace`. |
| Microservices | Maven multi-module; Spring Boot/Cloud, Eureka, Gateway, JPA, MySQL; `microservices/`. |
| AI | Python FastAPI, Pydantic, Google GenAI SDK, configured default model `gemini-2.0-flash`; `microservices/ai-service`. |
| Notifications | .NET projects `notification-service` and `notification-api`; their runtime integration with the Java stack is incomplete/unclear. |
| Containers | `microservices/docker-compose.yml`, service Dockerfiles, MySQL init SQL. |

### 1.4 Architecture diagram

```mermaid
flowchart LR
  Browser[React Vite frontend] -->|Axios / Bearer JWT| GW[Spring Cloud API Gateway :8080]
  GW -->|lb:// via Eureka| AUTH[Auth service]
  GW --> USER[User service]
  GW --> GIG[Gig service]
  GW --> ORDER[Order service]
  GW --> WALLET[Wallet service]
  GW --> REVIEW[Review service]
  EUREKA[Eureka discovery :8761] -. registry .-> GW
  EUREKA -. registry .-> AUTH
  EUREKA -. registry .-> USER
  EUREKA -. registry .-> GIG
  EUREKA -. registry .-> ORDER
  EUREKA -. registry .-> WALLET
  EUREKA -. registry .-> REVIEW
  AUTH --> DB[(MySQL; logical DB per service)]
  USER --> DB
  GIG --> DB
  ORDER --> DB
  WALLET --> DB
  REVIEW --> DB
  GW -->|configured direct URL| AI[FastAPI AI service]
  GW -. route configured; service absent from compose .-> NOTIF[Notification service]
  LEGACY[Standalone Spring backend :8089] -. separate implementation .-> DB
```

The diagram summarizes configuration, not guaranteed live connectivity. `docker-compose.yml` defines MySQL, Eureka, Gateway and the six Java domain services (auth, user, gig, order, wallet, review). It does **not** define AI or notification containers. Gateway has an AI route to `${AI_SERVICE_URL}` defaulting to localhost port 8000, and a notification route to `lb://NOTIFICATION-SERVICE`; the latter has no Eureka-registered service in this compose file. The legacy backend is not included in this compose stack.

### 1.5 Request-response lifecycle

1. `frontend/src/services/apiClient.js` sends JSON to `VITE_API_BASE_URL` or `http://localhost:8080`; its request interceptor reads `jwt_token` from local storage and adds `Authorization: Bearer ...`.
2. `AuthContext.jsx` restores token/user, calls `/users/profile` and falls back to `/auth/me`; login/register persist the returned token and normalized user.
3. Gateway matches path predicates such as `/gigs/**`, then forwards to `lb://GIG-SERVICE` using Eureka resolution; the AI path is configured as a direct URI.
4. Gateway `JwtAuthenticationFilter` validates bearer tokens and can attach identity/role headers; exact downstream enforcement should be verified service by service. Gateway route CORS is configured globally.
5. A service controller binds request DTOs, the service layer applies domain operations, and Spring Data repositories persist entities in that service’s configured database.
6. Controllers return DTOs/response wrappers; exception advice maps recognized errors to HTTP responses; Axios either returns data or rejects. On HTTP 401 the response interceptor clears local session and redirects to `/login`.

### 1.6 Roles and workflows

**Client:** browses a gig, starts checkout/order, funds or uses wallet balance, tracks order and can review completed work. **Freelancer:** maintains profile/gigs, accepts and delivers work, receives wallet value, sees reviews. **Admin:** manages users, gigs, categories, orders, transactions, reviews and dashboard data in the legacy backend and frontend admin pages. These are product workflows; exact role restrictions differ across implementations.

Order placement in the microservice code goes through `OrderService` and `GigClient`/`WalletClient`; wallet has explicit escrow lock/release/refund DTOs and `EscrowService`. The order service makes synchronous HTTP calls. Do not claim atomicity across the order and wallet databases: a local `@Transactional` transaction cannot encompass remote service commits. Review service has an `OrderClient`, reflecting an order eligibility dependency. The legacy backend has a separate direct JPA order/wallet implementation.

### 1.7 Database and service boundaries

Compose provisions MySQL and each Java service points at a named logical schema (auth, user, gig, order, wallet, review). This is logical database separation on one MySQL container/server, not separate database infrastructure. `ddl-auto: update` is configured in service YAML; the repository does not show a migration tool as the authoritative schema lifecycle. Legacy backend instead uses `freelance_marketplace` and JPA entities including `User`, `Gigs`, `Order`, `Wallet`, `WalletTransaction`, `Transaction`, and review/category entities. Microservice schemas include service-local entities; wallet contains `Wallet`, `WalletTransaction`, `Escrow` and order contains its order entity. Cross-service identifiers are generally scalar IDs/DTOs rather than cross-database foreign keys.

### 1.8 Project-specific interview Q&A

**Q: What is the architecture?** **A:** The repo has a React client and two backend implementations. The service-oriented one uses Gateway + Eureka and six Spring domain services, with MySQL logical schemas. AI is separately implemented in FastAPI and notification components in .NET, but neither is included in the shown compose runtime. I would explain the deployed target only after confirming which backend is actually launched.

**Q: Why microservices?** **A:** Domain boundaries (identity, profiles, gigs, orders, wallet, reviews) can be developed and scaled independently, but that introduces network failure, duplicated operational configuration, eventual consistency, and data ownership problems. This code has bounded services but also synchronous dependencies and no complete async/event platform, so it is an evolving service architecture rather than evidence of full distributed resilience.

**Q: What are the largest architectural trade-offs?** **A:** The legacy monolith has simpler local transactions and fewer network hops. The services isolate ownership and deployment, but checkout spans order, gig, and wallet calls; the workflow needs idempotency, durable orchestration, reconciliation, timeouts, and observability to handle partial success safely.

**Q: Is payment integrated?** **A:** The repository implements internal wallet balance and escrow bookkeeping. I did not find evidence here of an external payment provider integration; do not call wallet top-up real payment settlement without evidence.

---

## 2. Core Java

### JVM, memory and types

**JVM/JRE/JDK.** JVM executes bytecode and manages runtime services; JRE conceptually packages the JVM and runtime libraries; JDK adds compiler and developer tools. Modern distributions may not ship a separate JRE product. Java source compiles to class files, which the class loader loads, verifier checks, and interpreter/JIT compiles to native code.

**Stack vs heap.** Each thread has its call stack: frames hold local primitives, references, return state. Objects and arrays generally live on the heap, shared by threads. A Java reference in a stack frame points to an object; it is not the object itself. Stack overflow commonly comes from unbounded recursion; heap exhaustion comes from retaining too many reachable objects or oversized allocations.

**Garbage collection.** GC reclaims unreachable heap objects. Generational collectors exploit the observation that most objects die young. Reachability begins at GC roots (thread stacks, static references, JNI handles); cycles are collectible when no path from roots remains. `System.gc()` is only a hint. Avoid relying on finalizers; use try-with-resources for files/sockets and explicit lifecycle management.

### Object-oriented Java

| Concept | Explanation and marketplace example |
|---|---|
| Encapsulation | Keep state private and expose invariant-preserving operations, e.g. a wallet method that rejects a negative debit. |
| Abstraction | Expose a contract such as `WalletService`; hide repository and provider details. |
| Inheritance | Reuse/extend a parent type where there is a true “is-a” relationship; composition is often safer. |
| Polymorphism | A variable typed to an interface can dispatch to different implementations, e.g. fake wallet service in a unit test. |

Overloading means same method name, different parameter list, resolved at compile time. Overriding provides a subtype implementation of an inherited instance method and dispatches at runtime. Constructors initialize objects, are not inherited, and can delegate with `this(...)` or call a parent constructor with `super(...)` first. Abstract classes can hold state and constructors; interfaces define contracts and may have default/static methods. Use interfaces for substitutable behavior and abstract classes for shared implementation/state.

`static` belongs to the class; `final` prevents reassignment/override/inheritance depending on context. A final reference cannot point elsewhere, but its referenced object may still mutate. Immutable `String` values are safe to share and can be pooled. Repeated concatenation in a loop can create many temporary strings; use `StringBuilder` for single-threaded accumulation, `StringBuffer` only when its synchronized methods solve a real shared-mutation need.

### Equality, exceptions and generics

`equals` defines logical equality; equal objects must have equal `hashCode`. Hash-based collections use hash to select a bucket, then equality to resolve collision. Mutable map keys are dangerous because changing fields used in hash/equality can make an entry unreachable.

Checked exceptions must be caught or declared; unchecked exceptions extend `RuntimeException` and often indicate invalid state/arguments or programming faults. Catch narrowly, preserve causes, and translate at an application boundary. Do not swallow exceptions or expose stack traces to clients.

Generics provide compile-time type safety and are implemented with type erasure in most JVM APIs. `List<? extends Number>` is a producer (read numbers); `List<? super Integer>` is a consumer (write integers): PECS. Wrapper types (`Integer`, `Long`, etc.) allow primitives in generic collections; unboxing a null wrapper throws `NullPointerException`.

### Java 8+ and collections

Lambdas provide concise implementations of functional interfaces (one abstract method), such as `Comparator<Gig>`. Streams model a pipeline: source → intermediate lazy operations → terminal operation. Streams are not storage and should not be reused after terminal consumption. `Optional<T>` represents possible absence in return values; avoid using it indiscriminately for fields/parameters. Records are concise data carriers with final components, generated accessors/equality, and shallow immutability.

| Collection | Typical use | Typical costs |
|---|---|---|
| `ArrayList` | Indexed access, append-heavy collections | get O(1); append amortized O(1); middle insert/remove O(n) |
| `LinkedList` | Deque operations, if node position is already known | endpoint add/remove O(1); indexed access O(n); high object overhead |
| `HashMap` | Key-value lookup | average get/put O(1), worst-case can degrade; resize is O(n) |
| `HashSet` | Uniqueness membership | average add/contains O(1), backed by hash table |
| `ConcurrentHashMap` | Concurrent keyed access | thread-safe operations without synchronizing the whole map; compound invariants still need atomic methods/coordination |

`HashMap` spreads key hash bits, indexes a bucket, and checks keys; collisions are stored in a bucket structure and sufficiently large bins may become trees under implementation thresholds. Iterators are generally fail-fast best-effort, not concurrency control. `Comparable` defines natural ordering; `Comparator` defines external/custom order. Comparator contracts (transitivity, consistency) matter for sorted collections.

### Concurrency

Each thread has its own stack; shared mutable heap state needs coordination. `synchronized` gives mutual exclusion and happens-before visibility when the same monitor is released/acquired. `volatile` provides visibility and ordering for a variable, not atomicity for `count++`. Atomic classes use CAS loops for single-variable operations. A deadlock requires circular wait; prevent it with consistent lock ordering, shorter lock scopes, or timed/nonblocking coordination.

Prefer `ExecutorService` over unmanaged thread creation: bound concurrency, queue work, and shut it down. `CompletableFuture` composes async tasks, but the default common pool may be unsuitable for blocking I/O; provide an executor and define timeout/error handling. Avoid blocking request threads on unbounded downstream work.

```java
ExecutorService pool = Executors.newFixedThreadPool(8);
try {
    CompletableFuture<Gig> gig = CompletableFuture.supplyAsync(
        () -> gigClient.findById(id), pool);
    CompletableFuture<Wallet> wallet = CompletableFuture.supplyAsync(
        () -> walletClient.getForUser(userId), pool);
    return gig.thenCombine(wallet, this::buildCheckoutView)
              .orTimeout(2, TimeUnit.SECONDS)
              .join();
} finally {
    pool.shutdown();
}
```

In a web service, manage the executor as a Spring bean rather than creating/shutting it down per request. Handle `CompletionException` and downstream failures.

### Common interview questions

**Q: Why does `HashMap` need both `equals` and `hashCode`?** Hash narrows candidates to a bucket; equality confirms the key. Violating the contract can cause logically equal keys to land in different buckets.

**Q: Is `volatile int counter` enough for increments?** No. Read-modify-write is multiple operations. Use `AtomicInteger.incrementAndGet()` or a lock.

**Q: When choose `StringBuilder`?** When repeated mutation/concatenation happens in a single thread. For a few compile-time concatenations, `+` is clearer and may be optimized.

**Follow-ups:** How does safe publication work? What makes a class immutable? Why can `parallelStream()` hurt an I/O-heavy endpoint? What is the difference between `thenApply` and `thenCompose`?

---

## 3. Data structures and algorithms

For every problem, first state input assumptions, then correctness invariant, complexity, and edge cases. Unless specified, Java snippets assume valid method signatures and imports from `java.util.*`.

| Topic | Core idea / common problem (LeetCode) | Brute force → optimized | Complexity / edge cases / mistakes |
|---|---|---|---|
| Arrays | Pair sum (1); max subarray (53) | Check all pairs O(n²) → store seen value/index O(n); max subarray enumerate ranges O(n²) → Kadane O(n) | Pair map O(n) space; Kadane O(1). Empty input, duplicates, overflow; do not sort if original indexes matter. |
| Strings | Anagram (242), longest unique substring (3) | Compare/count every substring → frequency map/sliding window | O(n) time; define case/Unicode rules. Java `char` is UTF-16 code unit, not always a full code point. |
| Linked list | Reverse list (206), cycle (141) | Cycle detection with set O(n) space → Floyd slow/fast O(1) | O(n); null and one-node lists. Save `next` before rewiring. |
| Stack | Valid parentheses (20), min stack (155) | Repeatedly scan/remove pairs → push opening token, match close | O(n) / O(n). Empty stack close and leftover opens. |
| Queue | BFS level traversal (102) | Repeatedly search frontier → `ArrayDeque` FIFO | O(V+E) graph traversal. Mark visited when enqueueing to prevent duplicates. |
| Hash map/set | First duplicate, two sum (1) | Nested scan O(n²) → expected O(n) membership | Hash operations average O(1), worst case depends on collisions; null policy and key mutability matter. |
| Trees/BST | Validate BST (98), depth (104) | For each node search descendants → recursive bounds / one traversal | O(n), recursion O(h); skew tree h=n and recursion can overflow. Duplicate policy must be explicit. |
| Graphs | Number of islands (200), course schedule (207) | Repeated component scans → BFS/DFS O(V+E) | O(V+E); disconnected components, cycles, directed vs undirected edges. |
| Recursion | Subsets (78), factorial | Enumerate without pruning → backtracking with state and undo | Output-size bound dominates; ensure progress and base case. |
| Sorting | Merge sort, quicksort | Quadratic elementary sorts → O(n log n) merge/average quick | Merge O(n) extra; quick worst O(n²). Stability and in-place constraints matter. |
| Searching | Binary search (704) | Linear O(n) → binary O(log n) on sorted data | O(1) iterative space. Inclusive/exclusive bounds are common bug source. |
| Two pointers | Container water (11), remove duplicates (26) | Enumerate pairs → move a pointer using a proved invariant | Often O(n), O(1). Pointer move must eliminate dominated candidates. |
| Sliding window | Longest substring (3), min window (76) | Recompute each substring → update counts incrementally | Usually O(n), O(k) state. Fixed and variable windows differ; shrink until valid. |
| Prefix sum | Subarray sum equals k (560) | Enumerate all ranges O(n²) → prefix-frequency map O(n) | O(n) expected time/space. Initialize prefix 0 count 1; works with negative values unlike simple sliding window. |
| Greedy | Jump Game (55), interval scheduling (56) | Enumerate choices → maintain best reachable boundary / sort intervals | Commonly O(n) or O(n log n). Prove local choice is safe. |
| Dynamic programming | Climbing stairs (70), house robber (198) | Enumerate all decisions exponential → memoize overlapping states or tabulate | Usually O(n) states; define state, recurrence, base cases. Avoid claiming DP without recurrence. |

### Java implementations of core patterns

```java
// Two Sum: return indices; assumes exactly one solution.
static int[] twoSum(int[] a, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < a.length; i++) {
        int need = target - a[i];
        if (seen.containsKey(need)) return new int[]{seen.get(need), i};
        seen.put(a[i], i);
    }
    return new int[0];
}

// Maximum subarray (Kadane); empty input returns 0 by this API's convention.
static int maxSubArray(int[] a) {
    if (a.length == 0) return 0;
    int best = a[0], current = a[0];
    for (int i = 1; i < a.length; i++) {
        current = Math.max(a[i], current + a[i]);
        best = Math.max(best, current);
    }
    return best;
}

// Binary search in ascending sorted input.
static int binarySearch(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1; else hi = mid - 1;
    }
    return -1;
}

// Longest substring with no repeated UTF-16 char.
static int longestUnique(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        left = Math.max(left, last.getOrDefault(c, -1) + 1);
        last.put(c, right);
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Brute force example:** Two Sum tests all `i < j`, returns a matching pair, O(n²) time and O(1) auxiliary space. The map solution is O(n) expected time/O(n) space. It handles duplicate values because lookup occurs before insertion. A frequent mistake is returning values when the contract requests indices.

**Interview follow-ups:** Why does prefix sum handle negative values where sliding window fails? When is merge sort preferable to quicksort? How do you avoid recursion depth limits on a skewed tree? What makes a greedy algorithm correct?

---

## 4. Spring Framework and Spring Boot

Spring’s core container creates and wires objects (beans). `ApplicationContext` extends basic bean-factory capabilities with events, resources, environment, and integration support. Component scanning finds stereotypes; `@Configuration` plus `@Bean` supplies explicit definitions. Dependency injection inverts object construction control to the container.

Spring Boot builds on Spring with opinionated dependency starters, embedded server support, externalized configuration, and conditional auto-configuration. Auto-configuration is activated from classpath and properties, then backs off when the application supplies a bean. Starters are dependency bundles, not magic runtime services.

| Annotation / concept | Typical responsibility |
|---|---|
| `@RestController` | Web controller with response-body serialization by default. |
| `@Controller` | MVC controller, often returning view names unless annotated for body output. |
| `@Service` | Domain/application service stereotype. |
| `@Repository` | Persistence stereotype; enables persistence exception translation. |
| `@Component` | Generic scanned component. |
| `@Configuration`, `@Bean` | Explicit bean definitions. |
| `@Transactional` | Transaction boundary via proxy/interceptor in common use. |
| `@Validated`, `@Valid` | Trigger constraint validation at supported boundaries. |

Constructor injection makes required dependencies explicit, supports immutability, and simplifies unit tests. Field injection hides dependencies and complicates direct construction. Singleton is the default bean scope; prototype creates a new instance when requested; web scopes are tied to request/session contexts. `@Profile` selects beans/config by environment. Actuator exposes operational endpoints; expose only needed endpoints and protect sensitive metrics/config.

Bean lifecycle broadly: instantiate → populate dependencies → aware callbacks → bean post-processors → initialization callbacks (`@PostConstruct`, `InitializingBean`, configured init) → usable → destruction callbacks on context shutdown. A singleton bean must not store per-request mutable state.

Configuration should come from environment/properties, never hard-coded secrets. Profile files and relaxed binding provide environment-specific settings. Logging should include correlation identifiers and useful context, while excluding tokens/passwords. Use a centralized `@RestControllerAdvice` to map domain/validation exceptions into stable error bodies.

```java
@Service
public class GigApplicationService {
    private final GigRepository repository;
    public GigApplicationService(GigRepository repository) {
        this.repository = repository;
    }
    @Transactional
    public GigResponse create(CreateGigRequest request, long ownerId) {
        // validate domain invariants, map DTO to entity, persist, map result
        Gig gig = Gig.create(ownerId, request.title(), request.price());
        return GigResponse.from(repository.save(gig));
    }
}

@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<Map<String, Object>> invalid(MethodArgumentNotValidException ex) {
        return ResponseEntity.badRequest().body(Map.of(
            "error", "validation_failed", "message", "Check request fields"));
    }
}
```

Transactions are normally proxy-based: self-invocation may bypass proxy interception; default rollback is for unchecked exceptions and `Error`, not every checked exception. Keep transactions short and local to one database. Tests: unit tests for domain behavior, `@WebMvcTest` for HTTP binding/security, `@DataJpaTest` for repositories, integration tests for service wiring; mock only at meaningful boundaries.

**Project.** The standalone backend uses `application.properties`, including JPA `ddl-auto=update` and SQL logging. Microservices have per-service YAML, profiles and Actuator exposure of health/info/metrics. Java services use controller/service/repository/DTO or record layers. Validation usage is not uniform; do not imply every input is constrained. `GlobalExceptionHandler` exists in several modules, but error contracts vary.

**Q: Why constructor injection?** It makes dependencies required and visible, prevents a half-initialized service, and enables direct tests. For optional/lazy cycles, redesign boundaries first; setter injection should be intentional.

**Follow-ups:** What does `@Transactional(readOnly=true)` actually optimize? When does proxy-based AOP fail? How do profiles differ from feature flags? How would you test a secured controller?

---

## 5. REST API and HTTP

REST is an architectural style: client/server separation, stateless requests, cache constraints, uniform interface, layered system, and optionally code-on-demand. A JSON endpoint alone does not prove full REST maturity. Stateless means server does not rely on per-client session state between requests; each request carries necessary identity/context.

| Method | Intended semantics | Idempotent? |
|---|---|---|
| GET | Read representation | Yes; safe |
| POST | Create/action | Usually no |
| PUT | Replace resource representation | Yes by contract |
| PATCH | Partial update | Depends on patch operation |
| DELETE | Remove resource | Intended idempotent |

Common statuses: 200 success, 201 created (often `Location`), 202 accepted asynchronously, 204 no body, 400 malformed/invalid request, 401 missing/invalid authentication, 403 authenticated but forbidden, 404 absent resource, 409 conflict, 422 semantically invalid (if adopted), 429 rate limit, 500 unexpected server error, 502/503/504 upstream failures. Never use 200 for every outcome.

Use path variables for resource identity (`/gigs/{id}`), query params for filtering/pagination (`?page=0&size=20&sort=price,asc`), and bodies for structured create/update payloads. DTOs decouple public contracts from persistence entities and prevent accidental exposure/mass assignment. `ResponseEntity<T>` controls status, headers, and body. Version APIs when incompatible contract changes are needed (e.g. `/api/v1`); additive compatible fields generally do not need a new major version.

Pagination needs deterministic ordering, bounded page size, and stable semantics. Offset pagination is simple but can become costly and shift under concurrent writes; cursor/keyset pagination is better for large feeds. Filtering should be allow-listed and parameterized. Validate input server-side; client validation is only usability. CORS governs browser cross-origin access, not authentication. Rate limiting should key by identity/IP and return 429 with retry guidance. OpenAPI documents contracts; it is not a substitute for authorization.

```java
@RestController
@RequestMapping("/gigs")
class GigController {
    @GetMapping
    Page<GigResponse> search(@RequestParam(required=false) String category,
                             Pageable pageable) { ... }

    @PostMapping
    ResponseEntity<GigResponse> create(@Valid @RequestBody CreateGigRequest body) {
        GigResponse created = service.create(body);
        return ResponseEntity.created(URI.create("/gigs/" + created.id())).body(created);
    }
}
```

**Project.** Gateway predicates route `/auth/**`, `/users/**`, `/gigs/**`, `/categories/**`, `/orders/**`, `/wallet/**`, `/reviews/**`, `/notifications/**`, and `/api/v1/ai/**`. Frontend API service modules wrap Axios calls. Exact downstream endpoint inventory is defined by controller annotations; route existence at the Gateway does not prove a matching target is running.

**Follow-ups:** When is POST idempotent in practice? How do you design error codes for clients? How would you prevent unbounded page sizes? What does CORS preflight do?

---

## 6. Spring Security and JWT

Authentication establishes identity; authorization decides what that identity may do. Spring Security commonly applies a chain of servlet filters before controller invocation. `SecurityFilterChain` defines matcher rules and authentication mechanisms. A custom `OncePerRequestFilter` can parse a bearer token, validate signature/expiry, load or construct principal/authorities, and set `SecurityContext`; it should avoid trusting client-supplied role headers.

`UserDetails` adapts a user to Spring Security; `UserDetailsService` loads it by username. Store passwords using adaptive salted hashing such as BCrypt/Argon2, never reversible encryption or plaintext. BCrypt strength should be calibrated for deployment latency. JWT has header, payload, signature. It is signed, not encrypted: claims are readable. Validate signature, allowed algorithm, issuer/audience where used, and expiry; reject malformed tokens. Keep signing keys secret and rotate them deliberately.

Access tokens should be short-lived. Refresh-token design needs revocation/rotation, replay detection, secure storage, and logout semantics. Role checks can be URL-based and method-level (`@PreAuthorize`); enforce ownership in service logic too. A role-level check does not guarantee user A owns resource B.

CSRF exploits ambient browser credentials (commonly cookies); bearer tokens manually attached in Authorization headers reduce classic CSRF exposure, while XSS can still steal localStorage tokens. Prefer HttpOnly, Secure, SameSite cookies when the architecture supports them and pair cookie auth with CSRF defenses. CORS is a browser policy and does not replace CSRF/auth controls. Session auth stores server-side session state; JWT can be verified statelessly but revocation and claim freshness are harder.

```mermaid
sequenceDiagram
  participant UI as React
  participant GW as Gateway JWT filter
  participant AS as Auth service
  participant S as Domain service
  UI->>AS: POST /auth/login (credentials)
  AS-->>UI: signed access token + user summary
  UI->>GW: GET /gigs (Authorization: Bearer token)
  GW->>GW: verify signature and expiry; establish trusted identity context
  GW->>S: forward request and trusted identity context
  S->>S: authorize role and resource ownership
  S-->>UI: response through Gateway
```

**Project.** The separate microservice Gateway has `JwtAuthenticationFilter` and `JwtService`; Auth service has its own auth/security classes and token-validation DTOs. The shared secret is environment-configurable. The React client stores the token in `localStorage`; Axios adds it to requests and clears it on 401. No refresh-token workflow was verified. `ProtectedRoute` does client-side role routing, which is UX only. Review service and some service-level security behavior need per-controller verification; do not assume Gateway-only security prevents direct internal access.

**Common vulnerabilities:** weak/default key, algorithm confusion, accepting expired tokens, logging bearer tokens, IDOR, missing authorization on internal endpoints, mass assignment, XSS, permissive credentialed CORS, brute-force login, SQL injection (avoid with parameterized JPA/SQL), secret leakage.

**Q: How do you stop a client from changing `role=ADMIN` in a JWT?** A valid signature prevents tampering unless signing key is compromised. The service must validate the signature and derive authority from trusted claims/user state, never accept unsigned client role data.

**Follow-ups:** How revoke a stateless token? What if signing keys rotate? Is localStorage safe? How do you secure service-to-service calls?

---

## 7. Hibernate and Spring Data JPA

ORM maps object state to relational rows. JPA is a specification; Hibernate is a common implementation. `EntityManager` manages persistence context (identity map + unit of work). Entity states are transient, managed, detached, removed. A first-level cache is the persistence context and is always scoped to it; Hibernate second-level cache is optional and provider/configuration dependent.

Dirty checking detects changes to managed entities at flush/commit; explicit `save` is not always required for an already-managed entity. Entity relations map foreign keys/join tables. `ManyToOne` is often the owning side and defaults eager in JPA; `OneToMany` defaults lazy. Prefer explicit fetch plans and DTO projections. Lazy access after persistence context closes can throw `LazyInitializationException`; do not solve it by making everything eager.

Cascade propagates selected entity operations; `orphanRemoval=true` deletes a child removed from a parent collection. Use only when lifecycle ownership is real. JPQL queries entity names/fields; native SQL targets database syntax. Fetch joins and entity graphs can avoid N+1 queries, but collection fetch joins complicate pagination and may duplicate root rows. Batch fetching/projections are alternatives.

Optimistic locking uses `@Version`, detects conflicting writes at commit, and suits low contention. Pessimistic locks coordinate through database locks and can block/deadlock; use short transactions and consistent order. Pagination through `Pageable` returns count + slice semantics; `Slice` avoids total count when not needed.

```java
@Entity
class PurchaseOrder {
    @Id @GeneratedValue private Long id;
    @Version private long version;
    private Long clientId;
    private Long gigId;
}

interface OrderRepository extends JpaRepository<PurchaseOrder, Long> {
    @Query("select o from PurchaseOrder o where o.clientId = :clientId")
    Page<PurchaseOrder> findForClient(@Param("clientId") Long clientId, Pageable page);
}
```

**Project.** Legacy entities show direct relational mappings within the single backend. Microservice services own local entities; cross-service associations are represented by IDs and client DTOs instead of JPA relationships across databases. The wallet service has wallet, transaction and escrow entities. Service YAML sets `ddl-auto: update`, which is convenient during development but is not a reviewed migration strategy.

**Q: What is N+1?** Loading N parent rows and issuing another query per parent for a lazy relation. Inspect SQL/metrics, then fetch exactly what the use case needs with a join, entity graph, batch, or projection. Avoid globally eager relations.

**Follow-ups:** Why can two transactions both pass a balance check? Where should a `@Version` field go? Why are bidirectional relations easy to serialize recursively? What is flush vs commit?

---

## 8. Microservices and distributed systems

### Concepts and trade-offs

A monolith deploys one cohesive application; microservices split independently deployable processes around business capabilities. Service boundaries should follow ownership and change patterns, not merely database tables. Each service should own its data and contract. Distributed calls add latency, partial failure, versioning, security, monitoring and operational overhead. A modular monolith can be the better choice at small scale.

An API Gateway centralizes external routing and cross-cutting policies such as authentication, CORS, throttling and request IDs. It should not become a domain-logic monolith. Eureka is a service registry: instances register heartbeats and clients resolve a service ID to an instance. In client-side discovery, the caller chooses an instance (often with a load balancer); server-side discovery routes through an intermediary. Spring `lb://SERVICE-ID` uses discovery-backed client-side load balancing in Gateway.

Synchronous REST is easy to reason about but couples availability and latency. Async messaging decouples producers/consumers and supports buffering/replay, but requires schema evolution, delivery semantics, ordering and idempotent consumers. This project’s visible cross-service clients (`GigClient`, `WalletClient`, `OrderClient`, `UserClient`) use synchronous request/response patterns. No message broker/event bus was verified.

### Patterns

| Pattern | Purpose / caution |
|---|---|
| Timeout | Bound waiting; every network call needs a deadline. |
| Retry | Recover transient failure; exponential backoff + jitter, retry only safe/idempotent operations, cap attempts. |
| Circuit breaker | Stop hammering a failing dependency; half-open probes recovery. Not a substitute for timeout. |
| Bulkhead | Limit one dependency’s resource consumption so it cannot exhaust all threads/connections. |
| Load balancing | Spread requests across healthy instances; do not confuse registration with health-aware routing. |
| Distributed tracing | Propagate trace/span IDs across HTTP calls; combine with structured centralized logs and metrics. |
| Saga | Coordinate multi-service business transaction with forward actions and compensations; compensation is not a database rollback. |
| Idempotency key | Deduplicate retried commands using durable key + stored outcome. |
| Outbox | Atomically persist state change and event record locally, then publish reliably. |

Database-per-service means each service owns its data; compose uses separate schema names on a shared MySQL server. Eventual consistency accepts temporary divergence and needs reconciliation and user-visible state. Two-phase commit is generally avoided across independently owned services. Saga, outbox, idempotency and compensations are common alternatives.

### Project diagrams and flows

```mermaid
flowchart LR
  C[Client] --> G[Gateway]
  G -->|Eureka resolves lb://GIG-SERVICE| GS[Gig instances]
  G -->|Eureka resolves lb://ORDER-SERVICE| OS[Order instances]
  OS -->|HTTP client| GS
  OS -->|HTTP client| WS[Wallet service]
  RS[Review service] -->|OrderClient HTTP| OS
  G -. registration and lookup .-> E[Eureka]
  OS -. registration .-> E
  GS -. registration .-> E
```

Gateway request path: match path → select URI route → resolve `lb://` service through registry/load balancer (AI route uses configured direct URL) → forward headers/body → return upstream response. If registry cannot provide an instance, a `lb://` route fails; resilience depends on timeout/fallback configuration. Gateway itself is a single public entry point in compose and therefore a deployment bottleneck unless replicated behind infrastructure load balancing.

Discovery flow: service starts with configured Eureka URL and service name → registers hostname/IP and port → sends renewal → Gateway’s discovery client fetches registry → `lb://ORDER-SERVICE` picks a registered instance. Eureka enables discovery, not automatic proof an instance is functionally healthy.

Order/wallet flow: client sends create order → order service obtains gig details through `GigClient` and invokes wallet escrow lock through `WalletClient` → order persists/returns result. Because calls are synchronous and databases separate, wallet success followed by order failure can leave escrow locked. A durable saga state machine and idempotent compensation/refund are needed for robust recovery.

Authentication flow: auth service issues JWT; browser sends bearer token to gateway; Gateway `JwtAuthenticationFilter` validates it; downstream identity/authorization must still be safely enforced. Internal network location is not a security boundary. Use service identity/mTLS or signed internal credentials and least-privilege network policy for production.

### Project-specific maturity assessment

Verified: Gateway route definitions and global CORS; Eureka server and client configs; distinct schemas in Compose; synchronous typed HTTP clients in order/review/auth areas; escrow service and operation DTOs; actuator endpoint exposure in YAML. Not verified/configured end-to-end: circuit breaker/retry/bulkhead policies, distributed tracing, centralized logging, broker/events, explicit Saga/outbox, automated schema migrations, container health checks for application services, and AI/notification services in the Compose file. These are improvement opportunities, not implemented features.

**Failure scenarios:** Eureka outage may leave cached registry entries temporarily useful, but new registration/refresh and fresh discovery can fail. Gateway outage blocks public calls. One order dependency outage delays/fails checkout unless bounded with timeout/circuit-breaker behavior. DB outage causes service persistence failures; retrying non-idempotent operations can duplicate work. Partial wallet/order success requires reconciliation.

**Follow-ups:** What if the registry is down but cache is warm? How does a Saga compensate? Why is “exactly once” usually implemented as at-least-once plus idempotency? How do you prevent cascading failures?

---

## 9. Database, SQL and DBMS

Relational databases represent structured data in tables with constraints and joins. NoSQL includes document, key-value, wide-column and graph models; choose based on access patterns, consistency needs, query shape and operations. A primary key uniquely identifies a row; candidate keys are minimal unique identifiers; composite keys use multiple columns. Foreign keys enforce referential integrity within a database.

Normalization reduces update anomalies: 1NF atomic values/no repeating groups; 2NF no partial dependency on part of a composite key; 3NF no transitive non-key dependency. Denormalization duplicates data for read performance at the cost of write complexity/consistency. An index accelerates lookup/order at storage and write-maintenance cost. Composite index order matters; a B-tree index can commonly support its leftmost prefix. “Clustered” describes row organization by an index in engines that support it; exact behavior is vendor-specific.

Transactions provide ACID: atomicity, consistency, isolation, durability. Isolation levels trade concurrency against anomalies. Dirty read sees uncommitted data; non-repeatable read observes a changed row within a transaction; phantom read sees new matching rows. Deadlocks arise from conflicting lock cycles; DB usually aborts one victim. Keep transactions short and access rows consistently.

### SQL practice

Assume logical tables `users(id, role)`, `gigs(id, owner_id, category_id, price)`, `orders(id, client_id, freelancer_id, gig_id, status, created_at)`, `wallet_transactions(id, user_id, amount, type, created_at)`, `reviews(id, order_id, reviewer_id, rating)`. This is an interview schema aligned to domain concepts, **not** a claim that each service has these exact physical tables/columns.

```sql
-- Count completed orders per freelancer, including only non-empty groups.
SELECT freelancer_id, COUNT(*) AS completed_count
FROM orders
WHERE status = 'COMPLETED'
GROUP BY freelancer_id
HAVING COUNT(*) >= 5;

-- Gigs with owner display data (inner join excludes missing owner).
SELECT g.id, g.price, u.id AS owner_id
FROM gigs g JOIN users u ON u.id = g.owner_id
WHERE g.price BETWEEN 1000 AND 10000
ORDER BY g.price ASC;

-- Latest order per client with window function.
SELECT * FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY client_id ORDER BY created_at DESC) rn
  FROM orders o
) ranked WHERE rn = 1;

-- Find users with no orders (anti-join).
SELECT u.id FROM users u
LEFT JOIN orders o ON o.client_id = u.id
WHERE o.id IS NULL;

-- Transactional balance aggregation, if ledger types encode signed amounts.
SELECT user_id, SUM(amount) AS balance
FROM wallet_transactions GROUP BY user_id;
```

`WHERE` filters rows before grouping; `HAVING` filters groups. Inner join returns matches; left join retains all left rows. A correlated subquery can be expressive but may be expensive; inspect the execution plan. Query optimization: select only needed columns, parameterize, index selective predicates/join keys, avoid functions on indexed columns where possible, examine `EXPLAIN`, measure with realistic cardinality, and watch N+1 patterns. Connection pools cap concurrent DB sessions; pool exhaustion often comes from long transactions, leaked connections, slow queries, or excessive request concurrency.

**Project.** Compose initializes MySQL 8 and mounts `microservices/docker/mysql/init.sql`; each service config chooses a separate schema. Hibernate `ddl-auto=update` appears across service configs. Do not claim Flyway/Liquibase migrations or a single cross-service relational schema without finding evidence. The legacy application uses a separate schema/configuration.

**Follow-ups:** Why can an index make writes slower? What index fits `(user_id, created_at)` query? How do you diagnose lock waits? Which anomalies does repeatable read prevent in MySQL?

---

## 10. JavaScript

`var` is function-scoped and can be redeclared; `let`/`const` are block-scoped with a temporal dead zone. `const` prevents reassignment, not mutation. Hoisting means declarations are processed before execution; `var` initializes to `undefined`, while lexical declarations are inaccessible before initialization. Closures retain lexical bindings after an outer function returns; useful for callbacks/private state, but can retain large objects.

`this` is determined by call form for regular functions; arrow functions capture lexical `this`. Destructuring extracts values; spread copies/combines (shallow for objects); rest gathers remaining arguments/properties. `map` transforms, `filter` selects, `reduce` accumulates; avoid mutating shared state in unexpected ways.

Promises represent eventual completion; `async` functions always return promises. `await` pauses that async function, not the JS event loop. The event loop runs synchronous call stack first; queued microtasks (promise reactions) are generally drained before the next macrotask (timer/event task). Event bubbling travels from target toward ancestors; delegation attaches one parent handler and inspects `event.target`/`closest`.

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
// Output: A, D, C, B
```

Use `fetch`/Axios with explicit status/error handling; Fetch resolves for HTTP 404, so check `response.ok`. Debounce runs after a quiet interval (search input); throttle caps frequency (scroll). DOM APIs manipulate browser document; in React prefer state-driven rendering. Modern JS also includes modules, optional chaining, nullish coalescing, template strings, classes, iterators and async iteration.

```js
const wait = (ms) => new Promise(resolve => setTimeout(resolve, ms));
async function loadGigs() {
  try {
    const response = await fetch("/gigs");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    // preserve or translate error; do not silently return misleading success
    throw error;
  }
}
```

**Output check:** `const a = []; const b = a; b.push(1); console.log(a.length)` prints `1` because both bindings reference the same array. `const` is not deep immutability.

**Project.** The frontend uses modern module syntax, React hooks, Axios services and localStorage. `apiClient.js` centralizes bearer token injection and 401 cleanup.

**Follow-ups:** Why does `setTimeout(..., 0)` not run immediately? How can a closure cause stale state in React? Why does shallow spread fail to copy nested objects?

---

## 11. React.js

React renders component descriptions from props/state. The Virtual DOM is a useful model of in-memory element descriptions; reconciliation compares successive trees and commits needed DOM changes. Keys help React match list children across updates; use stable IDs, not array indexes when order can change.

Props are parent-supplied inputs; state belongs to a component and updates schedule render. Functional components use Hooks. Hooks must be called in consistent order at component top level. `useState` stores state; updates may be batched and should use functional updates when depending on previous value. `useEffect` synchronizes with external systems; dependencies describe reactive inputs, and cleanup unsubscribes/timers. Avoid effects for values derivable during render.

`useMemo` caches a computation and `useCallback` a function identity when measurement/child memoization warrants it; they are not correctness tools. `useRef` stores a mutable value or DOM reference without causing a render. Custom hooks package reusable stateful logic. Context distributes values such as auth but can cause broad rerenders; split contexts or use a dedicated state solution if scale requires it.

React Router maps URLs to layouts/pages; a protected route can improve UX, but backend must authorize. Forms can be controlled (`value` + `onChange`) or use refs/form libraries. Axios integration can centralize base URL, auth, and error policy; interceptors must avoid redirect loops. Conditional rendering and list rendering should handle loading, empty, error and success states.

Performance: measure first; reduce unnecessary state, split components, virtualize huge lists, lazy-load routes, memoize only proven bottlenecks, code-split by route. A memory leak often means an effect leaves a subscription/timer alive. StrictMode in development may intentionally re-run effects to reveal unsafe side effects.

```jsx
function useDebouncedValue(value, delayMs) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(timer);
  }, [value, delayMs]);
  return debounced;
}
```

**Project.** `frontend/src/main.jsx` mounts `<StrictMode>` inside `BrowserRouter`. `app/App.jsx` organizes routes; `AuthContext.jsx` normalizes user/session and revalidates profile; `ProtectedRoute.jsx` applies role-aware redirects. Features are organized by domain (`gigs`, `orders`, `wallet`, `reviews`, etc.); `services/` modules call the Axios client. Hooks include `useWallet`, `useOrder`, and review hooks. `apiClient` stores tokens in localStorage and handles 401 globally. One security limitation: browser route protection is bypassable by direct API calls, so backend checks remain essential.

**Q: Why is my component rendering forever?** An effect may update state while depending on a newly created object/function, or update a dependency on every run. Inspect dependency array and state derivation; memoize only stable dependencies or restructure effect.

**Follow-ups:** Why is an effect not a lifecycle callback? When would Context become a bottleneck? Why does an unstable key remount a form? How do you avoid stale async results after navigation?

---

## 12. Docker and deployment

Docker packages processes in containers using host-kernel isolation; VMs run a guest OS and hypervisor boundary. Images are immutable layered templates; containers are running instances. A Dockerfile declares build steps; Compose declares multi-container services, networks, volumes, and configuration. Volumes persist data beyond a container; bridge networks give containers DNS by service name. Container-to-container traffic uses service port, not host-published port.

Use multi-stage builds to keep compilers out of runtime images; pin base image versions, minimize layers, use non-root users, scan dependencies/images, and avoid baking secrets into build args/layers. Environment variables configure runtime, but secret management should use an orchestrator/secret store. Health checks should distinguish process-up from dependency-ready. `depends_on` startup order alone is not readiness unless conditions/health checks are specified.

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -q -DskipTests package
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /src/target/app.jar app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Useful commands: `docker compose up --build`, `docker compose ps`, `docker compose logs -f order-service`, `docker exec -it <container> sh`, `docker inspect <container>`, `docker network inspect <network>`. CI/CD typically builds, tests, scans, tags immutable image, publishes, deploys, runs health checks, and supports rollback. EC2 fundamentals: virtual machine instance, security groups as stateful network rules, IAM roles for AWS permissions, EBS storage, subnets/routing, load balancers, and least privilege. Do not put credentials in user data or images.

**Project.** `microservices/docker-compose.yml` creates a bridge network, persistent MySQL volume, health-checks MySQL and waits for it for domain services. Java Dockerfiles exist. Compose sets low JVM heap flags for a constrained deployment. Gateway and discovery have host ports; service ports are internal. AI and .NET notification projects are not services in that compose file, so local deployment requires separate run/deployment steps or additional wiring. The compose file has defaults for credentials/secrets; real deployments must override them securely. Health checks for application containers were not present in the inspected compose definition.

**Troubleshooting scenario:** If a service cannot connect to MySQL, verify service DNS `mysql`, internal port 3306, schema/user grants, env-variable expansion, container health, and logs. `localhost` inside the service container means that service container itself, not the MySQL container.

---

## 13. AI integration and GenAI

**Project flow.** Frontend `generateGigWithAI(prompt)` posts to `/api/v1/ai/generate` through Axios. Gateway has a direct URI route controlled by `AI_SERVICE_URL` (default local port 8000). FastAPI `ai_controller.generate_text` calls `GeminiService.generate_content`. `Settings.default_model` is `gemini-2.0-flash`; API key comes from settings/environment. `GeminiService` requests JSON output with a Pydantic `GigResponse` schema, temperature and max output tokens. It strips optional Markdown fences, validates JSON with `model_validate_json`, sanitizes title, and returns structured data. If key/client is missing or generation/parsing fails, `_generate_fallback_gig` generates deterministic topic-based listings and reports model `fallback-generator`. Controller returns the result; frontend accepts either wrapped or direct data.

The FastAPI AI app attempts Eureka registration in lifespan, but Compose does not start that app. Gateway’s AI route is a direct URL, so Eureka registration is not needed for that route. FastAPI enables wildcard CORS with credentials; review this for production and restrict origins. AI endpoint exceptions return HTTP 500 with details; avoid exposing provider internals. No explicit provider timeout/retry/rate limiter was verified in `GeminiService`. The fallback provides availability but can produce generic or invented price/category suggestions; treat it as a draft requiring user review.

Prompt engineering: separate system instructions from untrusted user content; state schema, allowed values and constraints; keep output small; validate server-side; never treat model output as executable or trusted policy. JSON schema enforcement reduces malformed output but does not establish factual correctness. Protect API key via secret injection, restrict logs, and never send unnecessary personal data. Manage rate limits with bounded concurrency, request quotas, backoff, timeout, caching where appropriate, and cost telemetry. Token budget and model quotas are external controls; set output limits and monitor provider responses.

**Q: What if Gemini is unavailable?** Current `generate_content` catches a broad exception and returns fallback success. That preserves a response, but hides whether fallback was used unless caller inspects `model`. Improve with explicit timeout, structured error categories, metrics, fallback provenance, input bounds, and a clear UI notice. Distinguish provider errors from invalid generated output and avoid endless retries.

**Follow-ups:** How do you prevent prompt injection from changing the output contract? How would you evaluate output quality? What should be cached? How do you safely handle price recommendations?

---

## 14. Project-specific interview questions

Answers are framed as candidate-ready responses. Confirm the branch/runtime used by the interviewer; the repository intentionally contains overlapping backend generations.

1. **Explain the architecture.** React/Vite browser → Spring Cloud Gateway → Eureka-discovered Java domain services → service-owned MySQL schemas. A standalone Spring monolith is also present. AI is FastAPI and notifications are .NET, but are not fully wired into the provided Compose runtime.
2. **Why microservices?** To isolate identity, users, gigs, orders, wallet and reviews. The trade-off is more network and operational failure modes; a modular monolith would be simpler early on.
3. **Why Spring Boot?** Convention-based configuration, embedded servers, starters, Spring Data and security ecosystem accelerate Java service delivery. Boot does not automatically make a service resilient or secure.
4. **Why React?** Component and feature organization supports interactive role-based marketplace views. It also requires careful state, loading/error handling and authorization at the server.
5. **How many microservices exist?** Compose defines six Java business services plus Gateway and Eureka (eight Java processes). AI and two .NET notification projects also exist in the repository but are absent from that Compose service list.
6. **What does each Java service own?** Auth handles credentials/tokens; user owns profile; gig owns listings/categories; order owns order lifecycle; wallet owns balances/transactions/escrow; review owns feedback. Verify exact endpoints from each controller.
7. **How does Gateway work?** Spring Cloud route predicates map public path prefixes to `lb://SERVICE-ID`; AI maps to a configurable direct URI. Discovery locator is enabled and lowercases service IDs.
8. **How does Eureka work?** Instances register under application IDs and renew leases; clients fetch registry and resolve logical service names. It is a registry, not a health guarantee.
9. **How does authentication work?** Auth service issues JWT; Axios attaches bearer token; Gateway filter validates JWT. LocalStorage and no verified refresh flow are current limitations; backend authorization must enforce role and ownership.
10. **How are roles handled?** `CLIENT`, `FREELANCER`, and `ADMIN` are normalized in frontend context and used by route guards. Server-side security is authoritative; route UI is not sufficient.
11. **How is order placement performed?** Order service obtains gig data and invokes wallet escrow through typed clients, then persists order. Calls are synchronous; cross-service atomicity is not guaranteed.
12. **How does wallet work?** Wallet service has `Wallet`, transaction and escrow models plus deposit/lock/release/refund operations. This is internal ledger logic, not evidence of an external payment gateway.
13. **How are transactions recorded?** Wallet transaction entity/repository store operations; legacy code also has transaction and wallet transaction modules. Explain status/type and atomic balance update from the specific implementation being discussed.
14. **How are reviews tied to orders?** Review service includes `OrderClient`, so it can validate order context via HTTP. Independent DB ownership means no direct foreign key to order DB.
15. **How prevent unauthorized access?** Gateway JWT authentication, service-level role checks and owner checks. Audit every controller; gateway authentication cannot stop direct internal calls by itself.
16. **How are DB relationships handled?** Within one service use JPA entities/foreign keys; across services use scalar IDs and DTO lookups. This avoids distributed ORM associations.
17. **How handle exceptions?** Module-specific `GlobalExceptionHandler`/controller advice map domain errors. Stable error schema and consistent status mapping should be verified across all services.
18. **How validate input?** Request DTOs are separate from entities; add Bean Validation annotations and `@Valid` at controller boundaries. Validation coverage is not uniform, so do not overstate it.
19. **How handle concurrent requests?** DB transactions and constraints provide local consistency. Wallet balance updates need locking or optimistic version checks; inspect implementation and add idempotency for retried commands.
20. **How does AI gig creation work?** React calls Gateway path; FastAPI asks Gemini 2.0 Flash for schema-constrained JSON; Pydantic validates; title is sanitized; deterministic fallback is used when unavailable/invalid.
21. **What if Gemini is down?** Fallback generator returns a structured draft. The current broad catch hides failure class; expose fallback state and add timeout/rate limiting/metrics.
22. **How services communicate?** Java clients use synchronous HTTP DTOs (`GigClient`, `WalletClient`, `OrderClient`, `UserClient`). No message broker was verified.
23. **How debug a failing service?** Check container health/logs, env/profile, Eureka registration, Gateway route, downstream URL, DB readiness, then correlate request ID. Current distributed tracing/log aggregation was not verified.
24. **How scale?** Replicate stateless gateway/services, external load balance, pool/connection tuning, cache read-heavy data, partition high-volume tables, and isolate hot dependencies. Wallet/order correctness and DB capacity must be addressed first.
25. **What improve first?** Replace unsafe config defaults, add migration tooling, enforce ownership/security consistently, add timeouts/resilience/idempotency and Saga recovery around checkout, integrate AI/notifications in deployment, add observability and application health checks.
26. **What is the difference between `backend/` and `microservices/`?** `backend/` is a single Spring application on port 8089 with modules and shared schema. `microservices/` is a separate Maven multi-module service stack with Gateway/Eureka and individual schema configs.
27. **Does the UI call services directly?** API modules use common Axios client and base URL, normally the Gateway address. AI calls its Gateway route.
28. **How is session restored?** Auth context reads token/user from localStorage, then fetches `/users/profile`; on failure it tries `/auth/me`.
29. **What does 401 handling do?** Axios removes stored token/user and redirects to login except when already on login/register.
30. **Why DTOs?** Keep API contract separate from entity state, limit exposed fields, and support service boundaries/version changes.
31. **How would you avoid duplicated orders from retries?** Require idempotency key, persist unique command key and outcome, and make wallet lock operation idempotent by order/escrow reference.
32. **What if wallet locks funds but order save fails?** Current synchronous flow can partially complete. Persist workflow state and compensate/reconcile; ideally orchestrate a Saga with durable steps.
33. **Why separate wallet service?** It owns monetary invariants and ledger state, allowing focused access control and scaling. It raises consistency requirements for every caller.
34. **What protects wallet balance?** Explain DB transaction and locking strategy from code. If it is a read-modify-write without lock/version, simultaneous updates can lose money; add optimistic/pessimistic locking and immutable ledger entries.
35. **Does Eureka balance load?** Gateway’s `lb://` integration uses client-side service resolution/load balancing. Validate health filtering and balancing behavior in deployed Spring Cloud version.
36. **What is the AI output contract?** `GigResponse` schema exposes title, description, category, price and delivery days; Pydantic validates shape and types, not business quality.
37. **Where is Gemini configured?** Python settings read `.env`/environment; default model is `gemini-2.0-flash`; key is expected from `GEMINI_API_KEY` (do not print it).
38. **How is fallback selected?** Missing client/key immediately invokes topic-rule fallback; any provider/parsing exception also invokes fallback.
39. **How does review service know order validity?** It has an Order HTTP client. Validate caller ownership and eligible order status in server-side logic.
40. **What is service database separation here?** Named DBs are separate schemas on one Compose MySQL instance, not separately provisioned clusters.
41. **How are schemas created?** Compose mounts init SQL; service JDBC URLs include `createDatabaseIfNotExist=true`; Hibernate update is configured. Production migration history is not shown.
42. **What are admin APIs?** Legacy backend includes separate admin controllers/services for users, gigs, categories, orders, transactions, reviews and dashboard.
43. **Can UI role checks secure admin?** No. They only control navigation; API must authenticate and authorize every admin operation.
44. **How does CORS work?** Gateway global CORS permits broad origins/methods/headers with credentials in current config; that should be narrowed for production. FastAPI also allows wildcard origins and credentials.
45. **How test services?** Repository includes unit/service and application tests for auth, gateway, user, gig, order, review and wallet. Test resources include configs; test existence does not guarantee full integration coverage.
46. **What is missing from observability?** Actuator endpoints are configured, but centralized logs/traces and correlation propagation were not verified.
47. **Why `ddl-auto=update` is risky?** Runtime schema changes can be nondeterministic and hard to review/rollback. Use versioned migrations and deployment sequencing.
48. **How is frontend state managed?** Auth uses Context; domain hooks such as `useOrder`/`useWallet` encapsulate feature state; Axios service modules handle network calls.
49. **Why not put entities in HTTP responses?** Lazy relations, recursive serialization, data leakage and persistence coupling. Return explicit response DTOs.
50. **How does API pagination work?** Frontend has pagination controls/utilities; confirm each backend endpoint’s `Pageable` behavior before claiming server-side pagination everywhere.
51. **What is a risk in localStorage auth?** XSS can read tokens. Mitigate XSS and consider secure HttpOnly cookie architecture with CSRF defense.
52. **What if Gateway service path is wrong?** Compare frontend URL, route predicate, service application name, controller mapping and Eureka registry ID; inspect 404 vs 503 and gateway logs.
53. **Why are AI/notification routes notable?** Config exists, but runtime containers/registered notification service are absent from Compose. They need explicit deployment wiring.
54. **How protect AI cost?** Require auth/authorization where appropriate, input limits, per-user quotas, concurrency bounds, provider timeout, usage monitoring and abuse controls.
55. **Can the fallback be trusted?** It is deterministic heuristic text generation, not model inference; output may be generic or inaccurate and requires user editing.
56. **What happens if profile lookup fails on mount?** Auth context tries `/auth/me`; if both fail it logs a warning and retains prior cached user/token state. Consider token validity and explicit expired-session handling.
57. **How would you prevent an admin seeder risk?** Inspect `AdminSeeder`, externalize credentials, make seed idempotent, avoid predictable defaults, and restrict it to an explicit profile/secure bootstrap process.
58. **How model an order state machine?** Enumerate allowed transitions, enforce in service transaction, record actor/time, reject invalid transitions with 409, and publish notifications after durable state update.
59. **How preserve audit history?** Append immutable transaction/order events with actor, timestamp, correlation ID and before/after state where policy requires; restrict access and retention.
60. **What is your honest technical summary?** The repo demonstrates a marketplace UI, modular monolith, and service decomposition with JWT, Eureka, escrow concepts and AI generation. Production readiness still depends on wiring, security hardening, migration discipline, resilience and observability.

---

## 15. Scenario-based and system design questions

For every case use: **problem → cause → investigate → immediate mitigation → durable design → pattern → current project → improvement**. The “current project” column describes evidence/limitations, not an assumed production guarantee.

| # | Scenario and answer outline |
|---:|---|
| 1 | **Two clients order the same gig simultaneously.** Race on availability/duplicate work; inspect transaction logs and DB constraints. Temporarily serialize/disable conflicting checkout. Add atomic conditional update/unique constraint or versioned reservation with expiry. Use optimistic lock/idempotency. Project order/gig are separate services; no reservation protocol was verified. Add explicit capacity model and concurrency test. |
| 2 | **Wallet lock succeeds, order creation fails.** Partial commit from remote calls. Inspect wallet escrow by order reference and order logs. Stop duplicate retry, reconcile/refund. Persist Saga state and idempotent compensation/outbox. Project uses synchronous client calls; cross-service atomicity is absent. Add durable orchestration and reconciliation job. |
| 3 | **Order saves but wallet call times out.** Unknown outcome, not necessarily failed. Query wallet by idempotency key; avoid blind retry. Mark payment pending and reconcile. Use command key and saga retry. Project has wallet client but no verified idempotency mechanism. |
| 4 | **Microservice unavailable.** Upstream 5xx/timeout. Check health, logs, registry, DB and deployment. Reduce traffic/fail fast. Add timeout, circuit breaker, bulkhead, retry only idempotent calls. These policies were not verified in config. |
| 5 | **Eureka unavailable.** New registration/discovery fails. Inspect Eureka and cached registry. Keep known routes if safe; restore registry. Run redundant registry and client cache; avoid registry as per-request hard dependency. Compose has one Eureka instance. |
| 6 | **Gateway stops responding.** All external routes fail. Check process, heap, route config, saturation. Restart/rollback and bypass only through controlled internal diagnostic path. Run replicas behind load balancer, health checks, capacity metrics. Compose exposes one Gateway. |
| 7 | **DB pool exhausted.** Requests wait for connections. Inspect pool metrics, active transactions, slow queries, leaks. Shed load and stop expensive jobs. Fix query/transaction duration; size pools against DB max connections; add bulkheads. Actuator metrics enabled selectively; pool dashboards not verified. |
| 8 | **JWT expires during session.** API returns 401. Inspect expiry and clock skew. Current UI clears token and redirects. Add secure refresh rotation or reauthentication with explicit UX; no refresh flow was verified. |
| 9 | **User accesses someone else’s order.** IDOR/ownership failure. Audit endpoint authorization and logs. Deny request; avoid leaking whether resource exists if needed. Enforce owner in service query (`id AND clientId`) and admin policy. Frontend guards do not solve this. |
| 10 | **Same request processed twice.** Client retry/timeout. Compare command IDs and ledger/order references. Reconcile duplicate effects. Persist idempotency keys with unique constraint and response. No universal mechanism verified. |
| 11 | **Query becomes slow.** Data growth or poor plan. Capture SQL/EXPLAIN and latency distribution. Add suitable index/limit hot query. Rework access pattern, pagination, projections/cache. Hibernate SQL config exists, but production query observability was not verified. |
| 12 | **Thousands of simultaneous users.** Saturation in threads, pools or DB. Load test and identify bottleneck. Apply rate limits and shed load. Scale stateless services, cache, tune bounded pools, partition hot data. Compose uses small memory settings and single MySQL. |
| 13 | **Service returns malformed DTO.** Contract drift. Inspect version and serialization logs. Fail closed for unsafe operation. Validate schema and maintain backward-compatible API versions/consumer contract tests. Typed DTOs exist; contract tests were not verified. |
| 14 | **Two services update related data.** Cross-service transaction problem. Trace workflow and state ownership. Stop unsafe retries, reconcile. Saga + outbox + idempotent consumers. Project synchronous order/wallet dependency needs this evolution. |
| 15 | **Gemini unavailable.** External provider outage/quota. Inspect provider errors and fallback rate. Serve heuristic fallback with visible status. Add timeout, quota, circuit breaker, metrics and evaluated fallback. Code has fallback on missing key/exception; explicit timeout not verified. |
| 16 | **Malformed user input.** Binding or domain invariant failure. Inspect validation response. Reject early with field errors. Add Bean Validation, canonicalization and payload size limits. DTO layers exist but validation is uneven. |
| 17 | **React rerenders repeatedly.** State/effect feedback. React DevTools and render profiling. Revert problematic effect. Derive data, fix dependencies, cleanup subscriptions; memoize only measured hot paths. Project uses hooks and StrictMode. |
| 18 | **Large request flood.** Resource exhaustion/abuse. Inspect rate and queue metrics. Apply edge rate limit / block abuse. Per-user quotas, bounded queue, backpressure, WAF if appropriate. No rate limiter verified. |
| 19 | **Notification route returns 503.** No registry instance. Check Compose and Eureka IDs. Start/register service or disable route. Add health-aware deployment and contract checks. Current compose lacks notification service though Gateway route exists. |
| 20 | **AI endpoint inaccessible in Docker.** Gateway default localhost points inside gateway container. Inspect `AI_SERVICE_URL` and network. Set service DNS/host mapping. Add AI service to Compose and health dependency. AI container is absent. |
| 21 | **CORS preflight fails.** Browser OPTIONS denied or duplicate headers. Inspect browser network and Gateway config. Correct allowed origin/method/header. Restrict explicit origins and dedupe consistently. Gateway and AI currently use broad wildcard configurations. |
| 22 | **MySQL container restarts.** OOM, disk, invalid config. Inspect container events, health, volume and memory. Restore DB from backup if corruption. Set resource budget, backups, storage monitoring, HA. Compose is single local MySQL with persistent volume, not HA. |
| 23 | **Order status jumps illegally.** Concurrent/stale update or weak state logic. Inspect audit rows and transition code. Revert/hold fulfillment. Enforce transition graph with version column and actor checks. Add audit trail and state-machine tests. |
| 24 | **Wallet balances do not match ledger.** Lost update/manual mutation/partial transaction. Recompute from ledger and compare. Freeze affected operation if needed. Immutable ledger, atomic locked updates, reconciliation. Verify current balance strategy before asserting protection. |
| 25 | **Freelancer edits a gig during checkout.** Snapshot inconsistency. Inspect order’s price/title source. Honor accepted quote. Store order-time snapshot and validate price/version atomically. Service split needs an explicit snapshot contract. |
| 26 | **Review submitted before completion.** Business eligibility bypass. Inspect Review→OrderClient check and status. Reject review; remediate abusive data. Validate order state and reviewer ownership server-side, unique constraint per eligible order. Review client exists; exact constraint needs source verification. |
| 27 | **JWT accepted by one service but rejected by another.** Key/claim/clock/config mismatch. Compare algorithm, secret source, clock and claim mapping without logging token. Align key rotation and shared verifier library/JWKS. Gateway and auth configure secret; ensure identical secure env value. |
| 28 | **Service is registered but broken.** Eureka lease proves process contact, not function. Probe readiness and dependencies. Remove unhealthy instance. Add readiness/liveness distinction and health-aware routing. Compose starts discovery before services but health semantics are limited. |
| 29 | **Retry causes duplicate escrow.** Retried non-idempotent POST. Correlate order/escrow refs. Stop retries and reconcile. Idempotency key + unique operation reference, bounded backoff. Explicit idempotency is not verified. |
| 30 | **Circular Spring dependencies.** Design coupling between beans. Inspect constructor graph. Break cycle by extracting shared policy/interface. Avoid lazy workaround unless legitimate; service boundaries should be acyclic. |
| 31 | **Stack trace leaks internal details.** Exception handler returns message/provider detail. Inspect response body/log correlation. Restrict response to safe code/message. Centralize redaction; log full cause internally with trace ID. AI endpoint currently surfaces error detail on failure. |
| 32 | **Admin seeding creates insecure account.** Predictable seed credentials/config. Audit seeder and active profiles. Disable or rotate immediately. Secret-managed bootstrap, forced password change, idempotent controlled provisioning. Inspect `AdminSeeder` before describing exact behavior. |
| 33 | **Vite frontend points at wrong API.** Environment mismatch. Inspect built `VITE_API_BASE_URL` and network. Correct deployment config. Validate build-time env per environment; add smoke check. Client defaults to localhost:8080. |
| 34 | **API version changes break old UI.** Contract incompatibility. Compare OpenAPI/payloads. Roll back or support previous contract. Version/expand-contract rollout; consumer contract tests. No versioning strategy verified beyond AI URL version prefix. |
| 35 | **Slow external Gemini response ties up requests.** Provider latency. Inspect timing and worker saturation. Enforce bounded timeout and return fallback/status. Circuit breaker, async generation if workflow permits, request quotas. Explicit timeout absent in inspected Gemini call. |
| 36 | **Large AI prompt inflates cost.** Unbounded input. Inspect request size and usage. Cap input/output. Set length quotas, model token budget, abuse monitoring, cost alerts. Request model uses typed body; explicit size controls need strengthening. |
| 37 | **Malicious prompt asks for secrets.** Prompt injection/user-controlled content. Inspect data sent and tool permissions. Keep secrets out of model context. Treat prompt as untrusted, no privileged tools, strict output validation. Current generation only creates listing content; preserve this narrow capability. |
| 38 | **Container starts before DB is ready.** Startup race. Inspect health state and connection retry logs. Wait/restart after readiness. Compose health dependency exists for MySQL services; add application health checks and bounded startup retry. |
| 39 | **Eureka route ID case mismatch.** Registry name vs `lb://` value. Inspect registry and YAML. Align names/casing. Add route smoke tests. Gateway enables lowercase locator but explicit routes use uppercase IDs. |
| 40 | **One noisy service starves all.** Shared CPU/thread/pool pressure. Inspect per-service utilization. Throttle noisy route. Bulkheads, quotas, resource requests/limits, separate pools and autoscaling. No bulkhead policy verified. |

---

## 16. Debugging and code review

| Symptom | Investigation and fix |
|---|---|
| `NullPointerException` | Find first application frame; identify nullable input/state; validate at boundary, model absence explicitly, avoid blind catch. |
| `LazyInitializationException` | Find serialization/access after persistence context. Fetch use-case data in transaction and map to DTO; do not globally switch to eager. |
| `StackOverflowError` | Inspect recursion termination and bidirectional serialization. Add base case/iterative traversal or DTO projections. |
| `ConcurrentModificationException` | Mutation during fail-fast iteration. Use iterator removal, collect then mutate, or concurrent collection appropriate to semantics. |
| DB connection failure | Verify DNS/port/credentials/schema/readiness/pool saturation, then inspect DB and service logs. Never print secrets. |
| Wrong HTTP status | Map validation 400, unauthenticated 401, forbidden 403, absent 404, conflict 409, unexpected 500; keep body consistent. |
| CORS failure | Inspect preflight OPTIONS and allowed origin/credentials. Browser CORS error does not prove API is down. |
| JWT invalid | Check Bearer format, key/config consistency, expiry, algorithm, clock; never log full token. |
| Infinite React rendering | Inspect state updates in render/effect and unstable effect dependencies; profile before memoizing. |
| Memory leak | Heap dump/retained paths; inspect static collections, listeners, unclosed resources and React effects. |
| Slow SQL | Capture execution plan, query count, rows scanned and N+1; add measured index/projection/pagination. |
| API timeout | Trace hop-by-hop latency; define deadlines and dependency timeout; avoid unbounded retries. |
| Circular dependency | Inspect bean graph; extract an abstraction or invert dependency; avoid arbitrary `@Lazy` patch. |
| Transaction boundary bug | Verify proxy interception, exception rollback rules, transaction duration, DB ownership; no transaction spans remote service commits. |

### Bug snippets

**1. Null unboxing**

```java
Integer count = request.count();
if (count > 0) { /* NPE when null */ }
```

Fix by validating non-null/positive with `@NotNull @Positive` and binding into a validated request DTO; do not quietly treat missing count as zero unless that is the contract.

**2. Lost update**

```java
Wallet w = repository.findByUserId(userId).orElseThrow();
w.setBalance(w.getBalance().subtract(amount));
repository.save(w);
```

Two transactions can read the same balance and overwrite each other. Use a version column and retry on conflict, pessimistic row lock, or an atomic conditional update such as `UPDATE wallet SET balance=balance-? WHERE user_id=? AND balance>=?`, checking affected rows. Record ledger movement in the same local transaction.

**3. Unsafe equality contract**

```java
@Override public boolean equals(Object o) { return id.equals(((Gig)o).id); }
// missing null/type checks and hashCode
```

Use `instanceof`, null-safe identity semantics, and matching `hashCode`; be careful with generated IDs before persistence.

**4. Effect loop**

```jsx
useEffect(() => { setOptions({ sort: "new" }); }, [options]);
```

Each state update creates a new object, changing dependency identity. Make the object a constant where safe, derive it during render, or depend on primitive fields; only use state if it truly changes over time.

**5. Leaking timer**

```jsx
useEffect(() => { setInterval(refresh, 1000); }, []);
```

Fix: `useEffect(() => { const id = setInterval(refresh, 1000); return () => clearInterval(id); }, [refresh]);` and stabilize `refresh` only if needed.

---

## 17. Technical fundamentals for a cybersecurity product company

These are general product-engineering concepts, not claims about any target company’s proprietary design.

| Concept | Software engineering explanation |
|---|---|
| Cybersecurity | Protect systems/data by reducing likelihood and impact of unauthorized access, disruption, alteration or disclosure. Engineering includes identity, least privilege, secure defaults, monitoring and response. |
| SIEM | Security Information and Event Management collects, normalizes, correlates and searches security telemetry to support detection and investigation. Scale requires ingestion pipelines, schemas, retention and query design. |
| Security Data Lake | Central store for high-volume raw and normalized security data, often retaining varied formats for later analysis. Schema-on-read flexibility trades off with governance and query consistency. |
| Database Activity Monitoring | Captures/analyzes database access and operations to detect risky queries, policy violations and suspicious behavior. It must protect the monitoring pipeline itself and account for latency/coverage. |
| Security event/log | A timestamped record of an action or state, with source, actor, target, outcome and context. Logs differ in quality, clock accuracy and trustworthiness. |
| Log ingestion | Collect → parse → validate → enrich → normalize → buffer → persist. Backpressure, malformed records, duplicates, late data and schema evolution are core concerns. |
| Event processing | Stream or batch computation over events, such as rule matching, aggregation, correlation or anomaly scoring. Consider ordering, windows, replay and idempotency. |
| Structured/unstructured | Structured data follows a schema (columns/JSON fields); unstructured data may be raw text, blobs or varied documents. Parsing can be lossy; retain raw source where policy allows. |
| Object storage | Durable blob/key storage for large immutable or semi-structured objects; not a relational query engine. Partition metadata/index separately for retrieval. |
| Storage-compute separation | Store durable data independently from query workers; scale compute based on workload while controlling data locality, cache and network cost. |
| Partitioning | Split data by key/time/tenant across files, tables or nodes. Good partition keys prune reads; poor/high-cardinality keys create small files or skew. |
| Indexing | Auxiliary structure accelerates lookup/filter/join at storage and write cost. For log platforms, inverted/time indexes help search; design for actual query patterns. |
| Horizontal scaling | Add instances/nodes and distribute workload. Requires stateless services or shared state design, partitioning, balancing and failure handling. |
| Authentication/authorization | Verify identity, then enforce permitted actions and scope. Audit both decisions; enforce server-side and least privilege. |
| Encryption at rest/in transit | At rest protects persisted media/backups using managed keys; in transit protects network links with TLS. Key rotation, access control and endpoint verification matter. |
| Audit logging | Tamper-resistant record of security-relevant actions and actor/time/result. Avoid logging secrets/PII unnecessarily; control access and retention. |
| Anomaly detection | Identify behavior deviating from baseline or expected model. Outputs are probabilistic signals requiring calibration, explainability, drift monitoring and analyst workflow. |

**Interview angle:** For a telemetry platform, explain data volume, event-time vs ingestion-time, schema registry/evolution, partition keys, retention tiers, query latency, tenant isolation, encryption and auditability. Do not claim a specific vendor or architecture without evidence.

---

## 18. Coding round practice

Problems below are grouped by difficulty. Core patterns have Java solutions; for remaining practice prompts, the expected optimized technique and complexity are specified so the candidate can implement under interview conditions. LeetCode IDs refer to canonical problem titles.

### Easy

**1. Two Sum — #1.** Given integer array and target, return two distinct indices. Example `[2,7,11,15], 9` → `[0,1]`. Brute force: nested loops O(n²)/O(1). Optimized: hash map O(n) expected/O(n).

```java
static int[] twoSumPractice(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) return new int[]{j, i};
        seen.put(nums[i], i);
    }
    return new int[0];
}
```

**2. Valid Parentheses — #20.** Input `"({[]})"` → `true`. Brute force repeatedly remove adjacent matching pairs O(n²); optimized stack O(n) time/O(n) space; reject unmatched/invalid closers.

```java
static boolean valid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.isEmpty()) return false;
            char o = st.pop();
            if ((c == ')' && o != '(') || (c == ']' && o != '[') || (c == '}' && o != '{')) return false;
        }
    }
    return st.isEmpty();
}
```

**3. Binary Search — #704.** `[1,3,5,7], 5` → `2`. Linear brute force O(n); binary O(log n)/O(1). Empty array and absent target return `-1`; input must be sorted.

```java
static int search(int[] a, int x) {
    int l = 0, r = a.length - 1;
    while (l <= r) {
        int m = l + (r - l) / 2;
        if (a[m] == x) return m;
        if (a[m] < x) l = m + 1; else r = m - 1;
    }
    return -1;
}
```

### Medium

**4. Longest substring without repeats — #3.** `"abcabcbb"` → `3`. Brute enumerate/check every substring O(n²) or worse; sliding window with last-seen index O(n), O(min(n, alphabet)) space. Unicode code-point interpretation may require a different key type.

```java
static int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        left = Math.max(left, last.getOrDefault(c, -1) + 1);
        last.put(c, right);
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**5. Product of Array Except Self — #238.** `[1,2,3,4]` → `[24,12,8,6]`. Brute recompute product per index O(n²); prefix/suffix products O(n), O(1) extra excluding output; handle zero and multiplication overflow.

**6. Reverse Linked List — #206.** `1→2→3` → `3→2→1`. Brute copy into array O(n) space; iterative pointer reversal O(n)/O(1). Save next pointer before rewiring; null list is valid.

```java
static ListNode reverse(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}
```

**7. Subarray Sum Equals K — #560.** `[1,1,1], k=2` → `2`. Enumerating all subarrays O(n²); prefix sum frequency O(n) expected/O(n). Include `{0:1}` initially; negative values invalidate ordinary positive-only sliding window.

```java
static int subarraySum(int[] a, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    freq.put(0, 1);
    int sum = 0, count = 0;
    for (int x : a) {
        sum += x;
        count += freq.getOrDefault(sum - k, 0);
        freq.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

### Medium/Hard pattern prompts

| Problem | Example output | Brute → optimized | Edge cases |
|---|---|---|---|
| Merge Intervals (#56) | `[[1,3],[2,6]] → [[1,6]]` | Pairwise merge O(n²) → sort by start and sweep O(n log n), O(n) output | Touching intervals policy; empty input. |
| Top K Frequent Elements (#347) | `[1,1,1,2,2,3],2 → [1,2]` | Sort frequencies O(n log n) → bucket O(n) or heap O(n log k) | Ties may allow any order; k bounds. |
| Group Anagrams (#49) | `eat,tea,tan → groups` | Compare every pair → canonical sorted key O(n·m log m) or frequency key O(n·m) | Empty strings, alphabet assumptions. |
| Minimum Window Substring (#76) | `ADOBECODEBANC, ABC → BANC` | Test all substrings O(n²·alphabet) → sliding window O(n·alphabet) | Duplicated target characters, no solution. |
| Search Rotated Array (#33) | `[4,5,6,7,0,1,2],0 → 4` | Linear O(n) → modified binary O(log n) | Duplicates variant differs; empty array. |
| Detect Cycle (#141) | cycle present → `true` | visited set O(n) space → Floyd O(n)/O(1) | self-loop, null, one node. |
| Level Order Traversal (#102) | `[[3],[9,20],[15,7]]` | Repeated depth scans → BFS O(n)/O(width) | Empty root; enqueue children once. |
| Number of Islands (#200) | grid → island count | Start DFS from each cell redundantly → mark visited BFS/DFS O(rows·cols) | Empty/ragged grid, mutation contract. |

### Harder practice

**8. LRU Cache — #146.** Design `get/put` O(1). Brute list scan O(n); optimized HashMap + doubly linked list O(1) expected per operation, O(capacity) space. Handle capacity zero and update recency on both get and put.

```java
// Standard library alternative: LinkedHashMap in access-order.
class Lru<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    Lru(int capacity) { super(capacity, 0.75f, true); this.capacity = capacity; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) {
        return size() > capacity;
    }
}
```

**9. Coin Change — #322.** Coins `[1,2,5]`, amount `11` → `3`. Brute enumerate combinations exponential; DP `dp[a]=min(dp[a-c]+1)` O(amount·coins) time/O(amount) space. Return `-1` if unreachable; reject nonpositive coins.

**10. Validate BST — #98.** Given root, check strict BST ordering. Brute collect inorder and ensure increasing O(n) time/O(n); optimized recursive bounds O(n)/O(h). Handle integer extremes with `long` bounds and explicitly define duplicate policy.

---

## 19. Interview follow-up questions

Use these to deepen the conversation after an initial answer; answer with a concrete invariant, failure mode, or measurement.

| Initial topic | Follow-ups (2–5) |
|---|---|
| Marketplace architecture | Which service owns the order price snapshot? What happens during partial checkout? Which component is the availability bottleneck? Why might a modular monolith be better today? |
| JWT | How revoke before expiry? How rotate keys without outage? What claims belong in a token? How do you defend against XSS if browser stores a bearer token? |
| Wallet consistency | Can two debits overspend? How is ledger reconciled with balance? How make refund idempotent? Which isolation/locking strategy and why? |
| JPA | How detect N+1? What breaks when collection fetch join is paginated? When is `save` unnecessary? How avoid recursive JSON serialization? |
| Microservices | How prevent cascading failure? What does Saga compensation mean? How version events? How trace a request across processes? |
| AI feature | What if output is valid JSON but unsafe/wrong? How handle quotas? How distinguish fallback in UI? What data should never be sent to the model? |
| React hooks | Why does effect run twice in development StrictMode? How cancel stale requests? What causes context-wide rerenders? When does memoization make performance worse? |
| SQL indexes | Which query plan proves the index helps? Why can a composite index not serve every predicate? How handle hot partitions? What is write amplification? |
| Docker | Why does `localhost` fail between containers? How do volumes differ from bind mounts? How prevent secrets in image layers? How roll back a bad deployment? |
| Security product data | How preserve raw event while normalizing? What is event time vs ingestion time? How isolate tenants in indexes/storage? How design retention and audit evidence? |

---

## 20. Rapid revision

### Java and collections

- `==` compares primitive values or reference identity; `equals` compares logical content when implemented.
- Equal objects must share hash code. `ArrayList` random get O(1), middle insert O(n); `LinkedList` indexed get O(n); hash lookup expected O(1); `TreeMap` O(log n).
- `volatile` visibility, not compound atomicity. `synchronized` mutual exclusion + visibility. Atomic CAS for single-variable operations.
- `String` immutable; `StringBuilder` mutable/single-threaded; `StringBuffer` synchronized legacy option.

### Spring annotations

`@SpringBootApplication` (configuration + auto-config + scan), `@RestController`, `@RequestMapping`, `@Service`, `@Repository`, `@Component`, `@Configuration`, `@Bean`, `@Transactional`, `@Valid`, `@RestControllerAdvice`, `@ExceptionHandler`, `@Profile`, `@PreAuthorize`.

### HTTP and security

- GET read, POST create/action, PUT replace, PATCH partial update, DELETE remove.
- 200 OK, 201 created, 204 no body, 400 invalid, 401 unauthenticated, 403 unauthorized, 404 absent, 409 conflict, 429 throttled, 500 internal, 503 unavailable.
- JWT: credentials → issue signed short-lived token → client sends Bearer → validate signature/expiry → authorize role and ownership. Signature does not encrypt claims.
- CORS controls browser cross-origin access; CSRF exploits ambient credentials; neither replaces authorization.

### Database and distributed systems

- Joins: INNER matches; LEFT keeps all left rows; RIGHT keeps all right; FULL keeps both (support varies).
- `WHERE` filters rows; `GROUP BY` aggregates; `HAVING` filters groups; window functions retain row-level context.
- ACID; indexes speed reads but cost writes/storage. Keep DB transactions local and short.
- Patterns: timeout, bounded retry with jitter, circuit breaker, bulkhead, idempotency, Saga, outbox, tracing.
- Project: Gateway + Eureka + six Java domain services in Compose; separate logical schemas; synchronous order→gig/wallet calls; AI and notification are not in that Compose runtime.

### React and JavaScript

- `useState` state; `useEffect` external synchronization/cleanup; `useMemo` cached value; `useCallback` cached function identity; `useRef` mutable value/DOM.
- `var` function-scoped; `let/const` block-scoped; closure retains lexical environment; promise callbacks are microtasks before timer tasks.
- Project auth context persists token/user in localStorage; Axios attaches bearer token and clears on 401; route guards are not server authorization.

### Docker commands

```bash
docker compose up --build
docker compose ps
docker compose logs -f order-service
docker inspect <container>
docker network inspect <network>
```

Container DNS uses Compose service names; internal service-to-service port is the container port. Persist database files using a volume. Keep secrets out of images and source control.

### Last-minute project points

1. State clearly that both a monolith (`backend/`) and service stack (`microservices/`) are present.
2. Explain six Java domain services plus Gateway and Eureka in Compose; AI and notification code exist but are not Compose services.
3. Mention escrow and internal wallet bookkeeping, not an unverified external payment processor.
4. Describe synchronous order-client calls and partial failure risk; do not claim distributed atomicity.
5. Be honest about JWT localStorage, missing verified refresh flow, broad CORS, `ddl-auto=update`, and resilience/observability gaps.
6. Gemini generation uses schema-constrained JSON plus heuristic fallback; fallback output still needs user review.

---

## Source verification notes

- Microservices runtime and routing: `microservices/docker-compose.yml`, `microservices/api-gateway/src/main/resources/application.yml`, and the per-service `application.yml` files.
- Gateway JWT: `microservices/api-gateway/src/main/java/com/freelancemarketplace/apigateway/filter/JwtAuthenticationFilter.java` and `security/JwtService.java`.
- AI: `microservices/ai-service/main.py`, `app/controllers/ai_controller.py`, `app/services/gemini_service.py`, `app/config.py`, `app/prompts/gig_prompt.py`, request/response Pydantic models.
- Frontend auth/API: `frontend/src/context/AuthContext.jsx`, `frontend/src/services/apiClient.js`, `frontend/src/services/aiApi.js`, `frontend/src/components/auth/ProtectedRoute.jsx`, and `frontend/src/app/App.jsx`.
- Legacy backend: `backend/src/main/java/com/freelancemarketplace` and `backend/src/main/resources/application.properties`.

This handbook is a study aid, not a claim that every configured endpoint is live. Before an interview, run the exact target stack and inspect its active profile/environment, then tailor answers to what is actually deployed.
