Bạn hãy đóng vai trò là một Java Senior Developer có nhiều kinh nghiệm refactor hệ thống Java Enterprise theo chuẩn Clean Code.

Bối cảnh:
Tôi nhận bàn giao lớp ReportGenerator từ một dự án cũ. Mã nguồn hiện tại vi phạm nhiều nguyên tắc Clean Code như SRP, đặt tên biến không rõ nghĩa, hardcode, không có logging và xử lý ngoại lệ chưa an toàn.

Mã nguồn:

```java
import java.io.*;
import java.util.*;

public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);

                }

            }

        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {

            w.println("Order ID: " + id);

        }

        w.close();

        System.out.println("Done processing " + f);

    }

}
```

Yêu cầu:

Vòng 1 (Robustness)
- Kiểm tra inputFile và outputFile không được null hoặc rỗng.
- Xử lý IOException và NumberFormatException an toàn.
- Nếu một dòng dữ liệu lỗi thì bỏ qua dòng đó và tiếp tục xử lý.
- Sử dụng try-with-resources.

Vòng 2 (Clean Code & SRP)
- Tách chức năng thành các phương thức riêng: đọc file, xử lý dữ liệu, ghi file.
- Đổi tên toàn bộ biến theo chuẩn CamelCase.
- Giảm mức lồng nhau của if/for nếu có thể.

Vòng 3 (Logging & Context Tuning)
- Sử dụng Lombok và @Slf4j thay cho System.out.println().
- Ghi log INFO khi bắt đầu và kết thúc xử lý.
- Ghi log WARN khi bỏ qua dữ liệu lỗi.
- Ghi log ERROR khi xảy ra IOException.
- Không hardcode giá trị, các tham số phải truyền qua phương thức.

Hãy trả về mã nguồn Java hoàn chỉnh và giải thích ngắn gọn các thay đổi.

Mã nguồn Java sau khi tối ưu
import lombok.extern.slf4j.Slf4j;

import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    public void generateReport(String inputFile, String outputFile) {

        if (inputFile == null || inputFile.isBlank()) {
            throw new IllegalArgumentException("Input file cannot be empty.");
        }

        if (outputFile == null || outputFile.isBlank()) {
            throw new IllegalArgumentException("Output file cannot be empty.");
        }

        log.info("Start processing report from {}", inputFile);

        List<String> completedOrderIds = new ArrayList<>();
        double totalAmount = 0;

        try {
            List<String> lines = readOrders(inputFile);

            for (String line : lines) {

                String[] values = line.split(",");

                if (values.length < 3) {
                    log.warn("Skip invalid line: {}", line);
                    continue;
                }

                try {

                    String orderId = values[0];
                    double amount = Double.parseDouble(values[1]);
                    String status = values[2];

                    if ("COMPLETED".equals(status) && amount > 100) {
                        totalAmount += amount;
                        completedOrderIds.add(orderId);
                    }

                } catch (NumberFormatException ex) {
                    log.warn("Invalid amount. Skip line: {}", line);
                }
            }

            writeReport(outputFile, totalAmount, completedOrderIds);

            log.info("Report generated successfully.");

        } catch (IOException ex) {
            log.error("Error while generating report.", ex);
        }
    }

    private List<String> readOrders(String inputFile) throws IOException {
        return Files.readAllLines(Paths.get(inputFile));
    }

    private void writeReport(String outputFile,
                             double totalAmount,
                             List<String> orderIds) throws IOException {

        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFile))) {

            writer.println("Total: " + totalAmount);

            for (String orderId : orderIds) {
                writer.println("Order ID: " + orderId);
            }
        }
    }
}