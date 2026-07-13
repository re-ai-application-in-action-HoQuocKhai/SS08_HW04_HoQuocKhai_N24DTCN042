# BÀI 4: Thực hành Viết Unit Test

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

## 1. Phác thảo kịch bản kiểm thử biên (Test Cases)
- **TransactionParser:**
  1. Chuỗi JSON rỗng/null -> Phải xử lý êm đẹp và trả về List rỗng.
  2. Chuỗi JSON bị hỏng định dạng hoàn toàn (vỡ ngoặc) -> Bắt Exception, log lỗi, trả về List rỗng.
  3. Chuỗi JSON có 2 dòng đúng, 1 dòng sai số tiền (âm) -> Bỏ qua dòng âm, trả về List 2 phần tử hợp lệ.
- **LedgerBalanceCalculator:**
  1. Danh sách đầu vào `null` hoặc rỗng -> Trả về `0.0`.
  2. Lọc chi nhánh đúng, loại bỏ các tài khoản bị `null` hoặc số dư âm -> Đảm bảo tính tổng chính xác.
  3. Kiểm tra cờ `activeOnly = true`: Chỉ tính tài khoản "ACTIVE", phớt lờ tài khoản "INACTIVE".

## 2. Nội dung Prompt kiểm thử logic do tôi thiết kế
```text
Hãy đóng vai trò là một Senior QA Engineer chuyên nghiệp. Tôi chuẩn bị triển khai ứng dụng lên UAT nên cần một bộ Unit Test toàn diện bằng JUnit 5 và Mockito cho 2 class `TransactionParser` và `LedgerBalanceCalculator`.

[Yêu cầu Kịch bản - Test Cases]:
- Đối với `TransactionParser`: Kiểm thử chuỗi JSON rỗng/null, chuỗi JSON bị hỏng định dạng hoàn toàn, chuỗi JSON có chứa 1 dòng số tiền âm trộn với dòng hợp lệ (để kiểm tra xem nó có skip dòng lỗi mà giữ dòng đúng không).
- Đối với `LedgerBalanceCalculator`: Kiểm thử danh sách đầu vào bị null, danh sách chứa các tài khoản null, số dư âm, và đặc biệt kiểm chứng tính đúng đắn khi cờ `activeOnly=true`.

[Ràng buộc kỹ thuật]: 
Sử dụng đầy đủ các annotation `@Mock`, `@InjectMocks`, `@ExtendWith(MockitoExtension.class)`. Mã nguồn phải đáp ứng chuẩn Clean Code và CÓ COMMENT giải thích chi tiết ý đồ của từng Test Case bằng tiếng Việt.
```

## 3. Minh chứng chạy thực tế (Log phản hồi từ AI)

```text
Dưới đây là bộ Unit Test hoàn chỉnh được thiết kế theo đúng chuẩn Coverage cao của Senior QA:

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Spy;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

@ExtendWith(MockitoExtension.class)
public class ApplicationLogicTests {

    // ----------------------------------------------------
    // TEST CHO TRANSACTION PARSER
    // Dùng @Spy để khởi tạo ObjectMapper thực tế thay vì mock 100%
    // ----------------------------------------------------
    @Spy
    private ObjectMapper objectMapper = new ObjectMapper();

    @InjectMocks
    private TransactionParser transactionParser;

    @Test
    public void testParseTransactions_EmptyOrNullJson_ShouldReturnEmptyList() {
        // Kiểm thử JSON rỗng, hàm phải xử lý mượt mà và trả về list rỗng
        List<TransactionParser.TransactionDTO> resultNull = transactionParser.parseTransactions(null);
        List<TransactionParser.TransactionDTO> resultEmpty = transactionParser.parseTransactions("   ");
        
        assertTrue(resultNull.isEmpty(), "JSON null phải trả về list rỗng");
        assertTrue(resultEmpty.isEmpty(), "JSON rỗng phải trả về list rỗng");
    }

    @Test
    public void testParseTransactions_MalformedJson_ShouldReturnEmptyList() {
        // JSON bị vỡ cấu trúc (thiếu ngoặc)
        String malformedJson = "[{ \"id\": \"T1\" ";
        List<TransactionParser.TransactionDTO> result = transactionParser.parseTransactions(malformedJson);
        assertTrue(result.isEmpty(), "JSON hỏng định dạng phải bắt lỗi an toàn và trả về list rỗng");
    }

    @Test
    public void testParseTransactions_SkipNegativeAmount_ShouldReturnValidOnly() {
        // Có 1 giao dịch đúng, 1 giao dịch tiền âm (lỗi biên)
        String json = """
            [
                { "id": "T1", "amount": 500, "status": "SUCCESS" },
                { "id": "T2", "amount": -100, "status": "SUCCESS" }
            ]
            """;
            
        List<TransactionParser.TransactionDTO> result = transactionParser.parseTransactions(json);
        
        // KỲ VỌNG: Chỉ lấy được 1 dòng hợp lệ (T1), dòng T2 phải bị bỏ qua
        assertEquals(1, result.size());
        assertEquals("T1", result.get(0).id());
    }

    // ----------------------------------------------------
    // TEST CHO LEDGER BALANCE CALCULATOR
    // ----------------------------------------------------
    private LedgerBalanceCalculator calculator;

    @BeforeEach
    public void setup() {
        calculator = new LedgerBalanceCalculator();
    }

    @Test
    public void testCalculate_NullList_ShouldReturnZero() {
        // Ràng buộc null list
        assertEquals(0.0, calculator.calculateTotalBalance(null, "CN01", true));
    }

    @Test
    public void testCalculate_FilterActiveOnly_SkipNegatives_ShouldReturnCorrectTotal() {
        // Chuẩn bị Mock Data phức tạp
        Account a1 = new Account("CN01", "ACTIVE", 1000);   // Hợp lệ (1000)
        Account a2 = new Account("CN01", "INACTIVE", 500);  // Sai trạng thái
        Account a3 = new Account("CN01", "ACTIVE", -200);   // Số dư âm
        Account a4 = new Account("CN02", "ACTIVE", 2000);   // Khác chi nhánh
        
        List<Account> accounts = Arrays.asList(a1, a2, a3, null, a4);

        // Chạy hàm với cờ activeOnly = true
        double total = calculator.calculateTotalBalance(accounts, "CN01", true);

        // KỲ VỌNG: Chỉ tính tiền của a1 (1000). Các account khác bị loại.
        assertEquals(1000.0, total);
    }
}
```
```
