# Gig Service Specification

> **Service Path**: `microservices/gig-service/`  
> **Source Verification Root**: `microservices/gig-service`

---

## 1. Purpose

The **Gig Service** is responsible for marketplace service offerings (gigs) and service category taxonomy. It enables freelancers to create, update, and manage their gig listings, clients to discover gigs through keyword search and filtering (by category, price range, and sorting), and administrators to manage categories.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Gateway["API Gateway (:8080)"] -->|HTTP /gigs/**| GigController["GigController (:8083)"]
    Gateway -->|HTTP /categories/**| CatController["CategoryController (:8083)"]
    OrderSvc["Order Service (:8084)"] -->|OpenFeign: GET /gigs/{id}| GigController
    GigController --> GigService["GigServiceImpl"]
    CatController --> CatService["CategoryServiceImpl"]
    GigService --> GigRepo["GigRepository"]
    CatService --> CatRepo["CategoryRepository"]
    GigRepo --> MySQL[("freelance_gig_db")]
    CatRepo --> MySQL
```

---

## 3. Endpoints Specification

### 3.1 Gig Endpoints
Declared in [GigController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L20-L86):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/gigs` | `ROLE_FREELANCER` | Headers `X-User-Id`, `X-User-Role`, `CreateGigRequest` | `ApiResponse<GigResponse>` | [GigController.java:24-32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L24-L32) |
| `GET` | `/gigs/{id}` | Public | Path variable `id` (`Long`) | `ApiResponse<GigResponse>` | [GigController.java:34-38](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L34-L38) |
| `GET` | `/gigs` | Public | Params: `categoryId`, `minPrice`, `maxPrice`, `search`, `sortBy` | `ApiResponse<List<GigResponse>>` | [GigController.java:40-50](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L40-L50) |
| `GET` | `/gigs/freelancer/{freelancerId}` | Public | Path variable `freelancerId` (`Long`) | `ApiResponse<List<GigResponse>>` | [GigController.java:52-56](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L52-L56) |
| `GET` | `/gigs/my` | `ROLE_FREELANCER` | Headers `X-User-Id`, `X-User-Role` | `ApiResponse<List<GigResponse>>` | [GigController.java:58-65](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L58-L65) |
| `PUT` | `/gigs/{id}` | `ROLE_FREELANCER` (Owner) | Headers `X-User-Id`, `X-User-Role`, `UpdateGigRequest` | `ApiResponse<GigResponse>` | [GigController.java:67-76](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L67-L76) |
| `DELETE` | `/gigs/{id}` | `ROLE_FREELANCER` (Owner) or `ROLE_ADMIN` | Headers `X-User-Id`, `X-User-Role` | `ApiResponse<Void>` | [GigController.java:78-86](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L78-L86) |

### 3.2 Category Endpoints
Declared in [CategoryController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java#L19-L62):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/categories` | Public | None | `ApiResponse<List<CategoryResponse>>` | [CategoryController.java:23-27](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java#L23-L27) |
| `GET` | `/categories/{id}` | Public | Path variable `id` (`Long`) | `ApiResponse<CategoryResponse>` | [CategoryController.java:29-33](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java#L29-L33) |
| `POST` | `/categories` | `ROLE_ADMIN` | Header `X-User-Role`, `CreateCategoryRequest` | `ApiResponse<CategoryResponse>` | [CategoryController.java:35-42](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java#L35-L42) |
| `PUT` | `/categories/{id}` | `ROLE_ADMIN` | Header `X-User-Role`, `UpdateCategoryRequest` | `ApiResponse<CategoryResponse>` | [CategoryController.java:44-52](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java#L44-L52) |
| `DELETE` | `/categories/{id}` | `ROLE_ADMIN` | Header `X-User-Role`, Path variable `id` | `ApiResponse<Void>` | [CategoryController.java:54-61](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/CategoryController.java#L54-L61) |

---

## 4. Database Entities

### 4.1 `Gig` (`gigs` table, [Gig.java:11-80](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/entity/Gig.java#L11-L80))
- `id` (`Long`, Primary Key, auto-increment)
- `freelancer_id` (`Long`, `NOT NULL`, indexed): Owner freelancer ID
- `title` (`String`, max 150 chars, `NOT NULL`)
- `description` (`TEXT`, `NOT NULL`)
- `price` (`BigDecimal`, precision 10, scale 2, `NOT NULL`)
- `delivery_days` (`Integer`, `NOT NULL`)
- `thumbnail_url` (`String`, max 255 chars, nullable)
- `category` (`Category`, `@ManyToOne(fetch = FetchType.EAGER)`, `category_id`, `NOT NULL`)
- `is_active` (`boolean`, default `true`)
- `is_deleted` (`boolean`, default `false` for soft delete)
- `total_orders` (`Integer`, default `0`)
- `average_rating` (`Double`, default `0.0`)
- `total_reviews` (`Integer`, default `0`)
- `created_at` / `updated_at` (`LocalDateTime`)

### 4.2 `Category` (`categories` table, [Category.java:10-41](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/entity/Category.java#L10-L41))
- `id` (`Long`, Primary Key, auto-increment)
- `category_name` (`String`, max 50 chars, `NOT NULL`, `UNIQUE`)
- `description` (`String`, max 500 chars, nullable)
- `is_active` (`boolean`, default `true`)
- `created_at` / `updated_at` (`LocalDateTime`)

---

## 5. Outbound Inter-Service Calls

The Gig Service has **zero outbound calls**. It is called by:
- **API Gateway**: For client and freelancer traffic.
- **Order Service**: Via `GigClient` (`GET /gigs/{id}`) to validate price snapshots and freelancer ownership during order creation.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/gig-service/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L1-L33):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8083` | Embedded Tomcat listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L2) |
| `MYSQL_HOST` | `localhost` | MySQL hostname | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | `3306` | MySQL port | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_GIG` | `freelance_gig_db` | Dedicated database schema | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L8) |
| `MYSQL_USER` | `root` | MySQL username | [application.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | `manager` | MySQL password | [application.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L10) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L24) |

---

## 7. Limitations & Open Questions

1. **Review Counter Synchronization**:
   - `Gig` contains `total_reviews` and `average_rating`, but no inter-service event or OpenFeign endpoint currently updates these fields when reviews are posted in `review-service`.
2. **Cloudinary Integration**:
   - Despite claims in older blueprints, the service only accepts and returns raw URL strings; it has no integrated Cloudinary SDK.
