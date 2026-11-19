# Frontend Architecture & API Service Specification

> **Document Status**: Complete & Code-Verified  
> **Target Path**: `docs/frontend.md`  
> **Source Verification Root**: `frontend/src/`

---

## 1. Executive Summary

The **Frontend** application is a modern Single Page Application (SPA) built using **React 18.3.1**, **Vite 8.0.12**, **Tailwind CSS 3.4.4**, and **React Router DOM 7.11.0** ([frontend/package.json:15-32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/package.json#L15-L32)).

It interfaces with the backend microservices exclusively via the **Spring Cloud API Gateway** running at `http://localhost:8080` (or `VITE_API_BASE_URL`). It provides dedicated, role-protected consoles for **Clients**, **Freelancers**, and **Platform Administrators**, along with a public marketplace and an AI-powered gig generation workflow.

```mermaid
graph TD
    User["Web Browser"] --> App["React App (routes.jsx)"]
    App --> AuthCtx["AuthContext (auth_user, jwt_token)"]
    App --> ProtRoute["ProtectedRoute"]
    ProtRoute --> Consoles["Client / Freelancer / Admin Pages"]
    Consoles --> ServiceLayer["API Service Layer (services/*.js)"]
    ServiceLayer --> AxiosClient["apiClient (Axios Interceptors)"]
    AxiosClient -->|HTTP Authorization: Bearer <token>| Gateway["API Gateway (:8080)"]
```

---

## 2. Route Hierarchy from `routes.jsx`

All application routes are defined in [frontend/src/app/routes.jsx#L40-L86](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L40-L86):

| Route Path | Component | Access / Protection | Purpose | Citation |
| :--- | :--- | :--- | :--- | :--- |
| `/login` | `LoginPage` | Public | User authentication | [routes.jsx:41](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L41) |
| `/signup` / `/register` | `RegisterPage` | Public | Client & Freelancer registration | [routes.jsx:42, 44](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L42) |
| `/terms` | `Terms` | Public | Platform terms of service | [routes.jsx:43](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L43) |
| `/` | `HomePage` | Public | Platform landing page | [routes.jsx:47](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L47) |
| `/gigs` | `GigMarketplacePage` | Public | Marketplace catalog with filtering | [routes.jsx:50](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L50) |
| `/gigs/:id` | `GigDetailsPage` | Public | Individual gig overview & order modal | [routes.jsx:51](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L51) |
| **`/freelancer`** | `FreelancerDashboard` | Protected (`FREELANCER`) | Freelancer overview, recent orders | [routes.jsx:54-55](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L54-L55) |
| `/freelancer/gigs` | `MyGigsPage` | Protected (`FREELANCER`) | Freelancer active gig management | [routes.jsx:56](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L56) |
| `/freelancer/my-gigs` | `MyGigsPage` | Protected (`FREELANCER`) | Alias for active gig management | [routes.jsx:57](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L57) |
| `/freelancer/orders` | `FreelancerOrdersPage`| Protected (`FREELANCER`) | Order acceptance, start, complete | [routes.jsx:58](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L58) |
| `/freelancer/reviews`| `FreelancerReviewsPage`| Protected (`FREELANCER`)| Received client ratings & reviews | [routes.jsx:59](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L59) |
| `/freelancer/wallet` | `FreelancerWalletPage`| Protected (`FREELANCER`) | Balance & transaction ledger | [routes.jsx:60](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L60) |
| `/freelancer/create-gig`| `CreateGig` | Protected (`FREELANCER`) | Manual & GenAI gig creation form | [routes.jsx:61](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L61) |
| `/freelancer/edit-profile`| `EditProfile` | Protected (`FREELANCER`) | Bio, skills, experience editor | [routes.jsx:62](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L62) |
| `/freelancer/profile`| `FreelancerProfile` | Protected (`FREELANCER`) | Public profile preview | [routes.jsx:63](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L63) |
| **`/client`** | `ClientDashboard` | Protected (`CLIENT`) | Client overview, project metrics | [routes.jsx:67-68](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L67-L68) |
| `/client/wallet` | `WalletPage` | Protected (`CLIENT`) | Balance check, deposit top-up modal | [routes.jsx:69](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L69) |
| `/client/profile` | `ClientProfile` | Protected (`CLIENT`) | Client profile & bio view | [routes.jsx:70](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L70) |
| `/client/orders` | `OrdersPage` | Protected (`CLIENT`) | Order tracking & review modal | [routes.jsx:71](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L71) |
| `/client/projects`| `OrdersPage` | Protected (`CLIENT`) | Alias for client order tracking | [routes.jsx:72](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L72) |
| **`/admin`** | `Dashboard` | Protected (`ADMIN`) | Platform metrics & user moderation | [routes.jsx:76-77](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L76-L77) |
| `/admin/categories` | `CategoryManagementPage`| Protected (`ADMIN`)| Category CRUD management | [routes.jsx:78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L78) |
| `/admin/gigs` | `AdminGigManagementPage`| Protected (`ADMIN`)| Global gig list & deletion | [routes.jsx:79](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L79) |
| `/admin/orders` | `AdminOrderManagementPage`| Protected (`ADMIN`)| Global orders & admin cancellation | [routes.jsx:80](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L80) |
| `/admin/profile` | `AdminProfilePage` | Protected (`ADMIN`) | Admin profile view | [routes.jsx:81](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L81) |
| `*` | `NotFoundPage` | Public (Catch-all) | 404 Error page | [routes.jsx:85](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/app/routes.jsx#L85) |

---

## 3. Auth & Session Handling Architecture

User authentication state is orchestrated by [AuthContext.jsx](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/context/AuthContext.jsx#L1-L167) and guarded by [ProtectedRoute.jsx](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/components/auth/ProtectedRoute.jsx#L1-L35).

### 3.1 Local Storage Keys
- **`SESSION_TOKEN_KEY`** (`"jwt_token"`): Stores the raw JWT string issued by the Auth Service ([AuthContext.jsx:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/context/AuthContext.jsx#L8)).
- **`SESSION_USER_KEY`** (`"auth_user"`): Stores the normalized user JSON object ([AuthContext.jsx:7](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/context/AuthContext.jsx#L7)).

### 3.2 User Profile Normalization
The `normalizeUser` helper ([AuthContext.jsx:10-35](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/context/AuthContext.jsx#L10-L35)) unifies property naming across both monolith and microservice responses:
- Maps `userId || id || profileId` to `id` and `userId`.
- Strips the `ROLE_` prefix from authorities (`ROLE_CLIENT` $\to$ `CLIENT`).
- Normalizes `experienceYears || experience`, `bio || bioData`, and `profileAvatarUrl || profileAvatarURL`.

### 3.3 Session Re-Validation on Startup
When a token is found in `localStorage` on initial mount, `AuthContext` executes a two-tiered profile refresh ([AuthContext.jsx:52-82](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/context/AuthContext.jsx#L52-L82)):
1. Calls `GET /users/profile` on the User Service to retrieve full bio, skills, and avatar metadata.
2. If `GET /users/profile` fails, it falls back to `GET /auth/me` on the Auth Service to recover core identity credentials.

### 3.4 Route Protection (`ProtectedRoute.jsx`)
[ProtectedRoute.jsx](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/components/auth/ProtectedRoute.jsx#L4-L35) performs two security checks:
1. **Authentication Check**: If `!isAuthenticated || !token || !user`, redirects immediately to `/login` ([line 9-11](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/components/auth/ProtectedRoute.jsx#L9-L11)).
2. **Role Authorization Check**: If `allowedRoles` does not include `user.role`, the user is redirected to their own role console ([lines 20-31](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/components/auth/ProtectedRoute.jsx#L20-L31)):
   - `CLIENT` $\to$ `/client`
   - `FREELANCER` $\to$ `/freelancer`
   - `ADMIN` $\to$ `/admin`

### 3.5 Centralized Axios Interceptors (`apiClient.js`)
Configured in [frontend/src/services/apiClient.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/apiClient.js#L3-L35):
- **Base URL**: `import.meta.env.VITE_API_BASE_URL || "http://localhost:8080"` ([line 4](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/apiClient.js#L4)).
- **Request Interceptor**: Reads `jwt_token` from `localStorage` and injects `Authorization: Bearer <token>` into outgoing request headers ([lines 10-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/apiClient.js#L10-L21)).
- **Response Interceptor**: Intercepts HTTP `401 Unauthorized` responses, removes `jwt_token` and `auth_user` from `localStorage`, and forces a redirect to `/login` if not already on an auth page ([lines 23-35](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/apiClient.js#L23-L35)).

---

## 4. API Service Layer Breakdown

The frontend isolates all backend network operations into dedicated service modules in `frontend/src/services/`:

### 4.1 `authApi.js` ([frontend/src/services/authApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/authApi.js))
- `loginUser(credentials)`: `POST /auth/login` (body: `{ identifier, password }`)
- `registerUser(payload)`: `POST /auth/register` (body: `{ username, email, password, role }`)
- `getCurrentUser()`: `GET /auth/me`

### 4.2 `userApi.js` ([frontend/src/services/userApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/userApi.js))
- `getUserProfile(id)`: `GET /users/profile/{id}`
- `getCurrentUserProfile()`: `GET /users/profile`
- `updateUserProfile(payload)`: `PUT /users/profile` (body: `{ fullName, bio, skills, experienceYears, profileAvatarUrl }`)
- `getFreelancers(params)`: `GET /users/freelancers` (params: `{ skill, minExperience }`)
- `getAllUsers()`: `GET /auth/admin/users` (Admin user table)
- `toggleBlockUser(id)`: `PATCH /auth/admin/users/{id}/toggle-block` (Admin user moderation)

### 4.3 `gigApi.js` ([frontend/src/services/gigApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/gigApi.js))
- `getAllActiveGigs(params)`: `GET /gigs` (params: `{ categoryId, minPrice, maxPrice, search, sortBy }`)
- `getGigById(id)`: `GET /gigs/{id}`
- `getMyGigs()`: `GET /gigs/my` (Freelancer's own gigs)
- `getGigsByFreelancerId(freelancerId)`: `GET /gigs/freelancer/{freelancerId}`
- `createGig(payload)`: `POST /gigs` (body: `{ title, description, price, deliveryDays, categoryId, thumbnailUrl }`)
- `updateGig(id, payload)`: `PUT /gigs/{id}`
- `deleteGig(id)`: `DELETE /gigs/{id}` (Soft delete)

### 4.4 `categoryApi.js` ([frontend/src/services/categoryApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/categoryApi.js))
- `getAllCategories()`: `GET /categories`
- `getCategoryById(id)`: `GET /categories/{id}`
- `createCategory(category)`: `POST /categories` (body: `{ name, description }`)
- `updateCategory(id, category)`: `PUT /categories/{id}`
- `deleteCategory(id)`: `DELETE /categories/{id}`

### 4.5 `orderApi.js` ([frontend/src/services/orderApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/orderApi.js))
- `createOrder({ gigId, requirements })`: `POST /orders`
- `getOrderById(orderId)`: `GET /orders/{orderId}`
- `acceptOrder(orderId)`: `PATCH /orders/{orderId}/accept`
- `startOrder(orderId)`: `PATCH /orders/{orderId}/start`
- `completeOrder(orderId)`: `PATCH /orders/{orderId}/complete`
- `cancelOrder(orderId)`: `PATCH /orders/{orderId}/cancel`
- `getClientOrders()`: `GET /orders` (Uses `X-User-Role=ROLE_CLIENT` to filter buyer orders)
- `getFreelancerOrders()`: `GET /orders` (Uses `X-User-Role=ROLE_FREELANCER` to filter seller orders)
- `getAllOrders()`: `GET /orders` (Uses `X-User-Role=ROLE_ADMIN` for platform-wide view)

### 4.6 `walletapi.js` ([frontend/src/services/walletapi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/walletapi.js))
- `getWalletBalance(userId)`: `GET /wallet` or `GET /wallet/{userId}`
- `depositFunds(amount)`: `POST /wallet/deposit` (body: `{ amount }`)
- `getWalletTransactions()`: `GET /wallet/transactions`

### 4.7 `reviewApi.js` ([frontend/src/services/reviewApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/reviewApi.js))
- `createReview({ orderId, rating, comment })`: `POST /reviews`
- `getReviewsByFreelancer(freelancerId)`: `GET /reviews/freelancer/{freelancerId}`
- `getReviewsByGig(gigId)`: `GET /reviews/gig/{gigId}`
- `getReviewsByClient(clientId)`: `GET /reviews/client/{clientId}`
- `getAllReviews()`: `GET /reviews`
- `deleteReview(reviewId)`: `DELETE /reviews/{reviewId}`

### 4.8 `aiApi.js` ([frontend/src/services/aiApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/aiApi.js))
- `generateAIGig(prompt)`: `POST /api/v1/ai/generate` (body: `{ prompt }`, returns structured `{ title, description, price, deliveryDays, category }`)

### 4.9 `notificationApi.js` ([frontend/src/services/notificationApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/notificationApi.js))
- `getMyNotifications()`: `GET /notifications`
- `markNotificationAsRead(notificationId)`: `PUT /notifications/{notificationId}/read`

### 4.10 `adminApi.js` ([frontend/src/services/adminApi.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/adminApi.js))
- `getDashboardStats()`: Aggregates client-side counts across `getAllCategories()`, `getAllActiveGigs()`, `getAllOrders()`, and `getAllUsers()`.
- `deleteGigByAdmin(gigId)`: `DELETE /gigs/{gigId}`
- `cancelOrderByAdmin(orderId)`: `PATCH /orders/{orderId}/cancel`
- `getAllReviewsAdmin()`: `GET /reviews`
- `deleteReviewAdmin(reviewId)`: `DELETE /reviews/{reviewId}`
- `getAllWalletTransactionsAdmin()`: `GET /wallet/transactions`

---

## 5. Page-to-Endpoint Mapping Matrix

| Page Component | Route Path | Access | Service Functions Invoked | Backend HTTP Endpoints Called |
| :--- | :--- | :--- | :--- | :--- |
| **`LoginPage`** | `/login` | Public | `loginUser` | `POST /auth/login` |
| **`RegisterPage`** | `/signup`, `/register` | Public | `registerUser` | `POST /auth/register` |
| **`HomePage`** | `/` | Public | `getAllActiveGigs`, `getAllCategories`, `getFreelancers` | `GET /gigs`, `GET /categories`, `GET /users/freelancers` |
| **`GigMarketplacePage`** | `/gigs` | Public | `getAllActiveGigs`, `getAllCategories` | `GET /gigs`, `GET /categories` |
| **`GigDetailsPage`** | `/gigs/:id` | Public | `getGigById`, `getReviewsByGig`, `createOrder` | `GET /gigs/:id`, `GET /reviews/gig/:gigId`, `POST /orders` |
| **`CreateGigPage`** | `/freelancer/create-gig` | Freelancer | `generateAIGig`, `createGig`, `getAllCategories` | `POST /api/v1/ai/generate`, `POST /gigs`, `GET /categories` |
| **`MyGigsPage`** | `/freelancer/gigs` | Freelancer | `getMyGigs`, `deleteGig`, `updateGig` | `GET /gigs/my`, `DELETE /gigs/:id`, `PUT /gigs/:id` |
| **`FreelancerDashboardPage`** | `/freelancer` | Freelancer | `getMyGigs`, `getFreelancerOrders`, `getWalletBalance` | `GET /gigs/my`, `GET /orders`, `GET /wallet` |
| **`FreelancerOrdersPage`** | `/freelancer/orders` | Freelancer | `getFreelancerOrders`, `acceptOrder`, `startOrder`, `completeOrder`, `cancelOrder` | `GET /orders`, `PATCH /orders/:id/accept`, `PATCH /orders/:id/start`, `PATCH /orders/:id/complete`, `PATCH /orders/:id/cancel` |
| **`FreelancerReviewsPage`** | `/freelancer/reviews` | Freelancer | `getReviewsByFreelancer` | `GET /reviews/freelancer/:id` |
| **`FreelancerWalletPage`** | `/freelancer/wallet` | Freelancer | `getWalletBalance`, `getWalletTransactions` | `GET /wallet`, `GET /wallet/transactions` |
| **`FreelancerProfilePage`** | `/freelancer/profile` | Freelancer | `getCurrentUserProfile`, `getMyGigs`, `getReviewsByFreelancer` | `GET /users/profile`, `GET /gigs/my`, `GET /reviews/freelancer/:id` |
| **`EditProfilePage`** | `/freelancer/edit-profile`| Freelancer | `getCurrentUserProfile`, `updateUserProfile` | `GET /users/profile`, `PUT /users/profile` |
| **`ClientDashboard`** | `/client` | Client | `getClientOrders`, `getWalletBalance`, `getAllActiveGigs` | `GET /orders`, `GET /wallet`, `GET /gigs` |
| **`OrdersPage` (Client)** | `/client/orders` | Client | `getClientOrders`, `cancelOrder`, `createReview` | `GET /orders`, `PATCH /orders/:id/cancel`, `POST /reviews` |
| **`WalletPage` (Client)** | `/client/wallet` | Client | `getWalletBalance`, `depositFunds`, `getWalletTransactions` | `GET /wallet`, `POST /wallet/deposit`, `GET /wallet/transactions` |
| **`ClientProfilePage`** | `/client/profile` | Client | `getCurrentUserProfile` | `GET /users/profile` |
| **`AdminDashboardPage`** | `/admin` | Admin | `getDashboardStats`, `toggleBlockUser` | Aggregates `GET /categories`, `GET /gigs`, `GET /orders`, `GET /auth/admin/users`; `PATCH /auth/admin/users/:id/toggle-block` |
| **`CategoryManagementPage`**| `/admin/categories`| Admin | `getAllCategories`, `createCategory`, `updateCategory`, `deleteCategory` | `GET /categories`, `POST /categories`, `PUT /categories/:id`, `DELETE /categories/:id` |
| **`AdminGigManagementPage`** | `/admin/gigs` | Admin | `getAllActiveGigs`, `deleteGigByAdmin` | `GET /gigs`, `DELETE /gigs/:id` |
| **`AdminOrderManagementPage`**| `/admin/orders` | Admin | `getAllOrders`, `cancelOrderByAdmin` | `GET /orders`, `PATCH /orders/:id/cancel` |
| **`AdminProfilePage`** | `/admin/profile` | Admin | `getCurrentUserProfile` | `GET /users/profile` |
| **`NotificationBell` (Layout)**| Persistent Nav | Authenticated | `getMyNotifications`, `markNotificationAsRead` | `GET /notifications`, `PUT /notifications/:id/read` |

---

## 6. Frontend Architectural Gaps & Inconsistencies

1. **Persistent 404 Polling in `NotificationBell.jsx`**:
   - `NotificationBell.jsx` polls `GET /notifications` periodically. Because the API Gateway routes `/notifications/**` to `lb://NOTIFICATION-SERVICE` and neither .NET service is registered in Eureka, requests return `503 Service Unavailable` or `404 Not Found`, flooding browser console logs.
2. **Client-Side Admin Statistics Aggregation**:
   - `AdminDashboardPage` calculates system-wide metrics (`totalRevenue`, `totalUsers`, `totalOrders`) by downloading all full entity arrays via `getAllCategories`, `getAllActiveGigs`, `getAllOrders`, and `getAllUsers` in `adminApi.js:9-23`. In production, this causes heavy payload overhead and should be replaced by a backend aggregation endpoint (`GET /admin/dashboard`).
3. **Absence of Binary File Uploads**:
   - Forms in `CreateGigPage` and `EditProfilePage` accept avatar and thumbnail links as text URLs only; no multipart form upload component (`<input type="file">`) is integrated.
