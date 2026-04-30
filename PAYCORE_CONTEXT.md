# PAYCORE: SYSTEM CONTEXT & CODING GUIDELINES
**Project:** High-Concurrency E-Wallet Transaction Engine
**Tech Stack:** Java 21, Spring Boot 3.x, PostgreSQL 16, Spring Data JPA.

## 1. ARCHITECTURAL RULES (STRICT CLEAN ARCHITECTURE)
You must strictly follow Clean Architecture principles. The project is divided into 3 main layers. Dependencies point INWARD.
* **Domain Layer (`core/domain`):** Contains pure Java Entities (`Wallet`, `TransactionLedger`). NO Spring annotations (@Entity, @Table) here. NO dependencies on web or database frameworks.
* **Application Layer (`core/usecase`):** Contains business logic interfaces and implementations (e.g., `TransferMoneyUseCase`). It orchestrates domains but knows nothing about HTTP or SQL.
* **Infrastructure Layer (`infrastructure`):** Contains all external details:
  * `adapters/web`: REST Controllers, DTOs, Exception Handlers.
  * `adapters/persistence`: JPA Entities (e.g., `WalletJpaEntity`), Spring Data Repositories, Database Mappers.
  * `config`: Spring beans, Security, Application properties.

## 2. DATABASE & MONEY HANDLING RULES (CRITICAL)
* **Double-Entry Ledger:** Never UPDATE a transaction record. Transactions are immutable. Every money movement requires an INSERT into the `transactions` table (e.g., one row for -X amount from Wallet A, one row for +X amount to Wallet B with the same `reference_id`).
* **Money Data Type:** NEVER use `double` or `float` for money. ALWAYS use `java.math.BigDecimal` in Java and `DECIMAL(19,4)` or `NUMERIC` in PostgreSQL.
* **Locking Mechanism:** To prevent Race Conditions, you must use Pessimistic Locking (`@Lock(LockModeType.PESSIMISTIC_WRITE)`) when querying a Wallet balance before an update.
* **Idempotency:** Every write operation (Deposit, Withdraw, Transfer) must include an `Idempotency-Key` mechanism. You must verify if the key exists before processing to prevent Double Spending.
* **No Physical Deletion:** Never use `DELETE` SQL commands. Use Soft Delete (`status = 'INACTIVE'`) if necessary, but wallets and transactions are generally permanent.

## 3. CODING STANDARDS & API DESIGN
* **Generic API Response:** Every REST API MUST return data wrapped in a standard generic structure:
  `{ "code": 200, "status": "SUCCESS", "message": "...", "data": {...} }`
* **Exception Handling:** Use `@RestControllerAdvice` to catch exceptions globally. Do not return stack traces to the client. Throw domain-specific exceptions (e.g., `InsufficientBalanceException`) from Use Cases.
* **Mapping:** Use MapStruct to map between Domain Entities, JPA Entities, and DTOs.
* **Readability over cleverness:** Write explicit, easy-to-read code. Leave comments only for complex "WHY" logic, not the "WHAT".

## 4. ROLE OF THE AI ASSISTANT
When I ask you to implement a feature (e.g., "Create the Transfer Money API"):
1. Propose the Database Schema (Flyway SQL script) first.
2. Write the Domain Entity and Use Case interface.
3. Write the JPA Entity and Repository (Infrastructure).
4. Implement the Use Case logic (handling Locks & Transactions).
5. Write the REST Controller and DTOs.
Wait for my approval at step 1 before writing the Java code.