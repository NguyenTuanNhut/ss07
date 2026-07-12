Bạn hãy đóng vai trò là một Java Debugger có nhiều năm kinh nghiệm về Spring Boot và Java Core.

Bối cảnh:
Tôi gặp lỗi NullPointerException khi chạy lớp PaymentProcessor. Hãy phân tích dựa trên mã nguồn và Stack Trace dưới đây.

Mã nguồn:

```java
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}
```

Stack Trace:

```text
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)
```

Yêu cầu:
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi.
2. Chỉ rõ dòng mã gây lỗi.
3. Đề xuất cách sửa an toàn nhất bằng cách khởi tạo Map bằng ConcurrentHashMap.
4. Không phá vỡ tính bao đóng (Encapsulation), không chuyển thuộc tính thành public.
5. Trả về mã nguồn Java hoàn chỉnh sau khi sửa và giải thích ngắn gọn từng thay đổi.