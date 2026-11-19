# User Service Specification

> **Service Path**: `microservices/user-service/`  
> **Source Verification Root**: `microservices/user-service`

---

## 1. Purpose

The **User Service** manages user domain profiles for clients and freelancers. It maintains user bio data, full names, skill tags, professional experience, avatar image URLs, and exposes search capabilities for browsing qualified freelancers. It acts as the downstream profile provider initialized by the Auth Service upon registration.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Gateway["API Gateway (:8080)"] -->|HTTP /users/**| Controller["UserProfileController (:8082)"]
    AuthSvc["Auth Service (:8081)"] -->|POST /users/internal/init| Controller
    Controller --> Service["UserProfileServiceImpl"]
    Service --> Repo["UserProfileRepository"]
    Repo --> MySQL[("freelance_user_db")]
```

---

## 3. Endpoints Specification

All endpoints are defined in [UserProfileController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L17-L66):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/users/profile/{userId}` | Public | Path variable `userId` (`Long`) | `ApiResponse<UserProfileResponse>` | [UserProfileController.java:24-28](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L24-L28) |
| `GET` | `/users/profile` | Authenticated User | Header `X-User-Id` (`Long`) | `ApiResponse<UserProfileResponse>` | [UserProfileController.java:30-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L30-L36) |
| `PUT` | `/users/profile` | Authenticated User | Header `X-User-Id`, `UpdateUserProfileRequest` | `ApiResponse<UserProfileResponse>` | [UserProfileController.java:38-45](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L38-L45) |
| `POST` | `/users/internal/init` | Internal Service (Auth Service) | `InitializeProfileRequest` | `ApiResponse<UserProfileResponse>` | [UserProfileController.java:47-56](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L47-L56) |
| `GET` | `/users/freelancers` | Public | Params: `skill` (`String`), `minExperience` (`Integer`) | `ApiResponse<List<FreelancerProfileResponse>>` | [UserProfileController.java:58-65](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L58-L65) |

### Request & Response Models
- **`UpdateUserProfileRequest`** ([UpdateUserProfileRequest.java:10-24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/dto/request/UpdateUserProfileRequest.java#L10-L24)):
  - `fullName` (`String`, max 100 chars)
  - `bio` (`String`, max 1000 chars)
  - `skills` (`String`, max 500 chars)
  - `experienceYears` (`Integer`, min 0, max 70)
  - `profileAvatarUrl` (`String`, max 255 chars)
- **`InitializeProfileRequest`** ([InitializeProfileRequest.java:10-24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/shared/common-dto/src/main/java/com/freelancemarketplace/shared/dto/InitializeProfileRequest.java#L10-L24)):
  - `userId` (`Long`, required)
  - `role` (`Role`, required)
  - `fullName` (`String`)
- **`UserProfileResponse`** ([UserProfileResponse.java:12-29](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/dto/response/UserProfileResponse.java#L12-L29)):
  - `profileId` (`Long`), `userId` (`Long`), `fullName` (`String`), `bio` (`String`), `skills` (`String`), `experienceYears` (`Integer`), `profileAvatarUrl` (`String`), `role` (`Role`), `createdAt` (`LocalDateTime`), `updatedAt` (`LocalDateTime`)
- **`FreelancerProfileResponse`** ([FreelancerProfileResponse.java:10-20](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/dto/response/FreelancerProfileResponse.java#L10-L20)):
  - `userId` (`Long`), `fullName` (`String`), `bio` (`String`), `skills` (`String`), `experienceYears` (`Integer`), `profileAvatarUrl` (`String`)

---

## 4. Database Entities

The service manages the `user_profiles` table ([UserProfile.java:11-64](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/java/com/freelancemarketplace/userservice/entity/UserProfile.java#L11-L64)):

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `Long` | Primary Key, Auto-Increment | Internal profile identifier |
| `user_id` | `Long` | `NOT NULL`, `UNIQUE`, Indexed | Foreign credential ID matching `auth_users.id` |
| `full_name` | `String` (100) | Nullable | Full legal or display name |
| `bio` | `String` (1000) | Nullable | Freelancer or Client biography / description |
| `skills` | `String` (500) | Nullable | Comma-delimited skill keywords |
| `experienceYears` | `Integer` | `NOT NULL`, Default `0` | Number of years of professional experience |
| `profile_avatar_url`| `String` (255) | Nullable | Remote URL reference to avatar image |
| `role` | `Role` (30) | `NOT NULL`, `EnumType.STRING`, Indexed | User role (`ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN`) |
| `is_deleted` | `boolean` | `NOT NULL`, Default `false` | Soft-delete status flag |
| `created_at` | `LocalDateTime` | `NOT NULL`, Immutable | Creation timestamp |
| `updated_at` | `LocalDateTime` | `NOT NULL` | Last update timestamp |

---

## 5. Outbound Inter-Service Calls

The User Service is a leaf service and makes **zero outbound HTTP or OpenFeign calls**. It only receives inbound requests from the API Gateway and Auth Service.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/user-service/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L1-L33):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8082` | Embedded Tomcat listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L2) |
| `MYSQL_HOST` | `localhost` | MySQL hostname | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | `3306` | MySQL port | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_USER` | `freelance_user_db` | Dedicated database schema | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L8) |
| `MYSQL_USER` | `root` | MySQL username | [application.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | `manager` | MySQL password | [application.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L10) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L24) |

---

## 7. Limitations & Open Questions

1. **Direct Avatar File Uploads**:
   - The service does not support multipart file uploads (`MultipartFile`). Profile avatars must be uploaded to an external storage provider (e.g. Cloudinary/S3) and passed as a string URL.
2. **Missing Network Boundary on `/users/internal/init`**:
   - The endpoint `/users/internal/init` is intended for inter-service communication from `auth-service`, but is not restricted by network firewall rules or mTLS; it is protected at the API Gateway level only if the gateway excludes internal routes from public access.
