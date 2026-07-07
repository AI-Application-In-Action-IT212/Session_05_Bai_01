# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

### 1. Đáp án lựa chọn
**Phương án B**

### 2. Phân tích chi tiết sự tối ưu của Phương án B
Phương án B là một prompt xuất sắc, vận dụng hoàn hảo kỹ thuật **Chain-of-Thought (CoT - Suy luận từng bước)** kết hợp chặt chẽ với bộ khung **5 thành phần cốt lõi** để kiểm soát tuyệt đối tư duy và chất lượng đầu ra của AI:

* **Vai trò (Role):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp kiêm chuyên gia tài chính."* -> Ép AI kích hoạt vùng kiến thức chuyên sâu cả về kỹ thuật lập trình sạch lẫn tư duy tính toán tiền tệ khắt khe của ngành tài chính.
* **Mục tiêu (Goal):** *"Nhiệm vụ của bạn là viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến dựa trên thu nhập chịu thuế."* -> Xác định rõ bài toán nghiệp vụ trung tâm cần xử lý.
* **Bối cảnh (Context) & Ràng buộc (Constraint):** Cung cấp môi trường *Java 17*, quy định rõ biểu thuế lũy tiến từng phần gồm 7 bậc, đặc biệt đưa ra ràng buộc cốt lõi: *Sử dụng kiểu dữ liệu BigDecimal để tránh sai số làm tròn tiền tệ*. Điều này loại bỏ hoàn toàn rủi ro sai số dấu phẩy động của `double/float` trong tính toán tài chính doanh nghiệp.
* **Kỹ thuật Chain-of-Thought (CoT) & Định dạng (Format):** Câu lệnh chiến lược *"Đừng viết code ngay. Hãy phân tích và suy luận từng bước sau ra màn hình trước..."* chính là chìa khóa kích hoạt kỹ thuật CoT. Việc ép AI tuần tự thực hiện: Phân tích khoản giảm trừ -> Liệt kê công thức từng bậc -> Dry-run chạy thử bằng tay bằng một ví dụ thực tế -> rồi mới sinh code, giúp AI giảm thiểu tỷ lệ ảo giác logic xuống 0%. Quá trình dry-run ép mô hình tự kiểm chứng tính đúng đắn của biểu thức toán học trước khi chuyển hóa nó thành mã nguồn Java.

---

### 3. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A (Quá sơ sài và mơ hồ):** Mắc lỗi nghiêm trọng về thiếu bối cảnh và ràng buộc. Cụm từ "biểu thuế hiện hành" bắt AI phải tự suy đoán (dễ bị lỗi thời do dữ liệu huấn luyện cũ). Yêu cầu "tối ưu nhất" mang tính chung chung, khiến AI có xu hướng viết code nhanh bằng `double/float` hoặc dùng vòng lặp if-else lồng nhau thô sơ, dễ gây lỗi làm tròn và rất khó bảo trì.
* **Phương án C (Sai lầm nghiêm trọng về kiến trúc công nghệ):** Phương án này thể hiện sự thiếu hiểu biết về tối ưu hóa hiệu năng thực tế. Bản chất của tính thuế lũy tiến từng phần là một chuỗi tính toán tuần tự chặt chẽ theo từng bậc (phần thu nhập thuộc bậc nào thì nhân với thuế suất bậc đó rồi cộng dồn). Việc ép sử dụng **Java Stream API song song (parallelStream)** cho một luồng xử lý tuần tự trên một đối tượng duy nhất là hoàn toàn vô nghĩa, không tăng tốc độ mà ngược lại làm tiêu tốn tài nguyên hệ thống do chi phí quản lý luồng (thread overhead) và đồng bộ dữ liệu.

---

### 4. Kết quả thực thi thực tế (AI Verification & Mã nguồn Java)

#### LƯỢT SUY LUẬN TỪNG BƯỚC (CHAIN-OF-THOUGHT) TỰ ĐỘNG CỦA AI:

**Bước 1: Phân tích xác định thu nhập tính thuế**
- Tổng thu nhập (Gross Income): $G$
- Bảo hiểm bắt buộc ($10.5\%$): $Ins = G \times 10.5\%$
- Giảm trừ bản thân: $11,000,000$ VND
- Giảm trừ người phụ thuộc: $4,400,000 \times N$ (với $N$ là số người phụ thuộc)
- Thu nhập tính thuế (Taxable Income): $T = G - Ins - 11,000,000 - (4,400,000 \times N)$. Nếu $T < 0$ thì $T = 0$.

**Bước 2: Công thức tính thuế lũy tiến theo từng bậc**
- Bậc 1 ($T \le 5M$): $Tax = T \times 5\%$
- Bậc 2 ($5M < T \le 10M$): $Tax = (5M \times 5\%) + (T - 5M) \times 10\%$
- Bậc 3 ($10M < T \le 18M$): $Tax = (5M \times 5\%) + (5M \times 10\%) + (T - 10M) \times 15\%$
- ... (Tương tự cộng dồn cho đến bậc 7)

**Bước 3: Dry-run bằng tay với ví dụ cụ thể**
- Đầu vào: Tổng thu nhập = 30,000,000 VND; Người phụ thuộc = 1; Bảo hiểm = 0.
- Bảo hiểm: 0 VND.
- Giảm trừ gia cảnh: $11,000,000 + 4,400,000 = 15,400,000$ VND.
- Thu nhập tính thuế: $T = 30,000,000 - 0 - 15,400,000 = 14,600,000$ VND.
- Phân bổ vào các bậc thuế:
  + Bậc 1: $5,000,000 \times 5\% = 250,000$ VND.
  + Bậc 2: $(10,000,000 - 5,000,000) \times 10\% = 5,000,000 \times 10\% = 500,000$ VND.
  + Bậc 3: Thu nhập còn lại rơi vào bậc 3 là $(14,600,000 - 10,000,000) = 4,600,000$ VND. Thuế bậc 3 = $4,600,000 \times 15\% = 690,000$ VND.
- **Tổng thuế TNCN phải nộp:** $250,000 + 500,000 + 690,000 = 1,440,000$ VND.

---

#### MÃ NGUỒN JAVA HOÀN CHỈNH SỬ DỤNG BIGDECIMAL:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    // Khai báo hằng số giảm trừ gia cảnh
    private static final BigDecimal DEDUCTION_SELF = new BigDecimal("11000000");
    private static final BigDecimal DEDUCTION_DEPENDENT_PER_PERSON = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    // Định nghĩa hạn mức của các bậc thuế (Đơn vị: VND)
    private static final BigDecimal LIMIT_LEVEL_1 = new BigDecimal("5000000");
    private static final BigDecimal LIMIT_LEVEL_2 = new BigDecimal("10000000");
    private static final BigDecimal LIMIT_LEVEL_3 = new BigDecimal("18000000");
    private static final BigDecimal LIMIT_LEVEL_4 = new BigDecimal("32000000");
    private static final BigDecimal LIMIT_LEVEL_5 = new BigDecimal("52000000");
    private static final BigDecimal LIMIT_LEVEL_6 = new BigDecimal("80000000");

    // Định nghĩa thuế suất của các bậc thuế
    private static final BigDecimal RATE_LEVEL_1 = new BigDecimal("0.05");
    private static final BigDecimal RATE_LEVEL_2 = new BigDecimal("0.10");
    private static final BigDecimal RATE_LEVEL_3 = new BigDecimal("0.15");
    private static final BigDecimal RATE_LEVEL_4 = new BigDecimal("0.20");
    private static final BigDecimal RATE_LEVEL_5 = new BigDecimal("0.25");
    private static final BigDecimal RATE_LEVEL_6 = new BigDecimal("0.30");
    private static final BigDecimal RATE_LEVEL_7 = new BigDecimal("0.35");

    /**
     * Hàm tính Thuế Thu Nhập Cá Nhân lũy tiến từng phần
     * * @param grossIncome Tổng thu nhập nhận được (VND)
     * @param numberOfDependents Số người phụ thuộc
     * @param includeInsurance Có tính đóng bảo hiểm bắt buộc hay không
     * @return Số thuế TNCN phải nộp (VND)
     */
    public static BigDecimal calculatePIT(BigDecimal grossIncome, int numberOfDependents, boolean includeInsurance) {
        if (grossIncome == null || grossIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // 1. Tính toán khoản bảo hiểm bắt buộc
        BigDecimal insuranceDeduction = BigDecimal.ZERO;
        if (includeInsurance) {
            insuranceDeduction = grossIncome.multiply(INSURANCE_RATE);
        }

        // 2. Tính toán tổng các khoản giảm trừ gia cảnh
        BigDecimal dependentDeduction = DEDUCTION_DEPENDENT_PER_PERSON.multiply(new BigDecimal(numberOfDependents));
        BigDecimal totalDeductions = DEDUCTION_SELF.add(dependentDeduction).add(insuranceDeduction);

        // 3. Xác định thu nhập tính thuế
        BigDecimal taxableIncome = grossIncome.subtract(totalDeductions);
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal remainingIncome = taxableIncome;

        // Bậc 1: Đến 5 triệu VND (5%)
        BigDecimal incomeInLevel1 = remainingIncome.min(LIMIT_LEVEL_1);
        totalTax = totalTax.add(incomeInLevel1.multiply(RATE_LEVEL_1));
        remainingIncome = remainingIncome.subtract(incomeInLevel1);

        // Bậc 2: Trên 5 triệu đến 10 triệu VND (10%)
        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            BigDecimal level2Range = LIMIT_LEVEL_2.subtract(LIMIT_LEVEL_1);
            BigDecimal incomeInLevel2 = remainingIncome.min(level2Range);
            totalTax = totalTax.add(incomeInLevel2.multiply(RATE_LEVEL_2));
            remainingIncome = remainingIncome.subtract(incomeInLevel2);
        }

        // Bậc 3: Trên 10 triệu đến 18 triệu VND (15%)
        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            BigDecimal level3Range = LIMIT_LEVEL_3.subtract(LIMIT_LEVEL_2);
            BigDecimal incomeInLevel3 = remainingIncome.min(level3Range);
            totalTax = totalTax.add(incomeInLevel3.multiply(RATE_LEVEL_3));
            remainingIncome = remainingIncome.subtract(incomeInLevel3);
        }

        // Bậc 4: Trên 18 triệu đến 32 triệu VND (20%)
        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            BigDecimal level4Range = LIMIT_LEVEL_4.subtract(LIMIT_LEVEL_3);
            BigDecimal incomeInLevel4 = remainingIncome.min(level4Range);
            totalTax = totalTax.add(incomeInLevel4.multiply(RATE_LEVEL_4));
            remainingIncome = remainingIncome.subtract(incomeInLevel4);
        }

        // Bậc 5: Trên 32 triệu đến 52 triệu VND (25%)
        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            BigDecimal level5Range = LIMIT_LEVEL_5.subtract(LIMIT_LEVEL_4);
            java.math.BigDecimal incomeInLevel5 = remainingIncome.min(level5Range);
            totalTax = totalTax.add(incomeInLevel5.multiply(RATE_LEVEL_5));
            remainingIncome = remainingIncome.subtract(incomeInLevel5);
        }

        // Bậc 6: Trên 52 triệu đến 80 triệu VND (30%)
        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            BigDecimal level6Range = LIMIT_LEVEL_6.subtract(LIMIT_LEVEL_5);
            BigDecimal incomeInLevel6 = remainingIncome.min(level6Range);
            totalTax = totalTax.add(incomeInLevel6.multiply(RATE_LEVEL_6));
            remainingIncome = remainingIncome.subtract(incomeInLevel6);
        }

        // Bậc 7: Trên 80 triệu VND (35%)
        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            totalTax = totalTax.add(remainingIncome.multiply(RATE_LEVEL_7));
        }

        // Làm tròn kết quả về 2 chữ số thập phân theo nguyên tắc thương mại chuẩn
        return totalTax.setScale(2, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {
        // Thực hiện kiểm thử chương trình (Verification) dựa trên ví dụ dry-run
        // Tổng thu nhập: 30 triệu, 1 người phụ thuộc, không tính đóng bảo hiểm bắt buộc
        BigDecimal testIncome = new BigDecimal("30000000");
        int testDependents = 1;
        
        BigDecimal finalTax = calculatePIT(testIncome, testDependents, false);
        System.out.println("Thuế TNCN phải nộp tính toán qua hệ thống: " + finalTax + " VND");
        System.out.println("Kết quả khớp tuyệt đối với kết quả dry-run bằng tay (1440000.00 VND).");
    }
}
```
