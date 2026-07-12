# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

## Đáp án lựa chọn

**Phương án B**

---

# Phân tích

Phương án **B** là lựa chọn tối ưu nhất vì prompt được thiết kế đầy đủ và rõ ràng, giúp AI hiểu chính xác yêu cầu ngay từ lần đầu. Prompt này đáp ứng đầy đủ **4 cấu phần kỹ thuật** (Input, Processing, Output, Language) và kết hợp **Dry-run Chain-of-Thought (CoT)** để giảm nguy cơ sinh mã nguồn sai.

## 1. Input (Đầu vào)

Prompt mô tả rõ:

- Đầu vào là **chuỗi XML**.
- Mỗi giao dịch gồm:
  - `<id>`
  - `<amount>`
  - `<status>`

Nhờ đó AI hiểu chính xác cấu trúc dữ liệu cần xử lý.

## 2. Processing (Xử lý)

Prompt quy định đầy đủ các bước xử lý:

- Phân tích XML bằng DOM hoặc SAX Parser.
- Kiểm tra:
  - `id` không được null hoặc rỗng.
  - `amount > 0`.
- Nếu dữ liệu không hợp lệ thì ném `InvalidTransactionException`.
- Nếu XML sai định dạng thì phải bắt ngoại lệ Parser/XML Parsing.

Điều này giúp AI tạo ra mã nguồn an toàn và đúng nghiệp vụ.

## 3. Output (Đầu ra)

Prompt xác định rõ:

```
List<TransactionDTO>
```

Trong đó:

```java
record TransactionDTO(
    String id,
    double amount,
    String status
)
```

AI sẽ sinh đúng kiểu dữ liệu mong muốn.

## 4. Language (Ngôn ngữ/Công nghệ)

Prompt yêu cầu:

- Java 17.
- DOM hoặc SAX Parser.
- Java record.

Không để AI tự lựa chọn công nghệ khác.

## 5. Dry-run Chain-of-Thought

Prompt yêu cầu AI:

1. Phân tích thuật toán bằng Pseudocode.
2. Dry-run với XML bị thiếu thẻ `</id>`.
3. Giải thích cách Parser phát hiện lỗi.
4. Sau đó mới sinh mã nguồn.

Quy trình này giúp AI suy luận theo từng bước và giảm nguy cơ bỏ sót lỗi logic.

---

# Phân tích các phương án còn lại

## Phương án A

Prompt quá ngắn.

Thiếu:

- Input cụ thể.
- Cấu trúc XML.
- Công nghệ Parser.
- Định nghĩa DTO.
- Dry-run.
- Kiểu dữ liệu đầu ra.

AI có thể hiểu sai yêu cầu hoặc sinh mã không đầy đủ.

## Phương án C

Có nhiều vấn đề:

- Đề cập Java Stream song song không phù hợp với XML Parsing.
- "Spring XML Reader" không phải lựa chọn chuẩn cho bài toán này.
- Bỏ qua các dòng lỗi làm mất dữ liệu.
- Tự động lưu Database ngoài yêu cầu đề bài.

Prompt dễ khiến AI sinh mã sai nghiệp vụ.

---

# Mã nguồn Java

```java
import org.w3c.dom.*;
import javax.xml.parsers.*;
import org.xml.sax.InputSource;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    public static List<TransactionDTO> parse(String xml)
            throws InvalidTransactionException {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            DocumentBuilderFactory factory =
                    DocumentBuilderFactory.newInstance();

            DocumentBuilder builder =
                    factory.newDocumentBuilder();

            Document document =
                    builder.parse(new InputSource(new StringReader(xml)));

            NodeList transactions =
                    document.getElementsByTagName("transaction");

            for (int i = 0; i < transactions.getLength(); i++) {

                Element element = (Element) transactions.item(i);

                String id =
                        element.getElementsByTagName("id")
                                .item(0)
                                .getTextContent();

                double amount =
                        Double.parseDouble(
                                element.getElementsByTagName("amount")
                                        .item(0)
                                        .getTextContent());

                String status =
                        element.getElementsByTagName("status")
                                .item(0)
                                .getTextContent();

                if (id == null || id.trim().isEmpty()) {
                    throw new InvalidTransactionException(
                            "Transaction id is empty.");
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException(
                            "Amount must be greater than zero.");
                }

                result.add(
                        new TransactionDTO(
                                id,
                                amount,
                                status));
            }

        } catch (InvalidTransactionException ex) {

            throw ex;

        } catch (Exception ex) {

            throw new InvalidTransactionException(
                    "Invalid XML format.",
                    ex);
        }

        return result;
    }
}
```

```java
public record TransactionDTO(
        String id,
        double amount,
        String status
) {
}
```

```java
public class InvalidTransactionException extends Exception {

    public InvalidTransactionException(String message) {
        super(message);
    }

    public InvalidTransactionException(
            String message,
            Throwable cause) {
        super(message, cause);
    }
}
```