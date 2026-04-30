# PAYCORE: BUSINESS REQUIREMENTS & SYSTEM FEATURES
**Project Name:** PayCore - E-Wallet Transaction Engine
**Domain:** Financial Technology (Fintech)
**Objective:** Build the core backend engine for an e-wallet application that handles wallet creation, money deposits, and P2P transfers with zero tolerance for financial data inconsistencies.

## 1. CORE DOMAIN ENTITIES
The system revolves around three main logical entities:
* **User:** The owner of the wallet. (For this core engine, we assume authentication is handled by an API Gateway. We only need `user_id` as a reference).
* **Wallet:** Represents the financial account of a User. Holds the current `balance` and its `status` (ACTIVE/LOCKED).
* **Transaction (Ledger):** The immutable record of any money movement. Follows the Double-Entry Ledger principle.

## 2. KEY FEATURES & USE CASES

### Feature 1: Wallet Management
* **Create Wallet:** When a new user registers, the system initializes a wallet with a 0 balance.
* **Get Balance:** Retrieve the current balance and status of a specific wallet.

### Feature 2: Deposit Money (Funding)
* **Description:** Simulates adding funds to the wallet from an external bank account.
* **Flow:**
  1. Receive deposit request with `amount` and `idempotency_key`.
  2. Validate if the `idempotency_key` was already processed.
  3. Create a Transaction record of type `DEPOSIT` with a positive amount (+X).
  4. Update the Wallet balance (+X).
* **Validation:** Amount must be greater than 0.

### Feature 3: P2P Money Transfer (The Core Complexity)
* **Description:** Transferring money from Wallet A (Sender) to Wallet B (Receiver).
* **Flow:**
  1. Receive transfer request (Sender ID, Receiver ID, Amount, `idempotency_key`).
  2. Validate idempotency.
  3. **Lock both Wallet A and Wallet B** in the database to prevent concurrent modifications.
  4. Check if Wallet A has sufficient balance. If not, abort and throw an error.
  5. Deduct from Wallet A: Create a Transaction record (Type: `TRANSFER_OUT`, Amount: -X) and update Wallet A's balance.
  6. Add to Wallet B: Create a Transaction record (Type: `TRANSFER_IN`, Amount: +X) and update Wallet B's balance.
  7. *Important:* Both transactions must share the same `reference_id` to link them together in the ledger.
  8. Commit transaction and release locks.

### Feature 4: Transaction History (Statement)
* **Description:** Retrieve the ledger history for a specific wallet.
* **Flow:** Query the `transactions` table filtered by `wallet_id`, ordered by creation date descending, with pagination.

## 3. BUSINESS RULES & CONSTRAINTS
* **Zero Negative Balance:** A wallet's balance can never fall below exactly 0.00.
* **Double Spending Prevention:** Users might click "Transfer" twice rapidly. The system must use the `idempotency_key` to ensure the deduction only happens once.
* **All or Nothing (ACID):** If adding money to Wallet B fails, the deduction from Wallet A must be completely rolled back. No partial transfers are allowed.
* **Daily Limits (Optional enhancement):** A single transaction cannot exceed a specific limit (e.g., $5,000), and a wallet cannot transfer more than a daily maximum threshold.