# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## Phân tích lý do thất bại của Prompt thô

Prompt **"Code này có chạy được không?"** quá chung chung và không cung cấp mục tiêu kiểm thử, ngữ cảnh hay các trường hợp biên cần xem xét. Vì vậy, AI thường chỉ đánh giá mã nguồn ở mức cú pháp hoặc khả năng biên dịch, dẫn đến kết luận rằng chương trình có thể chạy bình thường.

Trong thực tế, đoạn mã vẫn tồn tại các lỗi logic:
- Nếu `numbers == null`, vòng lặp `for` sẽ gây **NullPointerException**.
- Nếu `numbers.isEmpty()`, phép chia `sum / numbers.size()` sẽ thực hiện chia cho 0, dẫn đến lỗi khi tính trung bình. Vì prompt không yêu cầu kiểm tra các trường hợp biên nên AI dễ bỏ sót các lỗi này.

## Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm (QA/Tester) có nhiều kinh nghiệm về Java.

Nhiệm vụ của bạn là phân tích đoạn mã dưới đây dưới góc độ chất lượng và độ an toàn của chương trình, không chỉ kiểm tra lỗi cú pháp.

Hãy:
1. Chỉ ra các trường hợp biên có thể làm chương trình bị lỗi (ví dụ: danh sách null, danh sách rỗng).
2. Giải thích nguyên nhân gây lỗi.
3. Viết lại mã nguồn Java để xử lý an toàn các trường hợp trên.
4. Sinh các JUnit 5 test case kiểm thử đầy đủ cho các trường hợp:
   - Danh sách null.
   - Danh sách rỗng.
   - Danh sách có một phần tử.
   - Danh sách có nhiều phần tử.

Đây là mã nguồn cần kiểm tra:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }

}
```

## Mã nguồn Java đã sửa

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException("Danh sách không được null.");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được rỗng.");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

## JUnit 5 Test

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void testNullList() {
        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

    @Test
    void testEmptyList() {
        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(Collections.emptyList())
        );
    }

    @Test
    void testSingleElement() {
        assertEquals(
                10.0,
                AverageCalculator.calculateAverage(Arrays.asList(10))
        );
    }

    @Test
    void testMultipleElements() {
        assertEquals(
                20.0,
                AverageCalculator.calculateAverage(Arrays.asList(10, 20, 30))
        );
    }
}
```