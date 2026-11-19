# Local Execution Guide & Environment Reference

> **Document Status**: Complete & Code-Verified  
> **Target Path**: `docs/running-locally.md`  
> **Source Verification Roots**: `/microservices`, `/frontend`, `/backend`, `microservices/docker-compose.yml`, `microservices/.env.example`

---

## 1. Overview & Toolchain Prerequisites

The Freelance Marketplace is a polyglot platform requiring specific runtimes across its services. Before executing locally, verify the following prerequisites:

| Runtime / Tool | Version | Required For | Verification Command |
| :--- | :--- | :--- | :--- |
| **Java JDK** | `21` | Parent POM ([microservices/pom.xml:25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/pom.xml#L25)), Monolith ([backend/pom.xml:21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/backend/pom.xml#L21)) | `java -version` |
| **Apache Maven** | `3.9+` | Building Java parent and submodules | `mvn -v` |
| **Node.js & npm** | `Node 18+`, `npm 9+` | React Vite frontend ([frontend/package.json](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/package.json)) | `node -v && npm -v` |
| **Python** | `3.11+` | AI FastAPI service ([microservices/ai-service/requirements.txt](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/requirements.txt)) | `python3 --version` |
| **.NET SDK** | `8.0` | Notification services ([NotificationApi.csproj:4](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/NotificationApi.csproj#L4)) | `dotnet --version` |
| **MySQL Server** | `8.0` | Local database storage (port `3306`) | `mysql --version` |
| **Docker & Compose** | `Docker 24+`, `Compose v2` | Containerized deployment ([docker-compose.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml)) | `docker compose version` |

---

## 2. Service Startup Dependency Graph

Because microservices communicate via service discovery and OpenFeign, services must be launched in strict topological order:

```mermaid
graph TD
    DB["1. MySQL Database (:3306)"] --> Eureka["2. Eureka Discovery Server (:8761)"]
    Eureka --> Gateway["3. API Gateway (:8080)"]
    Eureka --> Core["4. Java Domain Microservices (:8081 - :8086)"]
    Gateway --> Core
    Eureka --> AISvc["5. AI Service (:8000)"]
    Gateway --> AISvc
    Notif["6. Notification API (:8088)"]
    Gateway -.-> Notif
    Core --> FE["7. React Frontend (:5173)"]
    Gateway --> FE
```

---

## 3. Local Execution Without Docker (Bare-Metal)

### Step 1: Database Initialization
1. Ensure MySQL 8.0 is running locally on port `3306`.
2. Run the database initialization script to create the 6 isolated microservice databases and seed initial gig categories:
   ```bash
   mysql -u root -p < microservices/docker/mysql/init.sql
   ```
   *(Script source: [microservices/docker/mysql/init.sql:7-42](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker/mysql/init.sql#L7-L42))*

### Step 2: Build Shared Java Libraries & Microservices
Compile all shared modules (`common-dto`, `common-exception`) and microservices from the Maven parent POM:
```bash
cd microservices
mvn clean install -DskipTests
```
*(Parent POM source: [microservices/pom.xml:30-40](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/pom.xml#L30-L40))*

### Step 3: Start Services in Dedicated Terminals

#### Terminal 1: Discovery Server (`:8761`)
```bash
cd microservices/discovery-server
mvn spring-boot:run
```
- Web Dashboard: `http://localhost:8761`
- Configuration: [microservices/discovery-server/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/discovery-server/src/main/resources/application.yml#L1-L21)

#### Terminal 2: API Gateway (`:8080`)
```bash
cd microservices/api-gateway
mvn spring-boot:run
```
- Configuration: [microservices/api-gateway/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L1-L78)

#### Terminals 3–8: Java Domain Microservices
Start each domain service in a separate terminal:
```bash
# Terminal 3: Auth Service (:8081)
cd microservices/auth-service && mvn spring-boot:run

# Terminal 4: User Service (:8082)
cd microservices/user-service && mvn spring-boot:run

# Terminal 5: Gig Service (:8083)
cd microservices/gig-service && mvn spring-boot:run

# Terminal 6: Order Service (:8084)
cd microservices/order-service && mvn spring-boot:run

# Terminal 7: Wallet Service (:8085)
cd microservices/wallet-service && mvn spring-boot:run

# Terminal 8: Review Service (:8086)
cd microservices/review-service && mvn spring-boot:run
```

#### Terminal 9: AI Service (`:8000`)
```bash
cd microservices/ai-service
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
- Interactive Docs: `http://localhost:8000/docs`
- Configuration: [microservices/ai-service/app/config.py:6-30](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L6-L30)

#### Terminal 10: Notification Engine (`:8088`)
```bash
cd microservices/notification-api
dotnet run
```
- Endpoint: `http://localhost:8088/api/notifications`
- Configuration: [microservices/notification-api/appsettings.json:1-16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/notification-api/appsettings.json#L1-L16)

#### Terminal 11: React Frontend (`:5173`)
```bash
cd frontend
npm install
npm run dev
```
- Web Application: `http://localhost:5173`
- Configuration: [frontend/vite.config.js](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/vite.config.js)

---

## 4. Master Environment Variables Reference

Below is the verified inventory of every environment variable supported across the codebase:

| Variable Name | Applicable Service(s) | Default in Code | Defined in `.env.example`? | Purpose & Description | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MYSQL_ROOT_PASSWORD` | MySQL Container | `root_password` | **Yes** (`.env.example:8`) | Root administrative password for MySQL container | [docker-compose.yml:16](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml#L16) |
| `MYSQL_USER` | All Spring Services, MySQL | `marketplace_user` / `root` | **Yes** (`.env.example:9`) | Application MySQL username | [auth-service app.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | All Spring Services, MySQL | `marketplace_pass` / `manager` | **Yes** (`.env.example:10`) | Application MySQL password | [auth-service app.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L10) |
| `MYSQL_HOST` | All Spring Services | `localhost` | No *(Missing)* | Hostname or container alias for MySQL (`mysql` in compose) | [auth-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | All Spring Services | `3306` | No *(Missing)* | Port for MySQL server | [auth-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_AUTH` | `auth-service` | `freelance_auth_db` | **Yes** (`.env.example:13`) | Database name for auth credentials | [auth-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_USER` | `user-service` | `freelance_user_db` | **Yes** (`.env.example:14`) | Database name for user profiles | [user-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/user-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_GIG` | `gig-service` | `freelance_gig_db` | **Yes** (`.env.example:15`) | Database name for gigs and categories | [gig-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/gig-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_ORDER` | `order-service` | `freelance_order_db` | **Yes** (`.env.example:16`) | Database name for orders | [order-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/order-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_WALLET` | `wallet-service` | `freelance_wallet_db` | **Yes** (`.env.example:17`) | Database name for wallets, escrows, and transactions | [wallet-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_REVIEW` | `review-service` | `freelance_review_db` | **Yes** (`.env.example:18`) | Database name for reviews | [review-service app.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/review-service/src/main/resources/application.yml#L8) |
| `API_GATEWAY_PORT` | `api-gateway`, Compose | `8080` | **Yes** (`.env.example:21`) | Host mapped port for API Gateway entrypoint | [docker-compose.yml:229](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml#L229) |
| `DISCOVERY_SERVER_PORT` | `discovery-server`, Compose | `8761` | **Yes** (`.env.example:22`) | Host mapped port for Eureka Dashboard | [docker-compose.yml:41](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml#L41) |
| `JWT_SECRET` | `auth-service`, `api-gateway` | `404E635266...` (256-bit hex) | **Yes** (`.env.example:25`) | HMAC-SHA256 symmetric signing secret key | [api-gateway app.yml:78](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L78) |
| `JWT_EXPIRATION_MS` | `auth-service` | `86400000` (24h) | **Yes** (`.env.example:26`) | Validity duration of minted JWT tokens | [auth-service app.yml:25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L25) |
| `EUREKA_SERVER_URL` | All Spring Services | `http://localhost:8761/eureka/` | No *(Missing)* | Service registration URL for Eureka | [auth-service app.yml:30](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L30) |
| `EUREKA_INSTANCE_HOSTNAME` | All Spring Services | `localhost` | No *(Missing)* | Instance hostname reported to Eureka | [auth-service app.yml:32](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L32) |
| `EUREKA_INSTANCE_PREFER_IP_ADDRESS` | All Spring Services | `false` | No *(Missing)* | Flag to register container/host IP instead of hostname | [auth-service app.yml:33](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/auth-service/src/main/resources/application.yml#L33) |
| `AI_SERVICE_URL` | `api-gateway` | `http://localhost:8000` | No *(Missing)* | Target reverse proxy destination for `/api/v1/ai/**` | [api-gateway app.yml:49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/api-gateway/src/main/resources/application.yml#L49) |
| `GEMINI_API_KEY` | `ai-service` | `""` | No *(Missing)* | Google Gemini GenAI API secret key | [ai-service config.py:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L18) |
| `DEFAULT_MODEL` | `ai-service` | `gemini-2.0-flash` | No *(Missing)* | Gemini LLM model identifier | [ai-service config.py:19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L19) |
| `EUREKA_SERVER` | `ai-service` | `http://localhost:8761/eureka/` | No *(Missing)* | Eureka registration URL for `py_eureka_client` | [ai-service config.py:13](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L13) |
| `VITE_API_BASE_URL` | `frontend` | `http://localhost:8080` | No *(Missing)* | Axios client base URL for browser network calls | [frontend apiClient.js:4](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/frontend/src/services/apiClient.js#L4) |

---

## 5. Docker Compose Audit: What is Missing from Compose

While [microservices/docker-compose.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml#L1-L249) defines containers for `mysql`, `discovery-server`, `auth-service`, `user-service`, `gig-service`, `order-service`, `wallet-service`, `review-service`, and `api-gateway`, an inspection identifies the following major omissions:

### 1. `ai-service` is Missing
- **Status**: Completely omitted from `docker-compose.yml`.
- **Impact**: Running `docker compose up --build` does not start the AI generation service on port `8000`. Calls through the Gateway (`http://localhost:8080/api/v1/ai/generate`) fail with connection refused unless `ai-service` is executed manually on the host.
- **Remedy**: Add an `ai-service` container block using `./ai-service/Dockerfile`, pass `GEMINI_API_KEY`, and connect to `marketplace-network`.

### 2. `notification-api` is Missing
- **Status**: Completely omitted from `docker-compose.yml`.
- **Impact**: The in-memory .NET 8 notification engine on port `8088` is not started by Docker Compose.
- **Remedy**: Add a `notification-api` container block using `./notification-api/Dockerfile` on port `8088`.

### 3. `notification-service` is Missing
- **Status**: Completely omitted from `docker-compose.yml`.
- **Impact**: The .NET 8 skeleton service on port `8087` is not started.

### 4. `frontend` is Missing
- **Status**: Omitted from `docker-compose.yml`.
- **Impact**: Developers must run `npm run dev` in `frontend/` separately.
- **Remedy**: Add a frontend container or use nginx reverse proxy to serve static Vite build assets.

### 5. `backend` (Monolith) is Missing
- **Status**: Omitted from `docker-compose.yml`.
- **Impact**: If running the legacy monolith for comparison on port `8089`, it must be started independently (`cd backend && ./mvnw spring-boot:run`).

### 6. Host Port Mapping Isolation
- **Status**: Only `discovery-server` (`:8761`) and `api-gateway` (`:8080`) expose `ports` to the host machine ([docker-compose.yml:41, 229](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml#L41)).
- **Impact**: Domain services (`auth-service:8081`, `user-service:8082`, etc.) cannot be accessed directly from `localhost` outside the Docker network. All traffic must route through Gateway port `8080`.

### 7. Missing Environment Variables in `.env.example`
The template file [microservices/.env.example](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/.env.example#L1-L26) only declares 12 variables and omits key configuration settings:
- Missing: `GEMINI_API_KEY`
- Missing: `DEFAULT_MODEL`
- Missing: `AI_SERVICE_URL`
- Missing: `EUREKA_SERVER_URL`
- Missing: `MYSQL_HOST` and `MYSQL_PORT`
- Missing: `VITE_API_BASE_URL`
Developers copying `.env.example` to `.env` will not have these variables configured.
