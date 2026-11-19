# Wallet Service Specification

> **Service Path**: `microservices/wallet-service/`  
> **Source Verification Root**: `microservices/wallet-service`

---

## 1. Purpose

The **Wallet Service** is the financial accounting engine of the platform. It tracks user virtual balances, manages fund deposits, maintains an append-only audit trail of wallet transactions, and enforces a zero-loss escrow lifecycle (`Lock` $\to$ `Release` $\to$ `Refund`) ensuring funds are safely reserved during order execution and paid out upon completion.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Gateway["API Gateway (:8080)"] -->|HTTP /wallet/**| Controller["WalletController (:8085)"]
    OrderSvc["Order Service (:8084)"] -->|OpenFeign: POST /wallet/escrow/*| Controller
    Controller --> WalletService["WalletServiceImpl"]
    Controller --> EscrowService["EscrowServiceImpl"]
    WalletService --> WalletRepo["WalletRepository"]
    WalletService --> TxRepo["WalletTransactionRepository"]
    EscrowService --> EscrowRepo["EscrowRepository"]
    EscrowService --> WalletRepo
    EscrowService --> TxRepo
    WalletRepo --> MySQL[("freelance_wallet_db")]
    EscrowRepo --> MySQL
    TxRepo --> MySQL
```

---

## 3. Endpoints Specification

All endpoints are declared in [WalletController.java](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L20-L86):

| Method | Path | Role Required | Request Body / Headers | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/wallet` / `/wallet/me` | Authenticated User | Header `X-User-Id` (`Long`) | `ApiResponse<WalletResponse>` | [WalletController.java:28-34](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L28-L34) |
| `GET` | `/wallet/{userId}` | Owner or `ROLE_ADMIN` | Headers `X-User-Id`, `X-User-Role`, Path `userId` | `ApiResponse<WalletResponse>` | [WalletController.java:36-44](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L36-L44) |
| `POST` | `/wallet/deposit` / `/wallet/add` | Authenticated User | Header `X-User-Id`, `DepositRequest` | `ApiResponse<WalletResponse>` | [WalletController.java:46-53](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L46-L53) |
| `GET` | `/wallet/transactions` | Authenticated User | Header `X-User-Id` (`Long`) | `ApiResponse<List<WalletTransactionResponse>>` | [WalletController.java:55-61](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L55-L61) |
| `POST` | `/wallet/escrow/lock` | Internal Service (Order Service) | `LockEscrowRequest` (JSON) | `ApiResponse<EscrowResponse>` | [WalletController.java:63-69](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L63-L69) |
| `POST` | `/wallet/escrow/release` | Internal Service (Order Service) | `ReleaseEscrowRequest` (JSON) | `ApiResponse<EscrowResponse>` | [WalletController.java:71-77](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L71-L77) |
| `POST` | `/wallet/escrow/refund` | Internal Service (Order Service) | `RefundEscrowRequest` (JSON) | `ApiResponse<EscrowResponse>` | [WalletController.java:79-85](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/controller/WalletController.java#L79-L85) |

### Request and Response Models
- **`DepositRequest`** ([DepositRequest.java:10-17](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/request/DepositRequest.java#L10-L17)):
  - `amount` (`BigDecimal`, min `1.00`, max `1000000.00`, required)
- **`LockEscrowRequest`** ([LockEscrowRequest.java:10-22](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/request/LockEscrowRequest.java#L10-L22)):
  - `orderId` (`Long`, required), `clientId` (`Long`, required), `amount` (`BigDecimal`, required)
- **`ReleaseEscrowRequest`** ([ReleaseEscrowRequest.java:10-25](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/request/ReleaseEscrowRequest.java#L10-L25)):
  - `orderId` (`Long`, required), `clientId` (`Long`, required), `freelancerId` (`Long`, required), `amount` (`BigDecimal`, required)
- **`RefundEscrowRequest`** ([RefundEscrowRequest.java:10-22](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/request/RefundEscrowRequest.java#L10-L22)):
  - `orderId` (`Long`, required), `clientId` (`Long`, required), `amount` (`BigDecimal`, required)
- **`WalletResponse`** ([WalletResponse.java:10-20](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/response/WalletResponse.java#L10-L20)):
  - `walletId` (`Long`), `userId` (`Long`), `availableBalance` (`BigDecimal`), `escrowBalance` (`BigDecimal`), `totalBalance` (`BigDecimal`)
- **`EscrowResponse`** ([EscrowResponse.java:10-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/response/EscrowResponse.java#L10-L21)):
  - `escrowId` (`Long`), `orderId` (`Long`), `clientId` (`Long`), `freelancerId` (`Long`), `amount` (`BigDecimal`), `status` (`EscrowStatus`)
- **`WalletTransactionResponse`** ([WalletTransactionResponse.java:10-21](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/dto/response/WalletTransactionResponse.java#L10-L21)):
  - `transactionId` (`Long`), `walletId` (`Long`), `orderId` (`Long`), `amount` (`BigDecimal`), `transactionType` (`TransactionType`), `description` (`String`), `createdAt` (`LocalDateTime`)

---

## 4. Database Entities

### 4.1 `Wallet` (`wallets` table, [Wallet.java:11-53](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Wallet.java#L11-L53))
- `wallet_id` (`Long`, Primary Key, auto-increment)
- `user_id` (`Long`, `NOT NULL`, `UNIQUE`, indexed)
- `available_balance` (`BigDecimal`, precision 15, scale 2, default `0.00`)
- `escrow_balance` (`BigDecimal`, precision 15, scale 2, default `0.00`)
- Invariant calculation: `getTotalBalance() = availableBalance + escrowBalance` ([line 49-52](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Wallet.java#L49-L52))

### 4.2 `Escrow` (`escrows` table, [Escrow.java:11-54](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/Escrow.java#L11-L54))
- `escrow_id` (`Long`, Primary Key, auto-increment)
- `order_id` (`Long`, `NOT NULL`, `UNIQUE`, indexed)
- `client_id` (`Long`, `NOT NULL`, indexed)
- `freelancer_id` (`Long`, nullable during lock)
- `amount` (`BigDecimal`, precision 15, scale 2, `NOT NULL`)
- `status` (`EscrowStatus`: `LOCKED`, `RELEASED`, `REFUNDED`, `NOT NULL`)

### 4.3 `WalletTransaction` (`wallet_transactions` table, [WalletTransaction.java:10-49](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/java/com/freelancemarketplace/walletservice/entity/WalletTransaction.java#L10-L49))
- `transaction_id` (`Long`, Primary Key, auto-increment)
- `wallet_id` (`Long`, `NOT NULL`, indexed)
- `order_id` (`Long`, nullable)
- `amount` (`BigDecimal`, precision 15, scale 2, `NOT NULL`)
- `transaction_type` (`TransactionType`: `DEPOSIT`, `ESCROW_LOCK`, `ESCROW_RELEASE`, `ESCROW_REFUND`)
- `description` (`String`, max 255 chars)
- `created_at` (`LocalDateTime`, `NOT NULL`, immutable)

---

## 5. Outbound Inter-Service Calls

The Wallet Service makes **zero outbound calls**. It receives inbound accounting calls from:
- **API Gateway**: For user balance checks and deposits.
- **Order Service**: Via `WalletClient` for locking, releasing, and refunding escrow.

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/wallet-service/src/main/resources/application.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L1-L33):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `server.port` | `8085` | Embedded Tomcat listening port | [application.yml:2](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L2) |
| `MYSQL_HOST` | `localhost` | MySQL hostname | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L8) |
| `MYSQL_PORT` | `3306` | MySQL port | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L8) |
| `MYSQL_DB_WALLET` | `freelance_wallet_db` | Dedicated database schema | [application.yml:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L8) |
| `MYSQL_USER` | `root` | MySQL username | [application.yml:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L9) |
| `MYSQL_PASSWORD` | `manager` | MySQL password | [application.yml:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L10) |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Discovery server service URL | [application.yml:24](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/wallet-service/src/main/resources/application.yml#L24) |

---

## 7. Limitations & Open Questions

1. **Mock Payment Gateway**:
   - The `/wallet/deposit` endpoint directly increments user balances without interfacing with external payment gateways (e.g. Stripe, Razorpay, PayPal).
2. **Missing Withdrawal Mechanism**:
   - The monolith supported `/wallet/withdraw`, but the microservice currently lacks a bank payout/withdrawal endpoint.
