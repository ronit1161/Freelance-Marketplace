# Auth Service Specification

> **Service Path**: `microservices/auth-service/`  
> **Source Verification Root**: `microservices/auth-service`

---

## 1. Purpose

The **Auth Service** is responsible for user identity management, registration, credential authentication, password hashing, and cryptographic JSON Web Token (JWT) issuance. It serves as the authoritative credential authority for the marketplace and exposes administrative controls for user management and account suspension.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Client["API Gateway (:8080)"] -->|HTTP /auth/**| AuthController["AuthController (:8081)"]
    AuthController --> AuthService["AuthServiceImpl"]
    AuthService --> AuthRepo["AuthUserRepository"]
    AuthRepo --> MySQL[("freelance_auth_db")]
    AuthService --> JwtUtils["JwtUtils (HS256)"]
    AuthService --> PasswordEncoder["BCryptPasswordEncoder (Strength: 12)"]
    AuthService -->|OpenFeign: POST /users/internal/init| UserClient["UserClient -> USER-SERVICE"]
```

---

## 3. Endpoints Specification

All endpoints are declared in [AuthController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L18-L92):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public (Unrestricted) | `RegisterRequest` (JSON) | `ApiResponse<AuthResponse>` | [AuthController.java:24-31](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L24-L31) |
| `POST` | `/auth/login` | Public (Unrestricted) | `LoginRequest` (JSON) | `ApiResponse<AuthResponse>` | [AuthController.java:33-39](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L33-L39) |
| `GET` | `/auth/validate` | Public (Header optional) | `Authorization: Bearer <token>` | `ApiResponse<TokenValidationResponse>` | [AuthController.java:41-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L41-L49) |
| `GET` | `/auth/me` | Authenticated User | Bearer Token (`@AuthenticationPrincipal`) | `ApiResponse<AuthResponse>` | [AuthController.java:51-59](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L51-L59) |
| `GET` | `/auth/admin/users` | `ROLE_ADMIN` | Header `X-User-Role` or JWT Principal | `ApiResponse<List<UserSummaryResponse>>` | [AuthController.java:61-74](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L61-L74) |
| `PATCH` | `/auth/admin/users/{userId}/toggle-block` | `ROLE_ADMIN` | Path variable `userId`, Header `X-User-Role` | `ApiResponse<UserSummaryResponse>` | [AuthController.java:76-92](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L76-L92) |

### Request and Response Models
- **`RegisterRequest`** ([RegisterRequest.java:12-32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/dto/request/RegisterRequest.java#L12-L32)):
  - `username` (`String`, 3–50 chars, required)
  - `email` (`String`, valid email format, max 100 chars, required)
  - `password` (`String`, min 6 chars, required)
  - `role` (`Role`: `ROLE_CLIENT` or `ROLE_FREELANCER`; `ROLE_ADMIN` is strictly rejected)
- **`LoginRequest`** ([LoginRequest.java:9-19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/dto/request/LoginRequest.java#L9-L19)):
  - `identifier` (`String`, username or email address, required)
  - `password` (`String`, required)
- **`AuthResponse`** ([AuthResponse.java:12-25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/dto/response/AuthResponse.java#L12-L25)):
  - `token` (`String`, JWT compact token)
  - `tokenType` (`"Bearer"`)
  - `userId` (`Long`)
  - `username` (`String`)
  - `email` (`String`)
  - `role` (`Role`)
  - `expiresIn` (`Long`, default 86,400,000 ms)
- **`TokenValidationResponse`** ([TokenValidationResponse.java:10-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/dto/response/TokenValidationResponse.java#L10-L21)):
  - `valid` (`boolean`), `userId` (`Long`), `username` (`String`), `email` (`String`), `role` (`Role`), `issuedAt` (`Date`), `expiresAt` (`Date`)
- **`UserSummaryResponse`** ([UserSummaryResponse.java:10-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/dto/response/UserSummaryResponse.java#L10-L21)):
  - `id` (`Long`), `username` (`String`), `email` (`String`), `role` (`Role`), `active` (`boolean`), `blocked` (`boolean`), `createdAt` (`LocalDateTime`)

---

## 4. Database Entities

The service maintains a single entity in MySQL table `auth_users` ([AuthUser.java:11-58](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/entity/AuthUser.java#L11-L58)):

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `Long` | Primary Key, Auto-Increment | Internal credential identifier |
| `username` | `String` (50) | `NOT NULL`, `UNIQUE`, Indexed | Unique username handle |
| `email` | `String` (100) | `NOT NULL`, `UNIQUE`, Indexed | Unique account email |
| `password_hash` | `String` (255) | `NOT NULL` | BCrypt password hash (12 rounds) |
| `role` | `Role` (30) | `NOT NULL`, `EnumType.STRING` | Authority: `ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN` |
| `is_active` | `boolean` | `NOT NULL`, Default `true` | Soft account active status flag |
| `is_blocked` | `boolean` | `NOT NULL`, Default `false` | Administrator suspension flag |
| `created_at` | `LocalDateTime` | `NOT NULL`, Immutable | Initial creation timestamp |
| `updated_at` | `LocalDateTime` | `NOT NULL` | Last update timestamp |

---

## 5. Outbound Inter-Service Calls

The Auth Service communicates synchronously with the User Service via OpenFeign:

- **Client**: `UserClient` ([UserClient.java:12-16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/client/UserClient.java#L12-L16)).
- **Target Service**: `USER-SERVICE` registered in Eureka.
- **Endpoint**: `POST /users/internal/init`
- **Trigger**: Executed during registration in `AuthServiceImpl.register` ([lines 68-78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/service/impl/AuthServiceImpl.java#L68-L78)).
- **Payload**: `InitializeProfileRequest(userId, role, fullName)`
- **Failure Behavior**: If `USER-SERVICE` is unavailable or returns an error, the transaction rolls back, and `ApiException("User profile creation failed. Please try again later.", HttpStatus.SERVICE_UNAVAILABLE)` is raised.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/auth-service/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L1-L40):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8081` | Embedded Tomcat listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L2) |
| `MYSQL_HOST` | `localhost` | MySQL hostname | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | `3306` | MySQL port | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_AUTH` | `freelance_auth_db` | Dedicated database schema | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8) |
| `MYSQL_USER` | `root` | MySQL username | [application.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | `manager` | MySQL password | [application.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L10) |
| `JWT_SECRET` | `404E635266...` (256-bit hex) | HMAC-SHA256 signing secret key | [application.yml:24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L24) |
| `JWT_EXPIRATION_MS` | `86400000` (24 hours) | JWT validity duration in milliseconds | [application.yml:25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L25) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:30](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L30) |

---

## 7. Limitations & Open Questions

1. **Synchronous Profile Coupling**:
   - `AuthServiceImpl.register` invokes `USER-SERVICE` via synchronous OpenFeign inside `@Transactional`. If `USER-SERVICE` experiences downtime or latency, user registration fails entirely.
2. **Missing Token Revocation / Blacklist**:
   - JWT tokens are stateless with a 24-hour expiration. There is no distributed Redis blacklist or token revocation mechanism upon logout or account blocking.
3. **Admin User Seeding**:
   - Default administrator account is seeded at startup via [AdminDataInitializer.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/config/AdminDataInitializer.java#L23-L44) with hardcoded credentials (`admin` / `admin123`). This must be secured before production deployment.
