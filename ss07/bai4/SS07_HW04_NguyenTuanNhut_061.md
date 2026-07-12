Đáp án lựa chọn

Đáp án: B

Phân tích chi tiết

Phương án B là lựa chọn tối ưu nhất vì đáp ứng đầy đủ các nguyên tắc thiết kế prompt hiệu quả:

Role (Vai trò): Xác định AI là Senior QA Engineer, giúp AI đưa ra tư duy kiểm thử chuyên nghiệp thay vì chỉ viết code.
Goal (Mục tiêu): Viết class Unit Test cho PasswordValidator.
Context (Ngữ cảnh): Xác định rõ class cần kiểm thử và sử dụng JUnit 5.
Constraint (Ràng buộc):
Bắt buộc sử dụng @ParameterizedTest.
Bao phủ đầy đủ các trường hợp biên như: null, chuỗi rỗng, khoảng trắng, mật khẩu quá ngắn, quá dài, thiếu chữ hoa, thiếu chữ thường, thiếu chữ số và thiếu ký tự đặc biệt.
Format (Định dạng đầu ra): Yêu cầu trả về mã nguồn Java hoàn chỉnh kèm giải thích bằng tiếng Việt.

Nhờ có đầy đủ vai trò, mục tiêu, ngữ cảnh, ràng buộc và định dạng đầu ra nên AI sẽ sinh ra bộ test có độ bao phủ cao, dễ bảo trì và phù hợp với yêu cầu kiểm thử thực tế.

Phân tích lý do loại trừ các phương án còn lại

Phương án A

Prompt quá ngắn và chung chung.
Không yêu cầu sử dụng ParameterizedTest.
Không chỉ rõ các trường hợp biên cần kiểm thử nên AI dễ bỏ sót nhiều tình huống quan trọng.

Phương án C

Không giải quyết đúng yêu cầu của đề bài.
Chuyển sang tối ưu mã nguồn bằng regex thay vì viết Unit Test.
Việc tối ưu code không thể thay thế cho hoạt động kiểm thử và không đảm bảo chất lượng phần mềm.
Mã nguồn JUnit 5 Test Class
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

public class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @CsvSource({
            "'Abc@1234', true",
            "'Password@1', true",
            "'Admin#2025', true",

            "'', false",
            "'       ', false",
            "'Ab1@', false",
            "'abcdefghijklmnopqrstuA1@', false",
            "'abcdefg1@', false",
            "'ABCDEFG1@', false",
            "'Abcdefgh@', false",
            "'Abcdefg12', false",
            "'Password 1@', false"
    })
    void testPasswordValidation(String password, boolean expected) {
        assertEquals(expected, validator.isValid(password));
    }

    @Test
    void testNullPassword() {
        assertEquals(false, validator.isValid(null));
    }
}