# SmartStay AI – Ứng dụng Hỗ trợ Vận hành & Trải nghiệm Khách hàng Nhà hàng – Khách sạn

**SmartStay AI** là ứng dụng di động Android hỗ trợ khách lưu trú và nhân viên lễ tân/phục vụ trong việc tra cứu thông tin, đặt dịch vụ và xử lý yêu cầu nhanh chóng ngay trên điện thoại. Ứng dụng giải quyết bài toán khách nước ngoài gặp rào cản ngôn ngữ khi đọc thực đơn, hóa đơn hoặc nội quy phòng, đồng thời giúp nhân viên giảm tải các câu hỏi lặp lại như hỏi giờ check-in/check-out, gợi ý món ăn theo dị ứng hoặc tra cứu tiện ích khách sạn. Người dùng mục tiêu bao gồm **khách du lịch nội địa và quốc tế**, cùng **nhân viên lễ tân – phục vụ nhà hàng/khách sạn quy mô vừa và nhỏ**. Hệ thống hỗ trợ lưu trữ lịch sử tra cứu, thực đơn và yêu cầu dịch vụ cục bộ bằng Room DB để hoạt động ổn định cả khi mất kết nối mạng.

## Thành viên & Phân công (Vertical Slicing)

| Họ và tên | MSSV | Vai trò | Phạm vi phụ trách chính |
| :--- | :--- | :--- | :--- |
| Lê Nguyễn Đăng Khoa | 2500112301 | Tech Lead | Thiết kế kiến trúc tổng thể (MVVM/Clean), quản lý Git workflow, review PR và tích hợp luồng chính |
| [Họ tên thành viên 2] | [MSSV] | AI & Networking | Tích hợp Gemini API (Text/Multimodal), cấu hình CameraX + ML Kit, xử lý request/response và lỗi mạng |
| [Họ tên thành viên 3] | [MSSV] | Room DB | Thiết kế Entity, DAO, Database lưu trữ lịch sử quét menu, hóa đơn, ghi chú phòng và cache offline |
| [Họ tên thành viên 4] | [MSSV] | UI & Kiểm thử | Xây dựng giao diện các màn hình chính, quản lý trạng thái UI (Loading/Success/Error) và kiểm thử end-to-end |

## Hướng AI dự kiến tích hợp

- **CameraX + ML Kit (OCR / Object Detection):**
    - Quét trực tiếp **thực đơn (Menu)**, **hóa đơn thanh toán** hoặc **biển chỉ dẫn** bằng camera để trích xuất văn bản (OCR) nhanh chóng ngay trên thiết bị.
    - Hỗ trợ nhận diện món ăn hoặc vật dụng trong phòng khách sạn để gợi ý hướng dẫn sử dụng nhanh.
- **Gemini API (Text / Multimodal):**
    - **Trợ lý lễ tân ảo (Concierge Chatbot):** Giải đáp thắc mắc 24/7 về giờ nhận/trả phòng, tiện ích khách sạn, gợi ý lịch trình ăn uống – tham quan quanh khu vực.
    - **Phân tích ảnh kết hợp văn bản (Multimodal):** Dịch và giải thích chi tiết món ăn từ ảnh menu vừa quét (nguyên liệu, cảnh báo dị ứng, khẩu phần phù hợp) hoặc tóm tắt hóa đơn nhà hàng.
- **Luồng phối hợp:** Dùng CameraX + ML Kit để quét và trích xuất chữ thô offline trước, sau đó gửi nội dung/ảnh chọn lọc lên Gemini API để phân tích, dịch thuật và tư vấn thông minh cho khách hàng.