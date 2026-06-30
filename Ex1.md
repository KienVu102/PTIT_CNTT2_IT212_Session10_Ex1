# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án: Chọn **Phương án B (Antigravity + Index toàn bộ dự án)**

### Lý do lựa chọn

- Antigravity có thể **index toàn bộ mã nguồn** của dự án Guai-api, giúp AI hiểu được mối liên hệ giữa Controller, Service, Repository, Security Filter và các lớp liên quan.
- AI có khả năng **theo dõi toàn bộ luồng xử lý (end-to-end)** từ API `/api/v1/checkout` thay vì chỉ phân tích từng file riêng lẻ.
- Prompt yêu cầu AI đóng vai **System Analyst**, từ đó tạo ra tài liệu theo đúng định dạng SRS với các mục:
  - Pre-conditions
  - Main Flow
  - Exceptions
- AI có thể tự động truy vết (trace) các lời gọi hàm, dependency và business logic giữa nhiều package mà không cần người dùng phải sao chép từng đoạn code.
- Hạn chế tối đa việc bỏ sót logic nghiệp vụ nằm ở các lớp khác nhau.
- Tiết kiệm thời gian vì chỉ cần index dự án một lần, sau đó có thể đặt nhiều câu hỏi khác nhau về hệ thống.
- Đây là phương pháp tận dụng đúng sức mạnh được học ở Session 10: **AI hiểu toàn bộ codebase thay vì chỉ hiểu từng đoạn mã.**

---

## Lý do loại trừ Phương án A (VSCode + GitHub Copilot)

- Copilot chủ yếu phân tích **file đang mở hoặc đoạn code được chọn**.
- Không có cái nhìn tổng thể về toàn bộ hệ thống.
- Người dùng phải tự đọc và ghép thông tin từ nhiều file khác nhau.
- Dễ bỏ sót các luồng xử lý nằm ở Service, Repository hoặc Security Filter.
- Không tự động tổng hợp thành Use Case hoàn chỉnh theo chuẩn SRS.
- Khi dự án lớn, việc mở từng file và hỏi nhiều lần rất mất thời gian.

### Rủi ro

- **Context Loss:** AI chỉ nhìn thấy từng đoạn code riêng lẻ nên không hiểu đầy đủ toàn bộ Checkout Flow.
- Có thể giải thích đúng từng hàm nhưng sai hoặc thiếu khi ghép thành quy trình nghiệp vụ hoàn chỉnh.

---

## Lý do loại trừ Phương án C (Copy code vào ChatGPT/Gemini)

- Phải sao chép thủ công nhiều file, rất mất thời gian.
- Dễ quên hoặc bỏ sót file quan trọng.
- Bị giới hạn độ dài context nên khi dự án lớn không thể đưa toàn bộ mã nguồn vào một lần.
- AI không có khả năng truy cập trực tiếp các dependency hoặc file chưa được cung cấp.
- Khi code thay đổi phải copy lại toàn bộ.

### Rủi ro

- **Context Loss rất cao** do chỉ cung cấp một phần mã nguồn.
- AI có thể suy luận sai luồng xử lý vì thiếu các class hoặc method liên quan.
- Kết quả SRS có nguy cơ thiếu bước xử lý, điều kiện kiểm tra hoặc logic bảo mật.

---

# Kết luận

**Phương án B là lựa chọn tối ưu nhất** vì Antigravity có khả năng index toàn bộ codebase, hiểu mối liên kết giữa các thành phần của hệ thống, giảm thiểu thất thoát ngữ cảnh (context loss) và tự động tổng hợp logic nghiệp vụ thành tài liệu SRS đầy đủ, chính xác và tiết kiệm thời gian hơn nhiều so với hai phương án còn lại.
