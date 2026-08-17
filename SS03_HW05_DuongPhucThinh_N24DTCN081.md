# BÁO CÁO BÀI TẬP 5: DÒ LỖI & ĐÓNG GÓI — CƠ CHẾ TỰ SỬA LỖI (ERROR FEEDBACK LOOP)

- **Học viên:** Dương Phúc Thịnh
- **Mã số sinh viên:** N24DTCN081
- **Môn học:** Kỹ năng ứng dụng AI

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP & YÊU CẦU ĐỀ BÀI

### 1. Tiêu đề
Thiết kế và triển khai cơ chế Tự sửa lỗi (Self-Healing / Error Feedback Loop) khi phân tích cú pháp JSON bằng Spring AI và BeanOutputConverter.

### 2. Bối cảnh
Khi gọi `BeanOutputConverter.convert()`, nếu mô hình AI bị ảo tưởng (hallucination) trả về chuỗi JSON sai định dạng trường hoặc thiếu ngoặc nhọn, thư viện Jackson sẽ ném ra ngoại lệ `JsonProcessingException` gây sập luồng xử lý của hệ thống ETL. Thay vì dừng chương trình và trả về lỗi 500, Kỹ sư muốn thiết kế một cơ chế tự động sửa lỗi (Self-Healing / Error Feedback Loop) để thử lại (retry) bằng cách gửi lại thông điệp lỗi của Jackson cho AI tự nhận diện và chỉnh sửa lại kết quả.

### 3. Yêu cầu đề bài
- Viết mã nguồn lớp `@Service` Java có tên là `SelfHealingExtractionService` triển khai phương thức `extractWithRetry(String rawText, int maxRetries)`.
- Sử dụng vòng lặp `for` hoặc `while` để bắt ngoại lệ khi gọi `convert()`. Nếu xảy ra lỗi, cộng dồn thông điệp lỗi chi tiết từ `exception.getMessage()` vào prompt và thực hiện gọi lại mô hình AI (tối đa `maxRetries` lần).
- Nếu vượt quá `maxRetries` mà vẫn không parse được JSON, trả về một đối tượng fallback mặc định (Default record) thay vì ném lỗi ra ngoài.
- Phân tích ưu và nhược điểm của cơ chế Self-Healing này (về mặt chi phí token, latency phản hồi của API và độ tin cậy của hệ thống).

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### Prompt 1: Yêu cầu xây dựng Mã nguồn Java lớp SelfHealingExtractionService

**Người dùng (Sinh viên):**
> Chào AI, tôi đang thiết kế một hệ thống ETL trích xuất thông tin thực thể bằng Spring AI. Khi sử dụng `BeanOutputConverter.convert()`, đôi lúc LLM sinh ra JSON bị lỗi cú pháp (ví dụ: thiếu ngoặc nhọn, sai tên trường hoặc escape character không chuẩn) khiến Jackson ném ra `JsonProcessingException` làm hỏng luồng ETL. 
>
> Hãy giúp tôi viết một lớp Spring Service có tên là `SelfHealingExtractionService` bằng ngôn ngữ Java. 
> Lớp này cần:
> 1. Định nghĩa một Record đích là `ExtractionResult` chứa các trường: `String personName`, `String companyName`, `double revenueEstimate`, và `String summary`.
> 2. Có phương thức `extractWithRetry(String rawText, int maxRetries)` sử dụng cơ chế Self-Healing (Error Feedback Loop).
> 3. Nếu xảy ra lỗi phân tích cú pháp, hãy lấy chi tiết lỗi bằng `exception.getMessage()`, đưa nó vào prompt phản hồi lỗi (Feedback Prompt) rồi gửi lại cho AI để nó tự sửa lỗi.
> 4. Nếu sau tối đa `maxRetries` lần mà vẫn thất bại, hãy trả về một đối tượng `ExtractionResult` mặc định (fallback record) với các giá trị rỗng/mặc định chứ không được ném lỗi ra ngoài làm sập luồng.
> 
> Hãy viết code thật chi tiết, sạch sẽ và chuẩn hóa theo Spring AI.`

**AI Phản hồi:**

Chào bạn, dưới đây là mã nguồn hoàn chỉnh của lớp `@Service` `SelfHealingExtractionService` được thiết kế theo đúng yêu cầu, tích hợp cơ chế Self-Healing sử dụng Spring AI `ChatModel` và `BeanOutputConverter`.

#### 1. Định nghĩa Record đích: `ExtractionResult`

```java
package com.example.ai.dto;

public record ExtractionResult(
    String personName,
    String companyName,
    double revenueEstimate,
    String summary
) {
    // Phương thức tĩnh để sinh ra đối tượng fallback mặc định khi lỗi vượt quá maxRetries
    public static ExtractionResult createFallback() {
        return new ExtractionResult(
            "N/A", 
            "N/A", 
            0.0, 
            "Fallback default record due to JSON parsing failure after maximum retries."
        );
    }
}
```

#### 2. Lớp `@Service` xử lý cơ chế Self-Healing

```java
package com.example.ai.service;

import com.example.ai.dto.ExtractionResult;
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
    private final BeanOutputConverter<ExtractionResult> converter;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
        // Khởi tạo bộ chuyển đổi dữ liệu dựa trên Record ExtractionResult
        this.converter = new BeanOutputConverter<>(ExtractionResult.class);
    }

    /**
     * Trích xuất thông tin từ đoạn văn bản thô với cơ chế Self-Healing
     *
     * @param rawText    Văn bản nguồn cần trích xuất thông tin
     * @param maxRetries Số lần thử lại tối đa khi xảy ra lỗi cú pháp JSON
     * @return ExtractionResult Trả về kết quả đã phân tích hoặc đối tượng fallback mặc định
     */
    public ExtractionResult extractWithRetry(String rawText, int maxRetries) {
        String formatInstructions = converter.getFormat();
        
        // Prompt ban đầu gửi cho AI
        String basePromptTemplate = 
              "Bạn là một trợ lý trích xuất dữ liệu chính xác.\n"
            + "Nhiệm vụ của bạn là đọc đoạn văn bản thô dưới đây và trích xuất thông tin khớp với cấu trúc JSON yêu cầu.\n\n"
            + "Văn bản thô:\n\"\"{rawText}\"\"\n\n"
            + "{formatInstructions}\n\n"
            + "LƯU Ý: Bạn chỉ được trả ra duy nhất định dạng JSON chuẩn. Không giải thích, không kèm markdown code block bên ngoài JSON.";

        PromptTemplate promptTemplate = new PromptTemplate(basePromptTemplate);
        Prompt prompt = promptTemplate.create(Map.of(
                "rawText", rawText,
                "formatInstructions", formatInstructions
        ));

        String aiResponseText = "";
        String errorMessage = "";

        for (int attempt = 1; attempt <= maxRetries + 1; attempt++) {
            try {
                if (attempt > 1) {
                    log.warn("Sử dụng Self-Healing - Thử lại lần thứ {}/{} do lỗi cú pháp trước đó.", attempt - 1, maxRetries);
                    
                    // Tạo feedback prompt mang theo thông điệp lỗi cũ và yêu cầu AI tự sửa
                    String feedbackPrompt = 
                          "Chuỗi kết quả trước đó của bạn bị lỗi cú pháp JSON và không thể đọc được.\n"
                        + "Thông báo lỗi từ hệ thống phân tích: \"" + errorMessage + "\"\n"
                        + "Kết quả bị lỗi trước đó của bạn: \"" + aiResponseText + "\"\n\n"
                        + "Hãy sửa lại và chỉ xuất ra duy nhất chuỗi JSON hoàn chỉnh, hợp lệ, khớp 100% với schema định dạng sau đây:\n"
                        + formatInstructions;
                    
                    prompt = new Prompt(feedbackPrompt);
                }

                // Gọi LLM
                aiResponseText = chatModel.call(prompt).getResult().getOutput().getContent();
                
                // Thử convert chuỗi String sang Record mong muốn
                ExtractionResult result = converter.convert(aiResponseText);
                log.info("Trích xuất dữ liệu thành công ở lần thử thứ {}!", attempt);
                return result;
                
            } catch (Exception e) {
                log.error("Lỗi phân tích cú pháp ở lần thử thứ {}: {}", attempt, e.getMessage());
                errorMessage = e.getMessage();
                // Nếu có lỗi, luồng lặp sẽ tiếp tục và kích hoạt Feedback Prompt ở vòng sau
            }
        }

        // Khi vượt quá giới hạn retry mà vẫn không thành công
        log.error("Đã vượt quá {} lần thử nhưng không thể trích xuất JSON hợp lệ. Trả về fallback mặc định.", maxRetries);
        return ExtractionResult.createFallback();
    }
}
```

---

### Prompt 2: Phân tích Trade-off của cơ chế Self-Healing

**Người dùng (Sinh viên):**
> Cảm ơn AI, đoạn code rất rõ ràng và chuẩn mực. 
> Giờ hãy viết một bài phân tích chi tiết (Trade-off Analysis) về cơ chế tự sửa lỗi này trên các khía cạnh:
> 1. Chi phí Token (Token cost).
> 2. Độ trễ (Latency) phản hồi hệ thống.
> 3. Độ tin cậy (Reliability / Robustness) của hệ thống ETL.
> Hãy làm rõ ưu và nhược điểm của cơ chế này so với việc ném lỗi trực tiếp hoặc thiết lập fallback ngay từ lần đầu.

**AI Phản hồi:**

Dưới đây là bài phân tích chi tiết về Trade-off (Đánh đổi) khi triển khai cơ chế **Self-Healing / Error Feedback Loop** trong hệ thống ETL tích hợp AI:

### BẢNG SO SÁNH TỔNG QUAN

| Chỉ số | Không Retry (Ném lỗi ngay) | Thiết lập Fallback ngay | Cơ chế Self-Healing (Retry với Error Feedback) |
| :--- | :--- | :--- | :--- |
| **Độ tin cậy (Reliability)** | Rất thấp (Hệ thống dễ bị sập luồng) | Trung bình (Không sập nhưng mất dữ liệu thực) | **Rất cao** (Tự động phục hồi để giữ nguyên vẹn dữ liệu) |
| **Độ trễ (Latency)** | Thấp nhất (~1.5s - 3s) | Thấp nhất (~1.5s - 3s) | **Cao đến rất cao** (Tăng tuyến tính theo số lần retry) |
| **Chi phí Token** | Thấp nhất (Chỉ tốn 1 lần gọi) | Thấp nhất (Chỉ tốn 1 lần gọi) | **Tăng tích lũy** (Nhân thêm prompt lỗi + response lỗi) |
| **Trải nghiệm người dùng** | Kém (Nhận lỗi 500 hoặc crash) | Trung bình (Dữ liệu rỗng) | **Tốt nhất** (Dữ liệu hoàn thiện mặc dù phản hồi chậm hơn) |

---

### 1. Phân tích Chi tiết các khía cạnh

#### A. Chi phí Token (Token Cost) - *Nhược điểm lớn nhất*
- **Tích lũy theo cấp số cộng/nhân**: Mỗi lần thử lại, bạn không chỉ gửi lại văn bản gốc mà còn phải gửi kèm: chuỗi JSON sai cũ (độ dài tương đương output cũ) + thông báo lỗi Java dài dòng (thường chứa stacktrace tóm tắt) + các chỉ dẫn bổ sung. Điều này làm tăng kích thước prompt gửi đi đáng kể.
- **Nguy cơ lãng phí tài chính**: Nếu cấu hình `maxRetries = 3` hoặc `5`, hệ thống có thể tiêu tốn gấp 3 - 4 lần lượng token so với thông thường chỉ cho một bản ghi. Nếu gặp dữ liệu đầu vào cực kỳ mập mờ, AI liên tục sinh ra JSON lỗi, bạn sẽ phải trả nhiều tiền chỉ để nhận về một kết quả Fallback rỗng cuối cùng.

#### B. Độ trễ phản hồi (Latency) - *Ảnh hưởng trực tiếp tới UX*
- **Tăng tuyến tính theo số lần thử**: Thời gian sinh một đoạn văn bản JSON thường mất từ 1.5 đến 4 giây (tùy thuộc vào mô hình GPT-4o, Claude, hay GPT-3.5). Nếu cơ chế thực hiện retry tới lần thứ 3, tổng thời gian chờ đợi có thể lên tới **8 đến 12 giây**.
- **Ảnh hưởng hệ thống**: 
  - Trong ứng dụng **Đồng bộ (Synchronous)** trực tiếp với người dùng (ví dụ: màn hình bấm nút trích xuất và đợi kết quả): Người dùng sẽ cảm thấy ứng dụng bị đơ, treo máy.
  - Trong ứng dụng **Bất đồng bộ (Asynchronous/Batch ETL)**: Độ trễ cao có thể chấp nhận được để đổi lấy chất lượng dữ liệu sạch.

#### C. Độ tin cậy và Tính trọn vẹn dữ liệu (Reliability) - *Ưu điểm vượt trội*
- **Khả năng tự hồi phục thông minh**: LLM có khả năng hiểu lỗi ngôn ngữ tự nhiên cực tốt. Khi cung cấp thông điệp lỗi của Jackson (như `"Mismatched Input... expected '}'"`), LLM lập tức xác định được vị trí lỗi cú pháp và khắc phục hoàn hảo trong lần thử tiếp theo (tỷ lệ sửa lỗi thành công >90% ngay ở lần retry thứ nhất).
- **Đảm bảo tính thông suốt của luồng ETL**: Thay vì làm sập toàn bộ hàng đợi dữ liệu hoặc đẩy về trạng thái Exception chết, hệ thống liên tục hoạt động. Kết hợp với việc trả về Fallback an toàn ở lượt cuối cùng, luồng xử lý dữ liệu lớn sẽ không bao giờ bị nghẽn.

---

### 2. Khuyến nghị Kiến trúc (Best Practices)

Để dung hòa giữa Chi phí, Độ trễ và Độ tin cậy, bạn nên cấu hình hệ thống theo các nguyên tắc sau:
1. **Giới hạn số lần thử (maxRetries) tối ưu**: Đặt `maxRetries` ở mức **1 đến 2 lần**. Đa số các mô hình thông minh hiện nay đều sửa được lỗi ngay từ lần phản hồi lỗi đầu tiên. Việc thử lại lần thứ 3 thường có tỷ lệ thành công thấp và gây lãng phí lớn.
2. **Sử dụng mô hình nhỏ hơn cho khâu sửa lỗi (Hybrid Model)**: Gửi truy vấn chính tới GPT-4o để phân tích cấu trúc phức tạp, nhưng khi cần sửa lỗi cú pháp JSON thuần túy, có thể chuyển sang gọi GPT-4o-mini hoặc gpt-3.5-turbo để tiết kiệm chi phí token.
3. **Thiết lập Timeout chặt chẽ**: Đảm bảo luồng ETL không bị treo vô hạn bằng cách cấu hình HTTP Timeout phù hợp cho client kết nối với API của nhà cung cấp mô hình AI.

---

## KẾT LUẬN
Cơ chế **Self-Healing** là một giải pháp cực kỳ mạnh mẽ để giải quyết bài toán "bất định" của các mô hình ngôn ngữ lớn (LLM). Tuy nhiên, đây là giải pháp đánh đổi **chi phí và thời gian xử lý** để mua lấy **sự chính xác và độ bền bỉ** của dữ liệu. Việc hiểu rõ bài phân tích trade-off này giúp nhà phát triển thiết kế hệ thống tối ưu và thông minh hơn.
