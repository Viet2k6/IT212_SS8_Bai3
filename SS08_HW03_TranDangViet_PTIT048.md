# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

### 1.1. Tên biến không rõ nghĩa

Các tên biến:

```java
list
a
calc
```

không phản ánh rõ ý nghĩa nghiệp vụ.

Ví dụ:

```java
public double calc(List<Account> list, String branch, boolean activeOnly)
```

Nên đổi thành:

```java
calculateTotalBalance(
    List<Account> accounts,
    String branchCode,
    boolean activeOnly
)
```

để dễ hiểu hơn.

---

### 1.2. If-Else lồng nhau quá sâu

Đoạn code chứa nhiều tầng điều kiện:

```java
if (list != null) {
    for (...) {
        if (a != null) {
            if (...) {
                if (...) {
                    if (...) {
                        ...
                    }
                }
            }
        }
    }
}
```

Vấn đề:

- Khó đọc.
- Khó bảo trì.
- Khó debug.
- Tăng độ phức tạp Cyclomatic Complexity.

---

### 1.3. Thiếu Guard Clauses

Code kiểm tra điều kiện theo kiểu lồng nhau thay vì loại bỏ sớm các trường hợp không hợp lệ.

Ví dụ:

```java
if (a != null) {
   ...
}
```

nên thay bằng:

```java
if (a == null) {
    continue;
}
```

---

### 1.4. Không sử dụng Stream API

Java 17 hỗ trợ Stream API giúp:

- Ngắn gọn hơn.
- Dễ đọc hơn.
- Dễ bảo trì hơn.

---

### 1.5. Không có Logging

Không có bất kỳ log nào để:

- Theo dõi số lượng tài khoản xử lý.
- Theo dõi tổng số dư.
- Hỗ trợ điều tra sự cố.

---

### 1.6. Thiếu ngữ cảnh Spring Boot

Nếu đây là service chỉ đọc dữ liệu:

```java
@Transactional(readOnly = true)
```

sẽ giúp:

- Tối ưu transaction.
- Tăng hiệu năng.
- Thể hiện rõ ý đồ nghiệp vụ.

---

## 2. Refinement Chain

### Vòng 1 - Robustness & Clean Code

```text
Hãy đóng vai trò là Senior Java Developer.

Refactor đoạn code LedgerBalanceCalculator theo các yêu cầu:

1. Loại bỏ toàn bộ cấu trúc if-else lồng nhau sâu.
2. Áp dụng Guard Clauses hoặc Return Early.
3. Đổi tên biến theo chuẩn Clean Code.
4. Tăng khả năng đọc hiểu của mã nguồn.
5. Không thay đổi nghiệp vụ hiện tại.
6. Giải thích các thay đổi đã thực hiện.

Chỉ tập trung vào Clean Code và Robustness.
Chưa sử dụng Stream API.
Chưa thêm logging.
```

---

### Vòng 2 - Maintainability & OOP

```text
Tiếp tục cải tiến phiên bản ở Vòng 1.

Yêu cầu:

1. Sử dụng Java 17 Stream API.
2. Loại bỏ vòng lặp for truyền thống nếu phù hợp.
3. Giữ nguyên nghiệp vụ tính tổng số dư.
4. Tăng khả năng bảo trì (Maintainability).
5. Nếu class hoạt động trong Spring Boot thì thêm:

@Transactional(readOnly = true)

6. Giải thích lợi ích của việc sử dụng Stream API.

Chưa thêm logging.
```

---

### Vòng 3 - Logging & Context Tuning

```text
Tiếp tục cải tiến phiên bản ở Vòng 2.

Yêu cầu:

1. Tích hợp Lombok.
2. Sử dụng @Slf4j.
3. Log số lượng tài khoản được duyệt qua.
4. Log tổng số dư tính được.
5. Sử dụng log.info().
6. Không thay đổi nghiệp vụ.
7. Sinh mã nguồn Java hoàn chỉnh cuối cùng theo chuẩn Production-ready.

Trả lời gồm:

A. Giải thích cải tiến

B. Mã nguồn cuối cùng
```

---

## 3. Minh chứng chạy thực tế

### Prompt gửi AI (Vòng 3)

```text
Tiếp tục cải tiến phiên bản ở Vòng 2.

Yêu cầu:

1. Tích hợp Lombok.
2. Sử dụng @Slf4j.
3. Log số lượng tài khoản được duyệt qua.
4. Log tổng số dư tính được.
5. Sử dụng log.info().
6. Không thay đổi nghiệp vụ.
7. Sinh mã nguồn Java hoàn chỉnh cuối cùng theo chuẩn Production-ready.
```

---

## Phản hồi của AI

### A. Giải thích cải tiến

```text
Đã loại bỏ hoàn toàn cấu trúc if-else lồng nhau.

Sử dụng Stream API để lọc dữ liệu và tính tổng số dư.

Đổi tên biến rõ nghĩa theo chuẩn Clean Code.

Thêm @Transactional(readOnly = true)
để tối ưu hiệu năng trong Spring Boot.

Tích hợp Lombok @Slf4j.

Ghi log:

- Tổng số tài khoản đầu vào.
- Tổng số dư cuối cùng.

Mã nguồn ngắn gọn hơn, dễ bảo trì hơn và phù hợp môi trường production.
```

### B. LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(
            List<Account> accounts,
            String branchCode,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {

            log.info(
                    "No accounts found for processing"
            );

            return 0;
        }

        log.info(
                "Processing {} accounts",
                accounts.size()
        );

        double totalBalance = accounts.stream()

                .filter(Objects::nonNull)

                .filter(account ->
                        branchCode.equals(
                                account.getBranch()
                        ))

                .filter(account ->
                        !activeOnly
                        || "ACTIVE".equals(
                                account.getStatus()
                        ))

                .filter(account ->
                        account.getBalance() > 0)

                .mapToDouble(
                        Account::getBalance
                )

                .sum();

        log.info(
                "Total balance calculated: {}",
                totalBalance
        );

        return totalBalance;
    }
}
```

---

## Kết luận

Sau 3 vòng Refinement Chain, mã nguồn đã được cải thiện theo các tiêu chí:

- Áp dụng Guard Clauses.
- Loại bỏ if-else lồng nhau sâu.
- Đặt tên biến rõ nghĩa.
- Sử dụng Java 17 Stream API.
- Tích hợp Spring Transaction Management.
- Tích hợp Lombok và Logging.
- Đạt tiêu chuẩn Production-ready và dễ bảo trì trong môi trường doanh nghiệp.
