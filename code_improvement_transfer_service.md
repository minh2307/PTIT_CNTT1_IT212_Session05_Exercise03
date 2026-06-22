# BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (QUY TRÌNH CẢI TIẾN ĐẦU RA - ROBUSTNESS & MAINTAINABILITY)
## TỐI ƯU HÓA HÀM CHUYỂN TIỀN LIÊN TÀI KHOẢN (ACCOUNT TRANSFER)

---

### I. PHÂN TÍCH LỖ HỔNG NGHIÊM TRỌNG CỦA MÃ NGUỒN BAN ĐẦU

Đoạn mã nguồn ban đầu của `AccountService` tồn tại các lỗ hổng nghiêm trọng ở cấp độ hệ thống lớn (Enterprise Production):

```java
public class AccountService {
    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {
        Account from = accountRepository.findById(fromAccountId).orElse(null);
        Account to = accountRepository.findById(toAccountId).orElse(null);
       
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);
       
        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

1.  **Thiếu Quản lý Giao dịch (No Transaction Management):**
    *   *Rủi ro:* Hàm không được đánh dấu `@Transactional`. Nếu xảy ra lỗi kết nối Database hoặc server sập giữa thời điểm `accountRepository.save(from)` và `accountRepository.save(to)`, tài khoản gửi đã bị trừ tiền nhưng tài khoản nhận vẫn chưa được cộng tiền. Hệ thống bị mất cân đối tài chính, vi phạm nghiêm trọng tính nguyên tử (Atomicity) trong ACID.
2.  **Lỗi Null Pointer Exception (NPE) tiềm tàng:**
    *   *Rủi ro:* Hàm sử dụng `.orElse(null)` khi truy vấn từ Repository. Nếu `fromAccountId` hoặc `toAccountId` không tồn tại trong DB, các biến `from` hoặc `to` sẽ mang giá trị `null`. Khi thực hiện `from.getBalance()`, chương trình sẽ ném ra `NullPointerException` ngay lập tức và gây sập luồng xử lý API.
3.  **Thiếu kiểm tra tính hợp lệ của dữ liệu đầu vào (Missing Input Validation):**
    *   *Rủi ro:*
        *   Không kiểm tra số tiền chuyển (`amount`): Có thể là số âm hoặc bằng 0. Nếu `amount < 0`, hành động chuyển tiền thực chất sẽ biến thành rút tiền từ tài khoản nhận và cộng tiền cho tài khoản gửi một cách trái phép.
        *   Không kiểm tra trùng lặp: Cho phép gửi tiền tới chính tài khoản của mình (`fromAccountId.equals(toAccountId)`), gây lãng phí tài nguyên và có thể tạo ra lỗi logic trong ghi nhận giao dịch.
4.  **Thiếu kiểm tra điều kiện nghiệp vụ (Business Rule Validation):**
    *   *Rủi ro:* Không kiểm tra số dư hiện tại của tài khoản gửi có đủ hay không. Nếu số dư nhỏ hơn số tiền chuyển, tài khoản sẽ rơi vào tình trạng số dư âm (`balance < 0`), điều này thường không được phép đối với tài khoản thanh toán thông thường.
5.  **Sai số khi sử dụng kiểu dữ liệu `double`:**
    *   *Rủi ro:* Kiểu số thực `double` lưu trữ theo dạng dấu phẩy động nhị phân (IEEE 754), gây ra sai số làm tròn trong các phép toán cộng trừ tiền tệ (ví dụ: `0.1 + 0.2 = 0.30000000000000004`). Với hệ thống ngân hàng, việc sai lệch dù chỉ 1 đồng cũng là không thể chấp nhận được. Bắt buộc phải dùng `BigDecimal` hoặc kiểu số nguyên (Cents/VND).
6.  **Thiếu Xử lý Ngoại lệ (No Custom Exception Handling):**
    *   *Rủi ro:* Không ném ra các ngoại lệ nghiệp vụ cụ thể. Khi có lỗi, hệ thống chỉ ném ra lỗi Runtime mặc định khiến tầng Controller không thể ánh xạ chính xác mã lỗi HTTP trả về cho người dùng (ví dụ: trả về `404 Not Found` khi không tìm thấy tài khoản, hoặc `400 Bad Request` khi không đủ số dư).
7.  **Thiếu Ghi nhật ký (No Logging):**
    *   *Rủi ro:* Không có bất kỳ log nào ghi nhận thông tin giao dịch (`Who`, `Whom`, `How much`, `When`, `Status`). Khi xảy ra tranh chấp hoặc lỗi hệ thống, việc kiểm toán (Audit) và điều tra sự cố là bất khả thi.

---

### II. THIẾT KẾ CHUỖI PROMPT CẢI TIẾN ĐẦU RA (3 VÒNG LIÊN TIẾP)

Để tối ưu hóa mã nguồn trên thông qua AI một cách an toàn và có kiểm soát, chúng ta thiết kế 3 lượt Prompt liên tiếp tương ứng với 3 vòng nâng cấp:

#### Lượt 1: Vòng 1 (Robustness - Tăng cường tính chống chịu lỗi)
> **Prompt Lượt 1:**
> "Hãy đóng vai trò là một Senior Java Developer. Tôi có một hàm chuyển tiền `transfer` trong lớp `AccountService` cần được cải tiến để đảm bảo tính an toàn chống lỗi (Robustness). 
> Yêu cầu bạn nâng cấp hàm này với các ràng buộc sau:
> 1. Thay đổi kiểu dữ liệu của số dư tài khoản và số tiền giao dịch (`amount`) từ `double` sang `BigDecimal` để tránh sai số tiền tệ.
> 2. Thực hiện kiểm tra null cho tài khoản gửi và tài khoản nhận. Nếu không tồn tại tài khoản, hãy ném ra `AccountNotFoundException` (Custom Exception).
> 3. Kiểm tra số tiền chuyển: Nếu `amount` nhỏ hơn hoặc bằng 0, ném ra `InvalidTransferAmountException` (Custom Exception).
> 4. Kiểm tra số dư tài khoản gửi: Nếu số dư hiện tại nhỏ hơn số tiền chuyển, ném ra `InsufficientBalanceException` (Custom Exception).
> 5. Kiểm tra trường hợp tài khoản gửi trùng với tài khoản nhận, nếu trùng hãy ném ra `InvalidTransferException`.
> Hãy định nghĩa sơ bộ các Custom Exception này và cập nhật lại code của hàm `transfer`."

#### Lượt 2: Vòng 2 (Maintainability/Clean Code - Dễ bảo trì và làm sạch code)
> **Prompt Lượt 2 (Dựa trên kết quả Vòng 1):**
> "Hãy tiếp tục cải tiến lớp `AccountService` ở vòng 1 để đạt các tiêu chuẩn dễ bảo trì (Maintainability) và Clean Code:
> 1. Áp dụng quản lý giao dịch `@Transactional(rollbackFor = Exception.class)` từ Spring Framework để đảm bảo tính ACID (đặc biệt là tính nguyên tử - Atomicity). Giải thích ngắn gọn cơ chế rollback khi xảy ra lỗi.
> 2. Tích hợp thư viện Lombok bằng cách sử dụng `@RequiredArgsConstructor` để tự động inject dependency `AccountRepository` qua Constructor Injection (thay vì inject thủ công).
> 3. Tích hợp thư viện Slf4j của Lombok bằng cách sử dụng annotation `@Slf4j` để thực hiện ghi log đầy đủ thông tin: bắt đầu chuyển tiền, thông tin tài khoản gửi/nhận, số tiền, ghi log cảnh báo khi xảy ra lỗi nghiệp vụ (như không đủ số dư) và ghi log thông báo khi giao dịch thành công."

#### Lượt 3: Vòng 3 (Context-specific Tuning - Tối ưu hóa đầu ra theo ngữ cảnh ứng dụng)
> **Prompt Lượt 3 (Dựa trên kết quả Vòng 2):**
> "Bây giờ, hãy thực hiện tinh chỉnh cuối cùng để khớp với ngữ cảnh vận hành của dự án:
> 1. Thay vì kiểu trả về của hàm `transfer` là `void`, hãy tạo một đối tượng trả về chuẩn tên là `TransactionResult` (chứa các trường: `transactionId` sinh ngẫu nhiên dạng UUID, `status` dạng Enum [SUCCESS, FAILED], `timestamp`, `fromAccountId`, `toAccountId`, `amount`, và `message`).
> 2. Viết một lớp Unit Test sử dụng JUnit 5 và Mockito để kiểm thử cho hàm `transfer` này. Hãy tập trung viết TestCase cho trường hợp chuyển tiền thất bại do tài khoản gửi không đủ số dư, kiểm chứng rằng exception `InsufficientBalanceException` được ném ra và hàm `save` của repository không bao giờ được gọi sau đó."

---

### III. MÃ NGUỒN JAVA VÀ JUNIT TEST ĐÃ TỐI ƯU (KẾT QUẢ VÒNG 3)

#### 1. Các Class Custom Exception nghiệp vụ:
```java
package com.bank.service.exception;

public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) {
        super(message);
    }
}

package com.bank.service.exception;

public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}

package com.bank.service.exception;

public class InvalidTransferAmountException extends RuntimeException {
    public InvalidTransferAmountException(String message) {
        super(message);
    }
}

package com.bank.service.exception;

public class InvalidTransferException extends RuntimeException {
    public InvalidTransferException(String message) {
        super(message);
    }
}
```

#### 2. Định nghĩa Enum trạng thái và Class TransactionResult:
```java
package com.bank.service.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public enum TransactionStatus {
    SUCCESS, FAILED
}

package com.bank.service.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

public record TransactionResult(
        String transactionId,
        TransactionStatus status,
        LocalDateTime timestamp,
        Long fromAccountId,
        Long toAccountId,
        BigDecimal amount,
        String message
) {
    public static TransactionResult success(Long from, Long to, BigDecimal amount, String msg) {
        return new TransactionResult(
                UUID.randomUUID().toString(),
                TransactionStatus.SUCCESS,
                LocalDateTime.now(),
                from,
                to,
                amount,
                msg
        );
    }
}
```

#### 3. Thực thể Account rút gọn (`Account.java`):
```java
package com.bank.domain;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import java.math.BigDecimal;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Account {
    private Long id;
    private BigDecimal balance;
}
```

#### 4. Lớp AccountService đã tối ưu hóa hoàn chỉnh (`AccountService.java`):
```java
package com.bank.service;

import com.bank.domain.Account;
import com.bank.repository.AccountRepository;
import com.bank.service.dto.TransactionResult;
import com.bank.service.exception.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    /**
     * Thực hiện chuyển tiền bất đồng bộ giữa hai tài khoản ngân hàng.
     * Transaction đảm bảo tính ACID, tự động rollback khi có bất cứ Exception nào xảy ra.
     */
    @Transactional(rollbackFor = Exception.class)
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        log.info("Bắt đầu giao dịch chuyển tiền: Từ Tài khoản {} -> Đến Tài khoản {}, Số tiền: {} VND", 
                fromAccountId, toAccountId, amount);

        // 1. Kiểm tra tính hợp lệ của số tiền giao dịch
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Giao dịch thất bại: Số tiền chuyển {} không hợp lệ.", amount);
            throw new InvalidTransferAmountException("Số tiền chuyển khoản phải lớn hơn 0.");
        }

        // 2. Kiểm tra tài khoản tự gửi cho chính mình
        if (fromAccountId.equals(toAccountId)) {
            log.warn("Giao dịch thất bại: Tài khoản nguồn trùng tài khoản đích: {}", fromAccountId);
            throw new InvalidTransferException("Không thể chuyển tiền đến chính tài khoản của mình.");
        }

        // 3. Tìm kiếm tài khoản và kiểm tra sự tồn tại (Tránh NullPointerException)
        Account fromAccount = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> {
                    log.warn("Giao dịch thất bại: Không tìm thấy tài khoản nguồn ID: {}", fromAccountId);
                    return new AccountNotFoundException("Không tìm thấy tài khoản nguồn.");
                });

        Account toAccount = accountRepository.findById(toAccountId)
                .orElseThrow(() -> {
                    log.warn("Giao dịch thất bại: Không tìm thấy tài khoản đích ID: {}", toAccountId);
                    return new AccountNotFoundException("Không tìm thấy tài khoản đích.");
                });

        // 4. Kiểm tra số dư tài khoản gửi
        if (fromAccount.getBalance().compareTo(amount) < 0) {
            log.warn("Giao dịch thất bại: Tài khoản nguồn ID {} có số dư không đủ (Hiện tại: {}, Yêu cầu: {})",
                    fromAccountId, fromAccount.getBalance(), amount);
            throw new InsufficientBalanceException("Số dư tài khoản không đủ để thực hiện giao dịch.");
        }

        // 5. Thực hiện trừ tiền ở tài khoản nguồn và cộng tiền ở tài khoản đích
        fromAccount.setBalance(fromAccount.getBalance().subtract(amount));
        toAccount.setBalance(toAccount.getBalance().add(amount));

        // 6. Cập nhật trạng thái xuống database
        accountRepository.save(fromAccount);
        accountRepository.save(toAccount);

        log.info("Giao dịch chuyển tiền thành công! Từ {} -> {} | Số tiền: {} VND. Số dư mới tài khoản gửi: {} VND",
                fromAccountId, toAccountId, amount, fromAccount.getBalance());

        return TransactionResult.success(fromAccountId, toAccountId, amount, "Chuyển tiền thành công.");
    }
}
```

#### 5. Lớp Unit Test viết bằng JUnit 5 và Mockito (`AccountServiceTest.java`):
```java
package com.bank.service;

import com.bank.domain.Account;
import com.bank.repository.AccountRepository;
import com.bank.service.exception.InsufficientBalanceException;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    @DisplayName("Chuyển tiền thất bại do tài khoản nguồn không đủ số dư - Phải ném Exception và không lưu Database")
    void transfer_Failed_DueToInsufficientBalance() {
        // Arrange (Chuẩn bị dữ liệu giả lập)
        Long fromId = 1L;
        Long toId = 2L;
        BigDecimal transferAmount = new BigDecimal("5000000"); // Chuyển 5 triệu VND
        
        // Tài khoản nguồn chỉ có 2 triệu VND (Không đủ số dư)
        Account fromAccount = new Account(fromId, new BigDecimal("2000000"));
        Account toAccount = new Account(toId, new BigDecimal("10000000"));

        when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

        // Act & Assert (Thực thi hành động và kiểm chứng Exception)
        assertThrows(InsufficientBalanceException.class, () -> {
            accountService.transfer(fromId, toId, transferAmount);
        });

        // Kiểm chứng rằng phương thức save của repository không bao giờ được gọi đối với bất kỳ tài khoản nào
        verify(accountRepository, never()).save(any(Account.class));
    }
}
```
