# BÀI 1: Phân tích & Lựa chọn

## Kỹ thuật Prompt suy luận theo các bước

### 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B phù hợp nhất vì cung cấp đầy đủ vai trò, bài toán, dữ liệu nghiệp vụ, ràng buộc kỹ thuật và trình tự đầu ra. AI được yêu cầu phân tích công thức và chạy thử một trường hợp cụ thể trước khi sinh mã, nhờ đó người dùng có thể kiểm tra các ranh giới bậc thuế và phát hiện sai lệch trước khi sử dụng code.

> Các mức giảm trừ, tỷ lệ bảo hiểm và bậc thuế trong bài được xem là giả định nghiệp vụ cố định của đề bài, không phải nội dung tư vấn pháp luật tại thời điểm triển khai thực tế.

### 2. Phân tích phương án B theo 5 thành phần Prompt

| Thành phần | Nội dung trong phương án B | Tác dụng |
|---|---|---|
| **Vai trò (Role)** | Java Developer chuyên nghiệp kiêm chuyên gia tài chính | Định hướng AI kết hợp yêu cầu kỹ thuật Java với độ chính xác của phép tính tiền tệ. |
| **Mục tiêu (Goal)** | Viết class Java tính thuế TNCN lũy tiến dựa trên thu nhập tính thuế | Xác định rõ sản phẩm cần tạo và phương pháp tính lũy tiến từng phần. |
| **Ngữ cảnh (Context)** | Giảm trừ bản thân, người phụ thuộc, bảo hiểm và đầy đủ bảy bậc thuế | Loại bỏ việc AI phải đoán ngưỡng, tỷ lệ hoặc thứ tự áp dụng. |
| **Ràng buộc (Constraints)** | Java 17, `BigDecimal`, giữ đúng các mức giảm trừ và bậc thuế | Ngăn sai số nhị phân của `double` và giới hạn lời giải theo đúng giả định nghiệp vụ. |
| **Định dạng (Format)** | Phân tích từng bước, liệt kê công thức, dry-run rồi mới xuất class Java hoàn chỉnh | Tạo đầu ra có thể kiểm tra thay vì chỉ nhận một đoạn code khó xác minh. |

### 3. Giá trị của kỹ thuật suy luận theo các bước

Phương án B chia bài toán phức tạp thành các bước có thể kiểm chứng:

1. Tính bảo hiểm được khấu trừ theo lựa chọn áp dụng: `tổng thu nhập x 10,5%`.
2. Tính tổng giảm trừ: `11.000.000 + 4.400.000 x số người phụ thuộc + bảo hiểm`.
3. Tính thu nhập tính thuế: `max(0, tổng thu nhập - tổng giảm trừ)`.
4. Chia thu nhập tính thuế vào từng khoảng, chỉ đánh thuế phần nằm trong mỗi bậc.
5. Cộng thuế của tất cả các bậc và chỉ làm tròn tiền ở kết quả cuối.

Cách trình bày này không chỉ yêu cầu AI đưa ra đáp án, mà còn tạo các điểm đối chiếu rõ ràng. Người review có thể kiểm tra riêng công thức giảm trừ, độ rộng từng bậc, điều kiện biên và kết quả chạy thử. Đây là ưu điểm chính của prompting theo chuỗi bước đối với bài toán tài chính có nhiều quy tắc phụ thuộc nhau.

Thay vì yêu cầu mô hình công khai suy nghĩ nội bộ không giới hạn, prompt thực tế nên yêu cầu **các bước tính toán ngắn gọn, công thức và kết quả trung gian có thể kiểm chứng**. Cách này vẫn đạt mục tiêu minh bạch và kiểm toán được đầu ra.

### 4. Dry-run theo ví dụ của đề bài

Với tổng thu nhập `30.000.000 VND`, một người phụ thuộc và không khấu trừ bảo hiểm:

- Giảm trừ bản thân: `11.000.000 VND`.
- Giảm trừ người phụ thuộc: `1 x 4.400.000 = 4.400.000 VND`.
- Bảo hiểm: `0 VND`.
- Thu nhập tính thuế: `30.000.000 - 11.000.000 - 4.400.000 = 14.600.000 VND`.

Thuế lũy tiến từng phần:

| Phần thu nhập tính thuế | Thuế suất | Tiền thuế |
|---:|---:|---:|
| `5.000.000` đầu tiên | 5% | `250.000` |
| `5.000.000` tiếp theo | 10% | `500.000` |
| `4.600.000` còn lại | 15% | `690.000` |

**Tổng thuế phải nộp: `250.000 + 500.000 + 690.000 = 1.440.000 VND`.**

Việc tách từng phần giúp tránh lỗi phổ biến là áp dụng thuế suất 15% cho toàn bộ `14.600.000 VND`.

### 5. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public final class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION =
            new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    private static final BigDecimal[] BRACKET_WIDTHS = {
            new BigDecimal("5000000"),
            new BigDecimal("5000000"),
            new BigDecimal("8000000"),
            new BigDecimal("14000000"),
            new BigDecimal("20000000"),
            new BigDecimal("28000000")
    };

    private static final BigDecimal[] TAX_RATES = {
            new BigDecimal("0.05"),
            new BigDecimal("0.10"),
            new BigDecimal("0.15"),
            new BigDecimal("0.20"),
            new BigDecimal("0.25"),
            new BigDecimal("0.30"),
            new BigDecimal("0.35")
    };

    private PersonalIncomeTaxCalculator() {
    }

    public static BigDecimal calculateTax(
            BigDecimal grossIncome,
            int numberOfDependents,
            boolean deductMandatoryInsurance) {

        validateInput(grossIncome, numberOfDependents);

        BigDecimal insuranceDeduction = deductMandatoryInsurance
                ? grossIncome.multiply(INSURANCE_RATE)
                : BigDecimal.ZERO;

        BigDecimal familyDeduction = DEPENDENT_DEDUCTION
                .multiply(BigDecimal.valueOf(numberOfDependents));

        BigDecimal taxableIncome = grossIncome
                .subtract(PERSONAL_DEDUCTION)
                .subtract(familyDeduction)
                .subtract(insuranceDeduction)
                .max(BigDecimal.ZERO);

        return calculateProgressiveTax(taxableIncome)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private static BigDecimal calculateProgressiveTax(
            BigDecimal taxableIncome) {

        BigDecimal remainingIncome = taxableIncome;
        BigDecimal totalTax = BigDecimal.ZERO;

        for (int i = 0; i < BRACKET_WIDTHS.length; i++) {
            if (remainingIncome.signum() <= 0) {
                break;
            }

            BigDecimal taxablePart = remainingIncome.min(BRACKET_WIDTHS[i]);
            totalTax = totalTax.add(taxablePart.multiply(TAX_RATES[i]));
            remainingIncome = remainingIncome.subtract(taxablePart);
        }

        if (remainingIncome.signum() > 0) {
            totalTax = totalTax.add(
                    remainingIncome.multiply(TAX_RATES[TAX_RATES.length - 1]));
        }

        return totalTax;
    }

    private static void validateInput(
            BigDecimal grossIncome,
            int numberOfDependents) {

        if (grossIncome == null) {
            throw new IllegalArgumentException("Gross income must not be null");
        }
        if (grossIncome.signum() < 0) {
            throw new IllegalArgumentException("Gross income must not be negative");
        }
        if (numberOfDependents < 0) {
            throw new IllegalArgumentException(
                    "Number of dependents must not be negative");
        }
    }

    public static void main(String[] args) {
        BigDecimal tax = calculateTax(
                new BigDecimal("30000000"),
                1,
                false);

        System.out.println("Personal income tax: " + tax + " VND");
        // Expected: Personal income tax: 1440000 VND
    }
}
```

Mã sử dụng độ rộng của từng bậc thay vì đánh thuế toàn bộ thu nhập theo một tỷ lệ. Các phép tính trung gian giữ nguyên độ chính xác của `BigDecimal`; `RoundingMode.HALF_UP` chỉ được áp dụng một lần khi trả về số tiền thuế theo đơn vị VND.

### 6. Lý do loại phương án A

Phương án A quá chung chung và có các rủi ro sau:

- Không cung cấp mức giảm trừ, tỷ lệ bảo hiểm hoặc các bậc thuế cụ thể.
- Cụm từ "hiện hành" phụ thuộc thời điểm nhưng không yêu cầu AI xác minh nguồn và ngày hiệu lực, nên dễ sinh thông tin pháp lý lỗi thời.
- Không chỉ định `BigDecimal`, AI có thể dùng `double` và tạo sai số tiền tệ.
- "Tối ưu nhất" không phải tiêu chí đo lường được và không nói rõ cần tối ưu độ chính xác, tốc độ hay bộ nhớ.
- Không có dry-run hoặc định dạng đầu ra để người dùng kiểm chứng ranh giới bậc thuế.

### 7. Lý do loại phương án C

Phương án C có vai trò nhưng chọn Java parallel Stream không phù hợp với bài toán:

- Chỉ có bảy bậc thuế, nên chi phí tạo và điều phối luồng có thể lớn hơn lượng tính toán thực tế.
- Các bậc thuế có quan hệ phụ thuộc vào phần thu nhập còn lại; ép xử lý song song làm code phức tạp và dễ phân bổ sai phần thu nhập giữa các bậc.
- Không cung cấp đầy đủ ngưỡng, thuế suất, giảm trừ và tỷ lệ bảo hiểm.
- Không bắt buộc dùng `BigDecimal`, không quy định làm tròn và không có ca dry-run.
- Ưu tiên "cực nhanh" nhưng bỏ qua tiêu chí quan trọng nhất của nghiệp vụ tài chính là tính đúng và kiểm toán được.

### 8. Kết luận

Phương án B là lựa chọn tốt nhất vì biến yêu cầu thô thành một quy trình tính toán có cấu trúc, có dữ liệu đầu vào rõ ràng và có kết quả mẫu để đối chiếu. Việc dùng `BigDecimal`, tính lũy tiến theo từng phần và làm tròn ở bước cuối giúp giảm nguy cơ sai số và lỗi tại ranh giới các bậc thuế. Phương án A thiếu dữ liệu kiểm soát, còn phương án C áp đặt xử lý song song không cần thiết và làm tăng rủi ro sai logic.
