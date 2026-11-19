# 🚀 Freelance Marketplace — Polyglot Microservices Platform

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2023.0.3-blue.svg)](https://spring.io/projects/spring-cloud)
[![.NET](https://img.shields.io/badge/.NET-8.0-purple.svg)](https://dotnet.microsoft.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.11+-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.3.1-61dafb.svg)](https://reactjs.org/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ed.svg)](https://www.docker.com/)

An enterprise-grade, polyglot microservices platform enabling freelancers to offer digital services, clients to order gigs and manage secure financial wallet escrows, and admins to oversee platform operations. Features an AI-powered automated Gig generator built with Python FastAPI and Google Gemini 2.0 Flash.

The platform includes both the decoupled **Polyglot Microservices Architecture** in `/microservices` and the original standalone **Spring Boot Monolith** in `/backend`.

---

## 👥 Team Members

- **Ronit**
- **Utkarsh**
- **Nimish**
- **Arvind**

---

## 📚 Technical Documentation Index

Complete, code-verified technical documentation is maintained in the [`/docs`](docs/) directory:

| Document | Description |
| :--- | :--- |
| **[Repository Inventory & Discrepancy Audit](docs/00-inventory.md)** | Full inventory of every module, language, port, database, routes, and README claim discrepancies. |
| **[System Architecture Document](docs/architecture.md)** | Mermaid component architecture diagram, API Gateway routing table, and escrow sequence diagram. |
| **[End-to-End System Execution Flows](docs/flows.md)** | Step-by-step sequence diagrams for Register/Login, Escrow Lock, Escrow Release, Refund, and Reviews. |
| **[Security Architecture & Vulnerability Audit](docs/security.md)** | JWT lifecycle, downstream identity header propagation, RBAC checks, and 9 identified security gaps. |
| **[Frontend Architecture & API Map](docs/frontend.md)** | Route hierarchy, `AuthContext` session handling, API client interceptors, and page-to-endpoint matrix. |
| **[Local Execution Guide & Environment Reference](docs/running-locally.md)** | Prerequisites, local startup order, master 22-variable environment table, and Compose audit. |

### Microservice Specifications (`docs/services/`)
- **[API Gateway Specification](docs/services/api-gateway.md)** (`:8080`)
- **[Auth Service Specification](docs/services/auth-service.md)** (`:8081`)
- **[User Service Specification](docs/services/user-service.md)** (`:8082`)
- **[Gig Service Specification](docs/services/gig-service.md)** (`:8083`)
- **[Order Service Specification](docs/services/order-service.md)** (`:8084`)
- **[Wallet Service Specification](docs/services/wallet-service.md)** (`:8085`)
- **[Review Service Specification](docs/services/review-service.md)** (`:8086`)
- **[Notification API Specification](docs/services/notification-api.md)** (`:8088`)
- **[AI Service Specification](docs/services/ai-service.md)** (`:8000`)

---

## 🏗️ Polyglot Microservices Architecture

The system utilizes a **Database-Per-Service** isolation model orchestrated through Spring Cloud Gateway and Netflix Eureka service discovery:

```mermaid
graph TD
    Client["React Frontend (:5173)"] -->|HTTP / REST| Gateway["Spring Cloud API Gateway (:8080)"]
    
    subgraph Service Discovery
        Eureka["Eureka Discovery Server (:8761)"]
    end

    subgraph Java Microservices
        Auth["Auth Service (:8081)"]
        User["User Service (:8082)"]
        Gig["Gig Service (:8083)"]
        Order["Order Service (:8084)"]
        Wallet["Wallet Service (:8085)"]
        Review["Review Service (:8086)"]
    end

    subgraph Polyglot Services
        AISvc["AI Service (:8000)"]
        NotifApi[".NET 8 Notification API (:8088)"]
    end

    subgraph Databases
        AuthDB[("freelance_auth_db")]
        UserDB[("freelance_user_db")]
        GigDB[("freelance_gig_db")]
        OrderDB[("freelance_order_db")]
        WalletDB[("freelance_wallet_db")]
        ReviewDB[("freelance_review_db")]
        NotifStore[("In-Memory Store")]
    end

    Gateway -->|lb://AUTH-SERVICE| Auth
    Gateway -->|lb://USER-SERVICE| User
    Gateway -->|lb://GIG-SERVICE| Gig
    Gateway -->|lb://ORDER-SERVICE| Order
    Gateway -->|lb://WALLET-SERVICE| Wallet
    Gateway -->|lb://REVIEW-SERVICE| Review
    Gateway -->|http://localhost:8000| AISvc

    Auth -->|OpenFeign: POST /users/internal/init| User
    Order -->|OpenFeign: GET /gigs/{id}| Gig
    Order -->|OpenFeign: POST /wallet/escrow/*| Wallet
    Review -->|OpenFeign: GET /orders/{id}| Order

    AISvc -->|google-genai SDK| Gemini["Google Gemini 2.0 Flash"]

    Auth --> AuthDB
    User --> UserDB
    Gig --> GigDB
    Order --> OrderDB
    Wallet --> WalletDB
    Review --> ReviewDB
    NotifApi --> NotifStore
```

---

## 💻 Tech Stack & Microservices Matrix

| Service Name | Stack & Framework | Port | Database / Storage | Primary Responsibility | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API Gateway** | Java 21 / Spring Cloud Gateway | `8080` | *Stateless* | Reverse proxy, JWT signature verification, identity header injection (`X-User-Id`, `X-User-Role`), CORS | [docs/services/api-gateway.md](docs/services/api-gateway.md) |
| **Discovery Server** | Java 21 / Netflix Eureka | `8761` | *Stateless* | Dynamic service registration and instance resolution (`lb://`) | [docs/00-inventory.md](docs/00-inventory.md#33-discovery-server-microservicesdiscovery-server) |
| **Auth Service** | Java 21 / Spring Boot 3.3.5 | `8081` | `freelance_auth_db` (MySQL) | Registration, BCrypt password hashing, credential verification, 24h JWT token minting | [docs/services/auth-service.md](docs/services/auth-service.md) |
| **User Service** | Java 21 / Spring Data JPA | `8082` | `freelance_user_db` (MySQL) | Freelancer/Client profile bios, skills, experience, and profile initialization | [docs/services/user-service.md](docs/services/user-service.md) |
| **Gig Service** | Java 21 / Spring Data JPA | `8083` | `freelance_gig_db` (MySQL) | Marketplace gig listings, search, sorting, category taxonomy, soft delete | [docs/services/gig-service.md](docs/services/gig-service.md) |
| **Order Service** | Java 21 / Spring Boot 3.3.5 | `8084` | `freelance_order_db` (MySQL) | Order placement, price snapshots, status workflows (`PENDING` $\to$ `COMPLETED`), OpenFeign integration | [docs/services/order-service.md](docs/services/order-service.md) |
| **Wallet Service** | Java 21 / Spring Data JPA | `8085` | `freelance_wallet_db` (MySQL) | Virtual balance tracking, deposits, zero-loss escrow lifecycle (`Lock`, `Release`, `Refund`), transaction logs | [docs/services/wallet-service.md](docs/services/wallet-service.md) |
| **Review Service** | Java 21 / Spring Boot 3.3.5 | `8086` | `freelance_review_db` (MySQL) | Star ratings (1-5) and reviews (strictly 1 review per completed order verified via OpenFeign) | [docs/services/review-service.md](docs/services/review-service.md) |
| **Notification API**| C# / .NET 8.0 Web API | `8088` | In-Memory `ConcurrentDictionary` | In-memory notification storage, user notification retrieval, and read-status updates | [docs/services/notification-api.md](docs/services/notification-api.md) |
| **AI Service** | Python 3.11+ / FastAPI | `8000` | *Stateless* | Automated gig listing generator powered by Google Gemini 2.0 Flash + 5-domain heuristic fallback | [docs/services/ai-service.md](docs/services/ai-service.md) |
| **Frontend** | React 18.3.1 / Vite / Tailwind | `5173` | Browser `localStorage` | Client SPA for Clients, Freelancers, and Administrators | [docs/frontend.md](docs/frontend.md) |
| **Monolith (Legacy)**| Java 21 / Spring Boot 3.3.5 | `8089` | `freelance_marketplace` (MySQL)| Standalone monolithic predecessor containing all domain controllers | [docs/00-inventory.md](docs/00-inventory.md#32-monolith-backend-backend) |

---

## 🔑 Core Architectural Features

### 🔒 1. Gateway Security & Identity Header Injection
- **Stateless Verification**: The API Gateway (`:8080`) intercepts requests, validates the cryptographic JWT HMAC-SHA256 signature, and strips invalid tokens.
- **Identity Header Mutation**: On valid tokens, the Gateway injects verified identity headers downstream:
  - `X-User-Id`: Authenticated user ID (`Long`)
  - `X-User-Role`: Authority string (`ROLE_CLIENT`, `ROLE_FREELANCER`, `ROLE_ADMIN`)
  - `X-User-Email`: Registered email
  - `X-User-Name`: Username handle
- *Full specification & gap analysis: [docs/security.md](docs/security.md)*.

### 💰 2. Financial Escrow Invariant (Zero-Loss Guarantee)
The platform strictly enforces the balance invariant across all order operations:

$$\text{Total Balance} = \text{Available Balance} + \text{Escrow Balance}$$

- **Order Placement (`Lock`)**: Funds are transferred from Client `available_balance` into `escrow_balance`.
- **Order Completion (`Release`)**: Funds are deducted from Client `escrow_balance` and credited to Freelancer `available_balance`.
- **Order Cancellation (`Refund`)**: Funds are returned from Client `escrow_balance` back to Client `available_balance`.
- *Full sequence breakdown: [docs/flows.md](docs/flows.md#4-flow-3-order-acceptance-execution--completion-with-escrow-release)*.

### 🤖 3. GenAI Gig Assistant (Google Gemini 2.0 Flash)
- Accepts prompts (e.g. *"modern react spring boot application"*) and returns structured marketplace listings conforming to `GigResponse` using `response_schema`.
- **Intelligent Fallback Generator**: If API keys are unset or quotas are exceeded, an internal keyword parser generates fallback listings across 5 major service domains (Video, Graphics, Web Dev, AI/ML, Writing).
- *Full specification: [docs/services/ai-service.md](docs/services/ai-service.md)*.

---

## ⚡ Quick Start & Execution Guide

For complete prerequisites, database scripts, and environment variable reference, consult **[docs/running-locally.md](docs/running-locally.md)**.

### Step 1: Initialize MySQL Databases
Ensure MySQL 8.0 is running locally on port `3306`, then run the initialization script:
```bash
mysql -u root -p < microservices/docker/mysql/init.sql
```

### Step 2: Build Shared Libraries & Microservices
```bash
cd microservices
mvn clean install -DskipTests
```

### Step 3: Start Services in Order

Start each service in a separate terminal:

```bash
# 1. Discovery Server (:8761)
cd microservices/discovery-server && mvn spring-boot:run

# 2. API Gateway (:8080)
cd microservices/api-gateway && mvn spring-boot:run

# 3. Domain Microservices
cd microservices/auth-service && mvn spring-boot:run        # Terminal 3 (:8081)
cd microservices/user-service && mvn spring-boot:run        # Terminal 4 (:8082)
cd microservices/gig-service && mvn spring-boot:run         # Terminal 5 (:8083)
cd microservices/order-service && mvn spring-boot:run       # Terminal 6 (:8084)
cd microservices/wallet-service && mvn spring-boot:run      # Terminal 7 (:8085)
cd microservices/review-service && mvn spring-boot:run      # Terminal 8 (:8086)

# 4. AI Service (:8000)
cd microservices/ai-service
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# 5. Notification API (.NET 8) (:8088)
cd microservices/notification-api
dotnet run

# 6. React Frontend (:5173)
cd frontend
npm install
npm run dev
```

Open your browser at `http://localhost:5173`.

---

## 🐳 Docker Deployment

To launch the core microservices infrastructure using Docker Compose:

```bash
cd microservices
cp .env.example .env
docker compose up --build
```

> [!NOTE]
> `microservices/docker-compose.yml` launches MySQL, Eureka, API Gateway, and the 6 Java domain microservices.
> `ai-service` (`:8000`), `notification-api` (`:8088`), and `frontend` (`:5173`) are currently omitted from Docker Compose and must be run independently. See detailed audit in [docs/running-locally.md#5-docker-compose-audit-what-is-missing-from-compose](docs/running-locally.md#5-docker-compose-audit-what-is-missing-from-compose).

---

## 📡 Verified API Endpoints

All external traffic is routed through the **API Gateway at `http://localhost:8080`**:

| Method | Endpoint | Access Required | Description | Code Citation |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register new `ROLE_CLIENT` or `ROLE_FREELANCER` account | [AuthController.java:24](microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L24) |
| `POST` | `/auth/login` | Public | Authenticate credentials and receive 24h JWT token | [AuthController.java:33](microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L33) |
| `GET` | `/auth/me` | Protected | Fetch currently authenticated user credentials | [AuthController.java:51](microservices/auth-service/src/main/java/com/freelancemarketplace/authservice/controller/AuthController.java#L51) |
| `GET` | `/users/profile` | Protected | Fetch current user profile details | [UserProfileController.java:30](microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L30) |
| `PUT` | `/users/profile` | Protected | Update current user profile bio, skills, and experience | [UserProfileController.java:38](microservices/user-service/src/main/java/com/freelancemarketplace/userservice/controller/UserProfileController.java#L38) |
| `GET` | `/gigs` | Public | Search and filter gigs with category and price queries | [GigController.java:40](microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L40) |
| `POST` | `/gigs` | Freelancer | Create a new marketplace gig listing | [GigController.java:24](microservices/gig-service/src/main/java/com/freelancemarketplace/gigservice/controller/GigController.java#L24) |
| `POST` | `/orders` | Client | Place an order and lock funds into escrow | [OrderController.java:22](microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L22) |
| `PATCH` | `/orders/{id}/accept` | Freelancer | Accept a pending order | [OrderController.java:60](microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L60) |
| `PATCH` | `/orders/{id}/start` | Freelancer | Mark order execution in progress | [OrderController.java:70](microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L70) |
| `PATCH` | `/orders/{id}/complete`| Freelancer | Complete order and release escrow to freelancer | [OrderController.java:80](microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L80) |
| `PATCH` | `/orders/{id}/cancel` | Client / Freelancer / Admin | Cancel order and refund escrow to client | [OrderController.java:90](microservices/order-service/src/main/java/com/freelancemarketplace/orderservice/controller/OrderController.java#L90) |
| `GET` | `/wallet` | Protected | Fetch current available, escrow, and total balance | [WalletController.java:28](microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L28) |
| `POST` | `/wallet/deposit` | Protected | Deposit funds into available wallet balance | [WalletController.java:46](microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L46) |
| `GET` | `/wallet/transactions` | Protected | Fetch user wallet transaction history | [WalletController.java:55](microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L55) |
| `POST` | `/reviews` | Client | Submit a rating and review for a completed order | [ReviewController.java:22](microservices/review-service/src/main/java/com/freelancemarketplace/reviewservice/controller/ReviewController.java#L22) |
| `POST` | `/api/v1/ai/generate` | Public | Generate structured gig listing using Gemini GenAI | [ai_controller.py:22](microservices/ai-service/app/controllers/ai_controller.py#L22) |

---

## 📜 License

This project is created for educational, demonstration, and interview preparation purposes. All rights reserved by the project team.
