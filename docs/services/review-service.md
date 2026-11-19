# Review Service Specification

> **Service Path**: `microservices/review-service/`  
> **Source Verification Root**: `microservices/review-service`

---

## 1. Purpose

The **Review Service** manages platform feedback and ratings. It enforces the business invariant that strictly one review can be submitted per completed order by the client who placed it. It provides review retrieval endpoints segmented by gig, freelancer, and client, as well as administrative moderation.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Gateway["API Gateway (:8080)"] -->|HTTP /reviews/**| Controller["ReviewController (:8086)"]
    Controller --> Service["ReviewServiceImpl"]
    Service --> Repo["ReviewRepository"]
    Repo --> MySQL[("freelance_review_db")]
    Service -->|OpenFeign: GET /orders/{id}| OrderClient["OrderClient -> ORDER-SERVICE"]
```

---

## 3. Endpoints Specification

All endpoints are declared in [ReviewController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L16-L65):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/reviews` | `ROLE_CLIENT` | Headers `X-User-Id`, `X-User-Role`, `CreateReviewRequest` | `ApiResponse<ReviewResponse>` | [ReviewController.java:22-30](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L22-L30) |
| `GET` | `/reviews/{id}` | Public | Path variable `id` (`Long`) | `ApiResponse<ReviewResponse>` | [ReviewController.java:32-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L32-L36) |
| `GET` | `/reviews/gig/{gigId}` | Public | Path variable `gigId` (`Long`) | `ApiResponse<List<ReviewResponse>>` | [ReviewController.java:38-42](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L38-L42) |
| `GET` | `/reviews/freelancer/{freelancerId}` | Public | Path variable `freelancerId` (`Long`) | `ApiResponse<List<ReviewResponse>>` | [ReviewController.java:44-48](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L44-L48) |
| `GET` | `/reviews/client/{clientId}` | Public | Path variable `clientId` (`Long`) | `ApiResponse<List<ReviewResponse>>` | [ReviewController.java:50-54](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L50-L54) |
| `DELETE` | `/reviews/{id}` | Client (Owner) or `ROLE_ADMIN` | Headers `X-User-Id`, `X-User-Role`, Path variable `id` | `ApiResponse<Void>` | [ReviewController.java:56-64](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L56-L64) |

### Request and Response Models
- **`CreateReviewRequest`** ([CreateReviewRequest.java:10-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/dto/request/CreateReviewRequest.java#L10-L21)):
  - `orderId` (`Long`, required)
  - `rating` (`Integer`, min 1, max 5, required)
  - `comment` (`String`, max 1000 chars, optional)
- **`ReviewResponse`** ([ReviewResponse.java:12-25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/dto/response/ReviewResponse.java#L12-L25)):
  - `id` (`Long`), `orderId` (`Long`), `clientId` (`Long`), `freelancerId` (`Long`), `gigId` (`Long`), `rating` (`Integer`), `comment` (`String`), `createdAt` (`LocalDateTime`), `updatedAt` (`LocalDateTime`)

---

## 4. Database Entities

The service manages the `reviews` table ([Review.java:10-57](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/entity/Review.java#L10-L57)):

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `review_id` | `Long` | Primary Key, Auto-Increment | Internal review identifier |
| `order_id` | `Long` | `NOT NULL`, `UNIQUE`, Indexed | Enforces strictly 1 review per completed order |
| `client_id` | `Long` | `NOT NULL`, Indexed | User ID of the reviewer |
| `freelancer_id` | `Long` | `NOT NULL`, Indexed | User ID of the reviewed freelancer |
| `gig_id` | `Long` | `NOT NULL`, Indexed | Reviewed service gig ID |
| `rating` | `Integer` | `NOT NULL` | Star rating between 1 and 5 |
| `comment` | `TEXT` | Nullable | Client feedback text |
| `created_at` | `LocalDateTime` | `NOT NULL`, Immutable | Submission timestamp |
| `updated_at` | `LocalDateTime` | `NOT NULL` | Last update timestamp |

---

## 5. Outbound Inter-Service Calls

The Review Service validates review eligibility using OpenFeign:

- **Client**: `OrderClient` ([OrderClient.java:12-19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/client/OrderClient.java#L12-L19))
- **Target**: `ORDER-SERVICE` `GET /orders/{id}`
- **Purpose**: Verifies that the order exists, is in `COMPLETED` status, and belongs to the calling client (`authenticatedUserId == order.clientId`) ([ReviewServiceImpl.java:39-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/service/impl/ReviewServiceImpl.java#L39-L49)).
- **Failure Behavior**: Throws `BadRequestException` if status is not `COMPLETED`, `ForbiddenException` if calling user is not order client, or `ApiException(SERVICE_UNAVAILABLE)` if Order Service is down.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/review-service/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L1-L33):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8086` | Embedded Tomcat listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L2) |
| `MYSQL_HOST` | `localhost` | MySQL hostname | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | `3306` | MySQL port | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_REVIEW` | `freelance_review_db` | Dedicated database schema | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L8) |
| `MYSQL_USER` | `root` | MySQL username | [application.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | `manager` | MySQL password | [application.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L10) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L24) |

---

## 7. Limitations & Open Questions

1. **Gig Rating Propagation**:
   - Submitting a review does not automatically recalculate or propagate `average_rating` or `total_reviews` to `gig-service`.
2. **Missing Notification Trigger**:
   - The reviewed freelancer is not notified when a review is submitted because no notification Feign client exists in `ReviewServiceImpl.java`.
