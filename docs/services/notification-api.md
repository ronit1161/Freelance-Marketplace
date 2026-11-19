# Notification API Specification

> **Service Path**: `microservices/notification-api/`  
> **Source Verification Root**: `microservices/notification-api`

---

## 1. Purpose

The **Notification API** is a high-performance C# / .NET 8 Web API responsible for in-memory notification management across the marketplace. It allows services or clients to dispatch notifications, query notifications by user ID, mark notifications as read, and delete notifications.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Client["Client / Postman (:8088)"] -->|HTTP /api/notifications/**| Controller["NotificationsController"]
    Controller --> Store[("ConcurrentDictionary<long, Notification>")]
```

---

## 3. Endpoints Specification

All endpoints are declared in [NotificationsController.cs](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L7-L115) and [Program.cs](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Program.cs#L21):

| Method | Path | Role Required | Request Body / Parameters | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | None | `{"Status": "UP", "Service": "notification-api"}` | [Program.cs:21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Program.cs#L21) |
| `GET` | `/api/notifications/{userId}` | Authenticated / Public | Path `userId` (`long`) | `List<Notification>` | [NotificationsController.cs:26-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L26-L36) |
| `POST` | `/api/notifications` | Authenticated / Public | `CreateNotificationDto` (JSON) | `Notification` (201 Created) | [NotificationsController.cs:41-70](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L41-L70) |
| `PUT` | `/api/notifications/{id}/read`| Authenticated / Public | Path `id` (`long`) | `Notification` | [NotificationsController.cs:75-89](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L75-L89) |
| `GET` | `/api/notifications` | Admin / Debug | None | `List<Notification>` | [NotificationsController.cs:94-99](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L94-L99) |
| `DELETE` | `/api/notifications/{id}` | Admin / User | Path `id` (`long`) | `204 NoContent` or `404 NotFound` | [NotificationsController.cs:104-114](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L104-L114) |

### Request and Response Models
- **`CreateNotificationDto`** ([CreateNotificationDto.cs:5-20](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Models/CreateNotificationDto.cs#L5-L20)):
  - `UserId` (`long`, required)
  - `Title` (`string`, max 100 chars, required)
  - `Message` (`string`, max 500 chars, required)
  - `Type` (`string`, defaults to `"SYSTEM"`)
- **`Notification`** ([Notification.cs:3-15](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Models/Notification.cs#L3-L15)):
  - `Id` (`long`)
  - `UserId` (`long`)
  - `Title` (`string`)
  - `Message` (`string`)
  - `Type` (`string`, e.g. `ORDER`, `PAYMENT`, `SYSTEM`)
  - `IsRead` (`bool`, default `false`)
  - `CreatedAt` (`DateTime`, UTC)

---

## 4. In-Memory Storage & Data Structure

The service stores state inside a thread-safe in-memory structure:
- **Storage**: `private static readonly ConcurrentDictionary<long, Notification> _notifications = new();` ([NotificationsController.cs:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L12)).
- **ID Sequence**: `private static long _nextId = 1;` protected by `lock (_lock)` ([lines 13-14, 50-53](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/Controllers/NotificationsController.cs#L13-L14)).
- **Persistence**: Non-persistent. Restarting the process resets the notification store to empty.

---

## 5. Outbound Inter-Service Calls

The Notification API has **zero outbound calls**. It operates independently as a notification ingestion and query sink.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/notification-api/appsettings.json](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/appsettings.json#L1-L16):

| Setting | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `Kestrel.Endpoints.Http.Url` | `http://0.0.0.0:8088` | Kestrel listening host and port | [appsettings.json:12](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/appsettings.json#L12) |
| `Logging.LogLevel.Default` | `Information` | Default log level | [appsettings.json:4](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/appsettings.json#L4) |

---

## 7. Limitations & Open Questions

1. **No Eureka Registration**:
   - The service does not register with the Netflix Eureka Discovery Server (`discovery-server`). As a result, the Gateway route `lb://NOTIFICATION-SERVICE` cannot dynamically resolve instances of this service.
2. **Path Prefix Discrepancy with API Gateway**:
   - The controller sets `[Route("api/[controller]")]` creating routes under `/api/notifications/**`. However, the API Gateway predicates look for `/notifications/**` and the frontend requests `/notifications`.
3. **Ephemeral In-Memory Storage**:
   - All notifications are stored in a static `ConcurrentDictionary`. All notifications are lost upon process restart or container termination.
4. **Duplicate Directory with `notification-service`**:
   - The repo contains both `microservices/notification-service` (port `8087`, skeleton only) and `microservices/notification-api` (port `8088`, functional API). The relationship between the two requires architectural consolidation.
