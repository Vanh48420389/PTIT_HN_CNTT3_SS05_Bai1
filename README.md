# BÀI TẬP 1: PHÂN TÍCH & LỰA CHỌN THIẾT KẾ MÔ TẢ TOOL (METADATA DESCRIPTION) TỐI ƯU

> **Môn học:** IT-213 – Lập trình Ứng dụng AI / Spring AI  
> **Bài học:** Lession 05 – Function Calling & Tool Calling trong Spring AI  
> **Cấp độ:** Khá  

---

## 📌 Khung làm bài của sinh viên

### 1. Phương án lựa chọn:
> **Đáp án: Phương án B (Mô tả chi tiết và tường minh)**

---

### 2. Phân tích phương án chọn (Phương án B):

Phương án B là phương án **tối ưu và chuẩn mực nhất** khi tích hợp Function Calling / Tool Calling trong kiến trúc Spring AI vì các lý do kỹ thuật sau:

1. **Định rõ ngữ nghĩa và mục tiêu nghiệp vụ (Semantic & Business Intent Clarity):**
   - LLM không trực tiếp thực thi code Java mà đưa ra quyết định chọn hàm dựa trên sự tương đồng ngữ nghĩa giữa prompt của người dùng và mô tả (metadata description) của tool trong JSON Schema gửi kèm request.
   - Phương án B mô tả rõ ràng trách nhiệm của từng tool: `getRoomAvailability` dùng để tra cứu tình trạng phòng & đơn giá; `calculateTotalPrice` dùng để tính tổng chi phí lưu trú.

2. **Hướng dẫn trích xuất tham số chính xác (Parameter Extraction & Format Guidance):**
   - Cung cấp định dạng chuẩn cụ thể: Ngày tháng theo chuẩn `yyyy-MM-dd` (ví dụ: `2026-08-19`), giúp tránh lỗi parse dữ liệu ở tầng backend.
   - Đưa ra ví dụ cụ thể (`Deluxe, Standard`) giúp LLM ánh xạ đúng các danh mục phòng từ ngôn ngữ tự nhiên của người dùng.
   - Nêu rõ ràng buộc hợp lệ: `numberOfDays > 0`.

3. **Thiết lập điều kiện tiền đề và thứ tự thực thi (Pre-conditions & Tool Orchestration):**
   - Mô tả trong `calculateTotalPrice` chỉ rõ: *"Công cụ này chỉ được gọi sau khi đã xác định được loại phòng và tổng số ngày lưu trú thực tế"*.
   - Ràng buộc này giúp mô hình không bị "ảo giác" (hallucination) gọi hàm tính tiền sớm khi chưa kiểm tra tính khả dụng của phòng hoặc chưa có đủ thông tin ngày lưu trú.

4. **Xác định rõ dữ liệu đầu ra mong đợi (Output Expectation):**
   - Ghi rõ `getRoomAvailability` trả về *"trạng thái và đơn giá mỗi đêm"*, giúp LLM nắm được bước tiếp theo trong chuỗi suy luận (ReAct - Reasoning and Acting) để lấy đơn giá đó phục vụ cho việc tính toán tổng chi phí nếu cần.

---

### 3. Phân tích các phương án loại trừ:

#### ❌ Nhược điểm & Rủi ro của Phương án A (Mô tả tối giản):
- **Ngữ cảnh quá nghèo nàn (Insufficient Context):**
  - Mô tả như *"Check phòng trống khách sạn"* hay *"Tính toán giá tiền phòng"* quá ngắn gọn, thiếu thông tin về tham số đầu vào.
- **Rủi ro sai lệch tham số (Parameter Hallucination):**
  - LLM không biết `checkInDate` và `checkOutDate` phải theo format nào (ví dụ: `19/08/2026`, `2026/08/19` hay `2026-08-19`), dẫn đến việc truyền sai định dạng chuỗi gây `DateTimeParseException` tại backend.
- **Dễ nhầm lẫn luồng gọi Tool (Tool Ambiguity):**
  - Khi người dùng hỏi *"Phòng Deluxe giá bao nhiêu một ngày?"*, LLM có thể bị phân vân giữa việc gọi `getRoomAvailability` (để xem giá theo ngày) và `calculateTotalPrice` (tính tiền phòng), dẫn đến việc kích hoạt sai công cụ hoặc yêu cầu thiếu tham số.

#### ❌ Nhược điểm & Rủi ro của Phương án C (Mô tả kỹ thuật nội bộ):
- **Rò rỉ chi tiết cài đặt và sai đối tượng tiếp nhận (Implementation Leakage):**
  - Mô tả nhắc đến `BookingService`, `MySQL DB`, `JPA`, `bảng room_status`, kiểu dữ liệu `double`, `tích của đơn giá phòng...`. Đây là các chi tiết kỹ thuật nội bộ tầng backend.
  - LLM cần hiểu **nghiệp vụ (What to do)** thay vì **cách thức backend xử lý bên dưới (How it is implemented)**. LLM không có quyền truy cập trực tiếp MySQL DB hay class Java để các thông tin này có ý nghĩa.
- **Lãng phí Token & Gây nhiễu Context (Context Noise & Token Overhead):**
  - Các thông tin kỹ thuật nội bộ làm tiêu tốn context window và tăng chi phí token của mỗi API call mà không mang lại giá trị định hướng suy luận.
  - Việc đưa quá nhiều thuật ngữ kỹ thuật có thể làm LLM bị "nhiễu" sự chú ý (Attention mechanism), giảm độ chính xác khi trích xuất thực thể từ câu hỏi của người dùng.
- **Thiếu các ràng buộc nghiệp vụ quan trọng:**
  - Giống như Phương án A, Phương án C hoàn toàn bỏ qua việc hướng dẫn định dạng ngày (`yyyy-MM-dd`), ví dụ giá trị mẫu, và thứ tự ưu tiên gọi tool.

---

## 🎯 Kết luận
Trong Spring AI (cũng như Function Calling của OpenAI/Gemini/Ollama), **Description chính là System Prompt thu nhỏ dành riêng cho Tool**. Do đó, **Phương án B** đáp ứng trọn vẹn tiêu chuẩn: **Rõ ràng về nghiệp vụ - Tường minh về tham số - Chặt chẽ về thứ tự thực thi**.
