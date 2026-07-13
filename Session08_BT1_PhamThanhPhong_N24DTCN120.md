# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích các trường hợp biên xảy ra khi đọc chuỗi JSON từ hệ thống cũ

Khi tích hợp dữ liệu với các hệ thống Core Banking cũ, chuỗi dữ liệu JSON thô nhận được thường không đồng nhất và dễ phát sinh nhiều lỗi biên nghiêm trọng:

1. **Lỗi định dạng JSON (JSON Syntax Error):** Chuỗi JSON thô bị thiếu dấu đóng ngoặc `}`, thiếu dấu phẩy `,` hoặc bị cắt cụt giữa chừng trong quá trình truyền tải.
2. **Thiếu trường dữ liệu bắt buộc (Missing fields / Null values):** Một số bản ghi không có thuộc tính `id` (bị null hoặc rỗng), hoặc thiếu trường `amount`.
3. **Sai lệch kiểu dữ liệu (Data Type Mismatch):** Số tiền `amount` đáng lẽ phải là số nhưng lại được gửi dưới dạng chuỗi chữ (ví dụ: `"abc"`, `"none"`) hoặc chứa ký tự đặc biệt tiền tệ (ví dụ: `"$1,000"`).
4. **Vi phạm quy tắc nghiệp vụ biên:** Số tiền giao dịch nhỏ hơn hoặc bằng 0 (số âm hoặc bằng 0 là phi lý đối với giao dịch chuyển tiền), hoặc trạng thái `status` chứa các giá trị lạ chưa được chuẩn hóa (ví dụ: `"PROCESSING"`, `"PENDING"`, `"UNKNOWN"`).
5. **Sai định dạng ngày tháng (Date parsing error):** Chuỗi ngày tháng `transactionDate` không tuân theo chuẩn ISO-8601 (ví dụ gửi dạng `"13/07/2026"` hoặc `"2026/07/13 07:00:00"` thay vì `"yyyy-MM-dd'T'HH:mm:ss"`).

---

## 2. Nội dung Prompt tối ưu thiết kế (4 cấu phần + CoT)

```text
Hãy đóng vai trò là một Senior Java Developer. Nhiệm vụ của bạn là viết một lớp Java 17 có tên là `TransactionParser` để phân tích và chuẩn hóa danh sách giao dịch tài chính từ một chuỗi JSON thô (Raw JSON string) được cung cấp bởi hệ thống cũ.

Yêu cầu chi tiết:
1. **Đầu vào (Input):** Một chuỗi JSON đại diện cho mảng các đối tượng giao dịch, mỗi đối tượng gồm các trường: `id` (String), `amount` (chuỗi hoặc số), `status` (String), và `transactionDate` (chuỗi ngày tháng). Chuỗi này có thể chứa các bản ghi lỗi biên như: thiếu ID, sai định dạng ngày tháng, số tiền không phải số hoặc số tiền âm.
2. **Đầu ra (Output):** Trả về đối tượng `List<TransactionDTO>` trong đó `TransactionDTO` được định nghĩa là một Java 17 record gồm các trường: `String id`, `BigDecimal amount`, `String status`, và `LocalDateTime localDateTime`.
3. **Logic xử lý & Ràng buộc (Constraints):**
   - Sử dụng thư viện Jackson `ObjectMapper` của Spring Boot để chuyển đổi dữ liệu.
   - Kiểm duyệt các điều kiện biên nghiệp vụ: số tiền `amount` phải lớn hơn 0, `status` bắt buộc phải là "SUCCESS" hoặc "FAILED".
   - Nếu bất kỳ dòng nào gặp lỗi (như lỗi định dạng JSON của dòng đó, thiếu id, sai định dạng ngày tháng, sai nghiệp vụ biên), hệ thống phải bỏ qua bản ghi lỗi đó, ghi log cảnh báo chi tiết và tiếp tục xử lý các bản ghi tiếp theo mà không làm sập toàn bộ tiến trình.
4. **Quy trình Dry-run CoT (Chain-of-thought):**
   - Đừng viết code ngay. Hãy phác thảo luồng xử lý bằng mã giả (Pseudocode) trước.
   - Giải thích cách chương trình sẽ đối phó với dòng giao dịch lỗi cụ thể sau: `{"id": "TX99", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-07-13T07:00:00"}`.
   - Cuối cùng, cung cấp mã nguồn Java 17 hoàn chỉnh.
```

---

## 3. Minh chứng chạy thực tế - Phản hồi từ AI

### Phản hồi từ AI:

> ### Bước 1: Phác thảo thuật toán bằng mã giả (Pseudocode)
```text
Hàm parseTransactions(rawJsonString):
    Khởi tạo danh sách List<TransactionDTO> kết quả
    Nếu rawJsonString null hoặc trống:
        Trả về danh sách rỗng

    Thử (Try):
        Đọc rawJsonString thành JsonNode (Mảng các Node) bằng Jackson ObjectMapper
        Với mỗi transactionNode trong JsonNode:
            Thử (Try):
                Đọc trường "id" -> kiểm tra rỗng -> nếu rỗng, ném Exception
                Đọc trường "amount" -> chuyển thành BigDecimal -> nếu <= 0, ném Exception
                Đọc trường "status" -> nếu khác SUCCESS và FAILED -> ném Exception
                Đọc trường "transactionDate" -> parse thành LocalDateTime -> nếu lỗi, ném Exception
                
                Tạo TransactionDTO record mới và thêm vào danh sách kết quả
            Bắt lỗi (Catch) các Exception cục bộ của dòng hiện tại:
                Ghi nhận log.warn chi tiết lỗi của dòng (ví dụ: thiếu ID, sai định dạng số)
                Tiếp tục vòng lặp (continue) sang node tiếp theo
    Bắt lỗi (Catch) JsonProcessingException toàn cục:
        Ghi log.error lỗi cú pháp JSON nghiêm trọng của chuỗi đầu vào
        Ném ngoại lệ toàn cục hoặc trả về kết quả phần đã đọc được
    Trả về danh sách kết quả
```

> ### Bước 2: Chạy thử bằng tay (Dry-run) với dòng dữ liệu lỗi
> **Dữ liệu chạy thử:** `{"id": "TX99", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-07-13T07:00:00"}`
> **Diễn tiến luồng chạy:**
> 1. Trình phân tích `ObjectMapper` đọc dòng JSON này thành một `JsonNode` hợp lệ (không lỗi cú pháp JSON thô).
> 2. Vòng lặp duyệt đến Node này:
>    - Đọc `id` = `"TX99"` (Hợp lệ, không null/rỗng).
>    - Đọc `amount` = `"abc"`. Khi chương trình cố gắng chuyển đổi chuỗi `"abc"` sang `BigDecimal` bằng cách gọi `new BigDecimal("abc")`, Java sẽ ngay lập tức ném ra ngoại lệ `NumberFormatException`.
> 3. Khối lệnh `catch (Exception e)` cục bộ bên trong vòng lặp bắt được ngoại lệ `NumberFormatException` này.
> 4. Chương trình gọi `log.warn("[Dòng lỗi] Bỏ qua giao dịch ID TX99 do số tiền không đúng định dạng số: abc")`.
> 5. Khối catch xử lý xong, vòng lặp chuyển sang bản ghi tiếp theo trong mảng JSON. Tiến trình chính không bị sập.

---

### Bước 3: Mã nguồn Java 17 hoàn chỉnh

#### 1. Định nghĩa Java 17 DTO Record: `TransactionDTO.java`
```java
package com.example.securebank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
    String id, 
    BigDecimal amount, 
    String status, 
    LocalDateTime localDateTime
) {}
```

#### 2. Lớp xử lý Parser: `TransactionParser.java`
```java
package com.example.securebank.parser;

import com.example.securebank.dto.TransactionDTO;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import lombok.extern.slf4j.Slf4j;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private static final ObjectMapper objectMapper = new ObjectMapper()
            .registerModule(new JavaTimeModule()); // Đăng ký module để hỗ trợ Java 8 Date/Time API

    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE_TIME;
    private static final String STATUS_SUCCESS = "SUCCESS";
    private static final String STATUS_FAILED = "FAILED";

    /**
     * Phân tích chuỗi JSON thô và ánh xạ thành danh sách TransactionDTO.
     * Tự động bỏ qua các bản ghi lỗi và ghi log cảnh báo.
     *
     * @param rawJson Mảng JSON giao dịch dưới dạng String
     * @return List<TransactionDTO> Danh sách giao dịch hợp lệ sau chuẩn hóa
     */
    public static List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.trim().isEmpty()) {
            log.warn("Chuỗi JSON đầu vào trống. Trả về danh sách rỗng.");
            return validTransactions;
        }

        try {
            // Đọc toàn bộ chuỗi JSON dưới dạng cây Node
            JsonNode rootNode = objectMapper.readTree(rawJson);
            
            if (!rootNode.isArray()) {
                log.error("Cấu trúc JSON đầu vào không phải là một mảng (Array).");
                return validTransactions;
            }

            int index = 0;
            for (JsonNode node : rootNode) {
                index++;
                try {
                    // 1. Trích xuất và kiểm tra ID giao dịch
                    JsonNode idNode = node.get("id");
                    if (idNode == null || idNode.asText().trim().isEmpty()) {
                        throw new IllegalArgumentException("Mã giao dịch (id) bị thiếu hoặc rỗng.");
                    }
                    String id = idNode.asText().trim();

                    // 2. Trích xuất và kiểm tra Số tiền (amount)
                    JsonNode amountNode = node.get("amount");
                    if (amountNode == null) {
                        throw new IllegalArgumentException("Trường số tiền (amount) bị thiếu.");
                    }
                    
                    BigDecimal amount;
                    try {
                        amount = new BigDecimal(amountNode.asText().trim());
                    } catch (NumberFormatException e) {
                        throw new IllegalArgumentException("Số tiền không đúng định dạng số: " + amountNode.asText());
                    }

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        throw new IllegalArgumentException("Số tiền giao dịch phải lớn hơn 0. Giá trị nhận được: " + amount);
                    }

                    // 3. Trích xuất và kiểm tra Trạng thái (status)
                    JsonNode statusNode = node.get("status");
                    if (statusNode == null) {
                        throw new IllegalArgumentException("Trường trạng thái (status) bị thiếu.");
                    }
                    String status = statusNode.asText().trim().toUpperCase();
                    if (!STATUS_SUCCESS.equals(status) && !STATUS_FAILED.equals(status)) {
                        throw new IllegalArgumentException("Trạng thái không hợp lệ: " + status);
                    }

                    // 4. Trích xuất và kiểm tra Ngày giao dịch (transactionDate)
                    JsonNode dateNode = node.get("transactionDate");
                    if (dateNode == null) {
                        throw new IllegalArgumentException("Trường ngày giao dịch (transactionDate) bị thiếu.");
                    }
                    
                    LocalDateTime transactionDate;
                    try {
                        transactionDate = LocalDateTime.parse(dateNode.asText().trim(), DATE_FORMATTER);
                    } catch (DateTimeParseException e) {
                        throw new IllegalArgumentException("Ngày giao dịch sai định dạng ISO-8601: " + dateNode.asText());
                    }

                    // Đưa bản ghi hợp lệ vào danh sách
                    validTransactions.add(new TransactionDTO(id, amount, status, transactionDate));

                } catch (IllegalArgumentException e) {
                    // Log cảnh báo chi tiết cho từng dòng lỗi và tiếp tục đọc các dòng tiếp theo
                    log.warn("[Dòng lỗi #{}] Bỏ qua giao dịch do vi phạm kiểm duyệt: {}", index, e.getMessage());
                }
            }

        } catch (JsonProcessingException e) {
            // Lỗi cú pháp JSON toàn cục nghiêm trọng
            log.error("Lỗi cú pháp chuỗi JSON đầu vào không thể phân tích: {}", e.getMessage(), e);
        }

        return validTransactions;
    }
}
```
