# Order Service Specification

> **Service Path**: `microservices/order-service/`  
> **Source Verification Root**: `microservices/order-service`

---

## 1. Purpose

The **Order Service** manages the lifecycle of digital service purchases. It coordinates price snapshots from the Gig Service, enforces state transitions (`PENDING` $\to$ `ACCEPTED` $\to$ `IN_PROGRESS` $\to$ `COMPLETED` or `CANCELLED`), and orchestrates financial escrow operations (locking, releasing, and refunding) with the Wallet Service.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Gateway["API Gateway (:8080)"] -->|HTTP /orders/**| Controller["OrderController (:8084)"]
    ReviewSvc["Review Service (:8086)"] -->|OpenFeign: GET /orders/{id}| Controller
    Controller --> Service["OrderServiceImpl"]
    Service --> Repo["OrderRepository"]
    Repo --> MySQL[("freelance_order_db")]
    Service -->|OpenFeign: GET /gigs/{id}| GigClient["GigClient -> GIG-SERVICE"]
    Service -->|OpenFeign: POST /wallet/escrow/*| WalletClient["WalletClient -> WALLET-SERVICE"]
```

---

## 3. Endpoints Specification

All endpoints are declared in [OrderController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L16-L99):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/orders` | `ROLE_CLIENT` | Headers `X-User-Id`, `X-User-Role`, `CreateOrderRequest` | `ApiResponse<OrderResponse>` | [OrderController.java:22-30](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L22-L30) |
| `GET` | `/orders/{id}` | Client (Owner), Freelancer (Assigned), or Admin | Headers `X-User-Id`, `X-User-Role`, Path `id` | `ApiResponse<OrderResponse>` | [OrderController.java:32-40](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L32-L40) |
| `GET` | `/orders` | Authenticated User | Headers `X-User-Id`, `X-User-Role` | `ApiResponse<List<OrderResponse>>` | [OrderController.java:42-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L42-L49) |
| `GET` | `/orders/my` | Authenticated User | Headers `X-User-Id`, `X-User-Role` | `ApiResponse<List<OrderResponse>>` | [OrderController.java:51-58](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L51-L58) |
| `PATCH`, `PUT` | `/orders/{id}/accept` | `ROLE_FREELANCER` (Assigned) | Headers `X-User-Id`, `X-User-Role`, Path `id` | `ApiResponse<OrderResponse>` | [OrderController.java:60-68](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L60-L68) |
| `PATCH`, `PUT` | `/orders/{id}/start` | `ROLE_FREELANCER` (Assigned) | Headers `X-User-Id`, `X-User-Role`, Path `id` | `ApiResponse<OrderResponse>` | [OrderController.java:70-78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L70-L78) |
| `PATCH`, `PUT` | `/orders/{id}/complete` | `ROLE_FREELANCER` (Assigned) | Headers `X-User-Id`, `X-User-Role`, Path `id` | `ApiResponse<OrderResponse>` | [OrderController.java:80-88](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L80-L88) |
| `PATCH`, `PUT`, `DELETE` | `/orders/{id}/cancel` | Client, Freelancer, or Admin | Headers `X-User-Id`, `X-User-Role`, Path `id` | `ApiResponse<OrderResponse>` | [OrderController.java:90-98](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L90-L98) |
| `PATCH`, `PUT`, `DELETE` | `/orders/{id}/reject` | Client, Freelancer, or Admin | Headers `X-User-Id`, `X-User-Role`, Path `id` | `ApiResponse<OrderResponse>` | [OrderController.java:90-98](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L90-L98) |

### Request and Response Models
- **`CreateOrderRequest`** ([CreateOrderRequest.java:10-18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/dto/request/CreateOrderRequest.java#L10-L18)):
  - `gigId` (`Long`, required)
  - `requirements` (`String`, max 2000 chars, required)
- **`OrderResponse`** ([OrderResponse.java:12-26](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/dto/response/OrderResponse.java#L12-L26)):
  - `id` (`Long`), `clientId` (`Long`), `freelancerId` (`Long`), `gigId` (`Long`), `agreedPrice` (`BigDecimal`), `requirements` (`String`), `status` (`OrderStatus`), `createdAt` (`LocalDateTime`), `updatedAt` (`LocalDateTime`)

---

## 4. Database Entities

The service manages the `orders` table ([Order.java:11-59](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/entity/Order.java#L11-L59)):

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `order_id` | `Long` | Primary Key, Auto-Increment | Internal order identifier |
| `client_id` | `Long` | `NOT NULL`, Indexed | User ID of the buyer |
| `freelancer_id` | `Long` | `NOT NULL`, Indexed | User ID of the seller / gig creator |
| `gig_id` | `Long` | `NOT NULL`, Indexed | Ordered gig identifier |
| `agreed_price` | `BigDecimal` | `NOT NULL`, precision 10, scale 2 | Immutable price snapshot locked at purchase time |
| `requirements` | `TEXT` | Nullable | Order execution instructions submitted by client |
| `status` | `OrderStatus` (30) | `NOT NULL`, `EnumType.STRING`, Indexed | Workflow status (`PENDING`, `ACCEPTED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`) |
| `created_at` | `LocalDateTime` | `NOT NULL`, Immutable | Order placement timestamp |
| `updated_at` | `LocalDateTime` | `NOT NULL` | Last state transition timestamp |

---

## 5. Outbound Inter-Service Calls

The Order Service orchestrates critical inter-service transactions using OpenFeign:

1. **Gig Service Integration**:
   - **Client**: `GigClient` ([GigClient.java:13-16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/client/GigClient.java#L13-L16))
   - **Target**: `GIG-SERVICE` `GET /gigs/{id}`
   - **Purpose**: Retrieves gig price and verifies that the gig is active and not owned by the requesting client ([OrderServiceImpl.java:40-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L40-L49)).
2. **Wallet Service Integration**:
   - **Client**: `WalletClient` ([WalletClient.java:15-25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/client/WalletClient.java#L15-L25))
   - **Calls**:
     - `POST /wallet/escrow/lock`: Locks client funds upon order placement ([OrderServiceImpl.java:65-77](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L65-L77)).
     - `POST /wallet/escrow/release`: Releases held escrow to freelancer on order completion ([OrderServiceImpl.java:183-192](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L183-L192)).
     - `POST /wallet/escrow/refund`: Refunds held escrow back to client upon cancellation ([OrderServiceImpl.java:220-229](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/service/impl/OrderServiceImpl.java#L220-L229)).

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/order-service/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L1-L33):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8084` | Embedded Tomcat listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L2) |
| `MYSQL_HOST` | `localhost` | MySQL hostname | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | `3306` | MySQL port | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_ORDER` | `freelance_order_db` | Dedicated database schema | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L8) |
| `MYSQL_USER` | `root` | MySQL username | [application.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | `manager` | MySQL password | [application.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L10) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L24) |

---

## 7. Limitations & Open Questions

1. **No `/orders/{id}/status` Generic Endpoint**:
   - Older documentation and root README mention `PATCH /orders/{id}/status`. The code instead requires specific action endpoints (`/accept`, `/start`, `/complete`, `/cancel`, `/reject`).
2. **Missing Notification Trigger**:
   - Order lifecycle events (placement, acceptance, completion) do not notify users because no notification Feign client exists in the service.
