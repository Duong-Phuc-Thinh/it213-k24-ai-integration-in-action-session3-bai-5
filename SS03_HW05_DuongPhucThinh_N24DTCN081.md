# BÁO CÁO BÀI TẬP 5: DÒ LỖI & ĐÓNG GÓI — CƠ CHẾ TỰ SỬA LỖI (ERROR FEEDBACK LOOP)

**Thông tin sinh viên:**
* **Họ và tên:** Dương Phúc Thịnh
* **Mã số sinh viên:** N24DTCN081
* **Môn học:** Kỹ năng ứng dụng AI

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Tên bài tập
Bài 5: Dò lỗi & Đóng gói — Cơ chế tự sửa lỗi (Error Feedback Loop)

### 2. Bối cảnh & Đề bài
* **Bối cảnh:** Khi gọi `BeanOutputConverter.convert()`, nếu mô hình AI bị ảo tưởng (hallucination) trả về chuỗi JSON sai định dạng trường hoặc thiếu ngoặc nhọn, thư viện Jackson sẽ ném ra ngoại lệ (như `JsonProcessingException` hoặc `IllegalArgumentException` bọc ngoài) gây sập luồng xử lý của hệ thống ETL. Thay vì dừng chương trình và trả về lỗi 500, chúng ta cần thiết kế một cơ chế tự động sửa lỗi (Self-Healing / Error Feedback Loop) để thử lại (retry) bằng cách gửi ngược lại thông điệp lỗi của Jackson cho AI tự nhận diện và điều chỉnh kết quả.
* **Yêu cầu:**
  1. Viết mã nguồn lớp `@Service` Java có tên là `SelfHealingExtractionService` triển khai phương thức `extractWithRetry(String rawText, int maxRetries)`.
  2. Trong mã nguồn, sử dụng vòng lặp `for` hoặc `while` để bắt ngoại lệ khi gọi `convert()`. Nếu xảy ra lỗi, cộng dồn thông điệp lỗi chi tiết từ `exception.getMessage()` vào prompt và thực hiện gọi lại mô hình AI (tối đa `maxRetries` lần).
  3. Nếu vượt quá `maxRetries` mà vẫn không parse được JSON, trả về một đối tượng fallback mặc định (Default record) thay vì ném lỗi ra ngoài.
  4. Phân tích ưu và nhược điểm của cơ chế Self-Healing này (về mặt chi phí token, latency phản hồi của API và độ tin cậy của hệ thống).

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### Câu lệnh Prompt của người dùng (User Prompt)
```text
Chào AI, tôi muốn bạn đóng vai trò là một chuyên gia lập trình Java Spring AI và Kiến trúc sư Giải pháp AI. 
Hãy giải quyết bài toán thiết lập cơ chế tự sửa lỗi (Self-Healing / Error Feedback Loop) khi parse JSON từ kết quả của LLM như sau:

1. Tạo một Java Record đại diện cho dữ liệu cần trích xuất có tên là `ExtractionData` gồm các trường: 
   - String companyName
   - String taxCode
   - List<String> founders

2. Viết mã nguồn hoàn chỉnh cho lớp `@Service` Java có tên là `SelfHealingExtractionService` sử dụng thư viện Spring AI (như ChatModel, BeanOutputConverter, PromptTemplate):
   - Khởi tạo `BeanOutputConverter<ExtractionData>` cho class `ExtractionData`.
   - Triển khai phương thức `public ExtractionData extractWithRetry(String rawText, int maxRetries)`.
   - Sử dụng vòng lặp để thử lại khi xảy ra lỗi parse JSON. Tại mỗi lượt lỗi, cộng dồn lịch sử lỗi (Error Feedback) từ exception vào Prompt để yêu cầu LLM sửa sai chuỗi JSON trước đó.
   - Nếu sau `maxRetries` lần thử vẫn thất bại, hãy trả về một đối tượng `fallback` mặc định chứa thông tin rỗng/mặc định thay vì sập hệ thống.

3. Phân tích chi tiết các trade-off (sự đánh đổi) của cơ chế Self-Healing này trên 3 khía cạnh:
   - Chi phí token (Token Cost)
   - Độ trễ hệ thống (Latency)
   - Độ tin cậy hệ thống (Reliability)

Hãy trình bày mã nguồn rõ ràng, có chú thích chi tiết và phân tích sâu sắc.
```

---

### Phản hồi của AI (AI Response)

Chào bạn, dưới đây là lời giải chi tiết và chuyên nghiệp cho bài toán thiết lập cơ chế Tự sửa lỗi (Self-Healing / Error Feedback Loop) trong Spring AI, đi kèm với mã nguồn hoàn chỉnh và bài phân tích kiến trúc chuyên sâu.

### 1. Khai báo Record dữ liệu mục tiêu (`ExtractionData.java`)

```java
package com.example.ai.extraction.dto;

import java.util.List;

/**
 * Record định nghĩa cấu trúc dữ liệu mong muốn trích xuất từ văn bản thô.
 */
public record ExtractionData(
    String companyName,
    String taxCode,
    List<String> founders
) {
    // Phương thức tĩnh cung cấp giá trị mặc định khi quá trình tự sửa lỗi thất bại hoàn toàn
    public static ExtractionData fallback() {
        return new ExtractionData("N/A", "N/A", List.of());
    }
}
```

### 2. Mã nguồn lớp Dịch vụ `SelfHealingExtractionService.java`

```java
package com.example.ai.extraction.service;

import com.example.ai.extraction.dto.ExtractionData;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class SelfHealingExtractionService {

    private static final Logger log = LoggerFactory.getLogger(SelfHealingExtractionService.class);
    
    private final ChatModel chatModel;
    private final BeanOutputConverter<ExtractionData> converter;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
        // Khởi tạo BeanOutputConverter để ánh xạ JSON sang Object Java
        this.converter = new BeanOutputConverter<>(ExtractionData.class);
    }

    /**
     * Trích xuất thông tin có cấu trúc từ văn bản thô với cơ chế Self-Healing.
     *
     * @param rawText    Văn bản thô chứa thông tin doanh nghiệp.
     * @param maxRetries Số lần thử lại tối đa khi gặp lỗi phân tích cú pháp JSON.
     * @return ExtractionData Đối tượng dữ liệu đã parse thành công hoặc giá trị fallback.
     */
    public ExtractionData extractWithRetry(String rawText, int maxRetries) {
        // Prompt gốc ban đầu
        String basePromptInstruction = 
            "Trích xuất thông tin doanh nghiệp từ đoạn văn bản thô sau đây.\n" +
            "Đoạn văn bản thô:\n\"{rawText}\"\n" +
            "{formatInstructions}";

        StringBuilder feedbackHistory = new StringBuilder();
        String currentPromptText = basePromptInstruction;

        for (int attempt = 0; attempt <= maxRetries; attempt++) {
            try {
                log.info("Bắt đầu cố gắng trích xuất lần thứ {} (Thử lại tối đa: {} lần)", attempt, maxRetries);
                
                // Chuẩn bị tham số cho prompt
                PromptTemplate template = new PromptTemplate(currentPromptText);
                Prompt prompt = template.create(Map.of(
                        "rawText", rawText,
                        "formatInstructions", converter.getFormatInstructions()
                ));

                // Gọi mô hình AI
                String responseContent = chatModel.call(prompt).getResult().getOutput().getContent();
                log.debug("Kết quả phản hồi thô từ LLM: {}", responseContent);

                // Cố gắng chuyển đổi chuỗi JSON trả về thành Java Object
                ExtractionData result = converter.convert(responseContent);
                log.info("Trích xuất thành công tại lượt thử thứ {}!", attempt);
                return result; 
                
            } catch (Exception ex) {
                log.warn("Lỗi phân tích cú pháp JSON tại lượt thử thứ {}: {}", attempt, ex.getMessage());
                
                if (attempt == maxRetries) {
                    log.error("Đã vượt quá số lần thử lại tối đa ({}). Trả về kết quả fallback mặc định.", maxRetries);
                    break;
                }

                // Xây dựng Error Feedback Loop bằng cách gom thông tin lỗi và yêu cầu sửa
                feedbackHistory.append(String.format(
                    "\n\n[LỖI Ở LƯỢT THỬ %d]:\n" +
                    "Hệ thống gặp lỗi parse khi đọc JSON từ bạn với thông điệp: %s\n" +
                    "Hãy kiểm tra lại kỹ định dạng JSON, đảm bảo có đầy đủ dấu ngoặc nhọn '{}', dấu ngoặc vuông '[]', dấu phẩy chia tách và tên trường trùng khớp hoàn toàn.",
                    attempt, ex.getMessage()
                ));

                // Cập nhật Prompt cho lượt tiếp theo
                currentPromptText = basePromptInstruction + "\n\nLưu ý các lỗi trước đó để tránh lặp lại:" + feedbackHistory.toString();
            }
        }

        // Trả về fallback khi toàn bộ số lượt thử đều thất bại
        return ExtractionData.fallback();
    }
}
```

---

### 3. Phân tích Đánh đổi (Trade-off Analysis)

Cơ chế **Self-Healing / Error Feedback Loop** là một mô hình thiết kế quan trọng trong hệ thống tích hợp LLM nhằm dung hòa giữa tính linh hoạt của AI và tính nghiêm ngặt của hệ thống phần mềm truyền thống. Tuy nhiên, kiến trúc này có những điểm đánh đổi rất lớn:

| Tiêu chí | Điểm tích cực (Pros) | Điểm tiêu cực (Cons) & Sự đánh đổi |
| :--- | :--- | :--- |
| **1. Chi phí Token (Token Cost)** | • Tiết kiệm được tài nguyên vận hành thủ công của con người khi không phải sửa lỗi dữ liệu bị hỏng bằng tay.<br>• Giúp hoàn thành luồng ETL thành công mà không phải vứt bỏ lượt gọi API ban đầu. | • **Tăng lũy tiến**: Khi cộng dồn thông điệp lỗi của Jackson và chuỗi JSON bị lỗi vào prompt mới, kích thước Input Token tăng lên đáng kể qua mỗi vòng lặp.<br>• Làm phát sinh thêm Output Token cho mỗi lần LLM tái sinh lại JSON.<br>• Chi phí hóa đơn API tăng tỉ lệ thuận với số lần `maxRetries`. |
| **2. Độ trễ hệ thống (Latency)** | • Chỉ ảnh hưởng đối với các request bị lỗi JSON. Những request thành công ngay lần đầu tiên vẫn đảm bảo độ trễ tiêu chuẩn. | • **Gây tắc nghẽn cục bộ**: Thời gian gọi một API LLM thường mất từ 1.5 - 5 giây. Nếu `maxRetries = 3`, tổng thời gian phản hồi cho một tác vụ lỗi có thể lên tới **6 - 20 giây**.<br>• Không phù hợp với các hệ thống tương tác thời gian thực (Synchronous/Real-time API) vì người dùng không thể đợi quá lâu. Chỉ thích hợp cho các tác vụ phi đồng bộ (Asynchronous Batch Processing). |
| **3. Độ tin cậy (Reliability)** | • **Tăng đột biến**: Chuyển đổi trạng thái lỗi chết (Hard Failure) thành trạng thái tự khôi phục (Self-Recovery).<br>• Ngăn chặn lỗi lan truyền làm sập các hệ thống hạ nguồn (downstream systems).<br>• Cung cấp giá trị mặc định (`fallback`) thay vì ném lỗi 500, tăng tính kiên cường (Resilience) của hệ thống. | • **Nguy cơ rò rỉ dữ liệu ảo tưởng**: LLM có thể cố nặn ra dữ liệu sai lệch để khớp với định dạng JSON được yêu cầu chỉ để vượt qua bộ chuyển đổi.<br>• Cần kết hợp thêm các cơ chế xác thực dữ liệu nghiệp vụ (Data Validation) sau khi parse thành công để đảm bảo chất lượng dữ liệu. |

### Đề xuất tối ưu hóa kiến trúc
1. **Kết hợp nhiệt độ thấp (Temperature = 0.0):** Để giảm thiểu hiện tượng ảo tưởng định dạng JSON, hãy đặt nhiệt độ của mô hình về mức thấp nhất khi gọi API trích xuất.
2. **Sử dụng Chế độ JSON (JSON Mode / Structured Outputs):** Nếu API của nhà cung cấp (ví dụ OpenAI, Anthropic) có hỗ trợ cấu trúc dữ liệu đầu ra nghiêm ngặt như JSON Schema hoặc Tool Calling, hãy ưu tiên bật tính năng đó để giảm tỉ lệ lỗi ban đầu xuống dưới 1% trước khi cần dùng đến cơ chế tự sửa lỗi này.