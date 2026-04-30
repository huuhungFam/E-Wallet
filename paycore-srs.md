Đây là bản Đặc tả Yêu cầu Phần mềm (SRS) phiên bản chuyên sâu dành cho dự án **PayCore**. Bản SRS này được nâng cấp theo tiêu chuẩn của các hệ thống tài chính thực tế, tập trung mạnh vào việc thiết kế theo Clean Architecture và tối ưu hóa ở tầng Database. 

Bạn có thể lưu toàn bộ nội dung dưới đây vào file `paycore-srs.md` để đính kèm vào repository dự án.

***

# Đặc tả Yêu cầu Phần mềm (SRS)
## Dự án: PayCore - High-Concurrency E-Wallet Transaction Engine
**Phiên bản:** 1.0  
**Ngày cập nhật:** 30/04/2026

---

## 1. Tổng quan dự án (Project Overview)

### 1.1. Mục đích
PayCore là một lõi xử lý giao dịch ví điện tử (E-Wallet Core Engine) được thiết kế để xử lý các nghiệp vụ tài chính cốt lõi: Quản lý số dư, Nạp/Rút tiền, và Chuyển tiền nội bộ (P2P). Hệ thống không đặt trọng tâm vào giao diện người dùng (UI), mà tập trung hoàn toàn vào việc giải quyết các bài toán hóc búa của Backend: Tính nhất quán của dữ liệu (Data Integrity), xử lý đồng thời cao (High Concurrency) và ngăn chặn thất thoát tài chính.

### 1.2. Phạm vi hệ thống
*   Cung cấp hệ thống API chuẩn RESTful cho các client (Mobile App/Web).
*   Đảm bảo tuân thủ nguyên tắc ACID trong mọi giao dịch cơ sở dữ liệu.
*   Xử lý triệt để các lỗi hệ thống phổ biến trong Fintech: Race Condition, Double Spending (Tiêu tiền hai lần).

---

## 2. Kiến trúc Hệ thống (System Architecture)

Hệ thống được thiết kế dựa trên nguyên lý **Clean Architecture**, phân tách rõ ràng giữa Core Business Rules và Technical Details (Database, Framework).



### 2.1. Phân tầng kiến trúc
*   **Domain Layer (Entities):** Chứa các object cốt lõi mang ý nghĩa nghiệp vụ (Ví dụ: `Wallet`, `Transaction`, `Ledger`). Các entity này hoàn toàn độc lập, không chứa các annotation của Spring hay JPA.
*   **Application Layer (Use Cases):** Chứa logic nghiệp vụ (Ví dụ: `TransferMoneyUseCase`, `DepositMoneyUseCase`). Tầng này giao tiếp với Database thông qua các Interfaces.
*   **Infrastructure / Adapter Layer:** Chứa code kết nối Database (JPA Repositories, SQL Queries), REST Controllers, cấu hình Exception Handling và Idempotency Filters.

### 2.2. Tech Stack
*   **Ngôn ngữ:** Java 21
*   **Framework:** Spring Boot 3.x, Spring Data JPA, Spring Web.
*   **Database:** PostgreSQL 16.
*   **Khác:** Lombok, MapStruct (Mapping DTO), Flyway (Database Migration).

---

## 3. Thiết kế Cơ sở dữ liệu (Database Design)

Để đảm bảo không bao giờ "mất dấu" dòng tiền, hệ thống sử dụng mô hình **Sổ cái kép (Double-Entry Ledger)**. Dữ liệu được lưu trữ đảm bảo tối ưu Disk I/O bằng các chiến lược Indexing chặt chẽ.



### 3.1. Bảng `wallets`
Lưu trữ thông tin và số dư hiện tại của ví.
*   `id` (UUID v7 hoặc BIGSERIAL) - *Primary Key*. Sử dụng ID tuần tự để tránh hiện tượng Page Split trên B+ Tree khi insert liên tục.
*   `user_id` (VARCHAR/UUID) - *Unique Index*.
*   `balance` (DECIMAL/NUMERIC) - Số dư ví.
*   `version` (INTEGER) - Phục vụ Optimistic Locking.
*   `status` (VARCHAR) - ACTIVE, LOCKED.

### 3.2. Bảng `transactions` (Ledger)
Lưu trữ mọi biến động (cộng/trừ) của từng ví. Không bao giờ UPDATE bảng này, chỉ INSERT.
*   `id` (BIGSERIAL) - *Primary Key*.
*   `wallet_id` (UUID) - *Foreign Key*. Cần đánh Index (B-Tree) để truy xuất lịch sử giao dịch nhanh chóng mà không phải Full Table Scan.
*   `reference_id` (VARCHAR) - Mã giao dịch đối ứng (Dùng để nối 1 giao dịch trừ của ví A với giao dịch cộng của ví B).
*   `amount` (DECIMAL) - Số tiền (Luôn đi kèm dấu, ví dụ: -50000, +50000).
*   `type` (VARCHAR) - DEPOSIT, WITHDRAW, TRANSFER.
*   `status` (VARCHAR) - PENDING, SUCCESS, FAILED.
*   `idempotency_key` (VARCHAR) - *Unique Index*. Dùng để chặn Double Spending.
*   `created_at` (TIMESTAMP) - Đánh Index để tối ưu các Range Query khi truy xuất sao kê theo tháng.

---

## 4. Đặc tả Luồng xử lý Cốt lõi (Core Business Flows)

### 4.1. Cơ chế chống lặp giao dịch (Idempotency Control)
Mọi API làm thay đổi số dư (`POST /transfers`, `POST /deposits`) đều yêu cầu client gửi kèm Header `Idempotency-Key` (một chuỗi UUID sinh từ client).
*   **B1:** Khi request tới, Middleware kiểm tra `Idempotency-Key` trong bảng `transactions`.
*   **B2:** Nếu tồn tại và trạng thái là `SUCCESS`, hệ thống bỏ qua xử lý logic và trả về ngay kết quả HTTP 200 OK kèm data cũ.
*   **B3:** Nếu không tồn tại, bắt đầu xử lý giao dịch.

### 4.2. Luồng Chuyển tiền (P2P Transfer) & Concurrency Control
Đây là Use Case phức tạp nhất, yêu cầu sử dụng **Pessimistic Locking** để chống Race Condition.

*   **B1: Khởi tạo Transaction:** Mở một Database Transaction (sử dụng `@Transactional`).
*   **B2: Khóa dữ liệu (Locking):** Lấy thông tin ví người gửi (A) và người nhận (B) bằng câu lệnh `SELECT ... FOR UPDATE`. Các request khác cố gắng truy cập vào ví A hoặc B lúc này sẽ bị block ở tầng Database chờ nhả khóa.
*   **B3: Kiểm tra nghiệp vụ:** Kiểm tra số dư ví A có lớn hơn hoặc bằng số tiền cần chuyển không. Nếu không, ném `InsufficientBalanceException` (Rollback).
*   **B4: Trừ tiền ví A:** Ghi một dòng vào bảng `transactions` (amount = -X) và cập nhật `balance` của ví A.
*   **B5: Cộng tiền ví B:** Ghi một dòng vào bảng `transactions` (amount = +X, cùng `reference_id`) và cập nhật `balance` của ví B.
*   **B6: Commit:** Kết thúc Transaction, nhả khóa (Release Lock).

---

## 5. Chuẩn giao tiếp API (API Specifications)

Hệ thống sử dụng một định dạng response duy nhất (Generic ApiResponse DTO) để Client dễ dàng tích hợp và xử lý lỗi.

**Format chuẩn:**
```json
{
  "code": 200,
  "status": "SUCCESS",
  "message": "Giao dịch thành công",
  "data": { ... }
}
```

**Ví dụ cấu trúc báo lỗi logic nghiệp vụ:**
```json
{
  "code": 400,
  "status": "BAD_REQUEST",
  "message": "Số dư không đủ để thực hiện giao dịch",
  "data": null,
  "errors": [
    {
      "field": "balance",
      "issue": "INSUFFICIENT_FUNDS"
    }
  ]
}
```

---

## 6. Yêu cầu Phi chức năng (Non-Functional Requirements)

*   **Đồng bộ dữ liệu (Data Consistency):** Đạt mức tuyệt đối (100%). Không chấp nhận trạng thái Eventual Consistency (Nhất quán cuối) cho hệ thống lõi ví điện tử.
*   **Xử lý lỗi (Exception Handling):** Bắt (Catch) các lỗi `PessimisticLockingFailureException` (nếu timeout khi đợi khóa) và `DataIntegrityViolationException` (nếu trùng Idempotency Key) ở tầng Global Exception Handler để trả về HTTP Status phù hợp thay vì sập hệ thống.
*   **Hiệu năng (Performance):** Đảm bảo API chuyển tiền phản hồi dưới 200ms trong điều kiện bình thường (Nhờ vào việc thiết lập Index đúng chuẩn, giảm thiểu chi phí Disk I/O). Dưới tải nặng, thời gian chờ lấy khóa (Lock timeout) được thiết lập tối đa 3 giây để tránh làm cạn kiệt Connection Pool.