# Câu 2: Mô hình thác nước (Waterfall Model)

## a. Khái niệm
Mô hình thác nước (Waterfall Model) là **một mô hình phát triển phần mềm tuần tự**, trong đó các giai đoạn được thực hiện lần lượt, giai đoạn sau chỉ bắt đầu khi giai đoạn trước đã hoàn thành.
👉 Giống như nước chảy từ thác cao xuống — vì vậy gọi là mô hình “thác nước”.

---

## b. Các giai đoạn trong mô hình thác nước

| STT | Giai đoạn | Mô tả |
|-----|------------|-------|
| 1 | **Phân tích yêu cầu (Requirement Analysis)** | Xác định rõ mục tiêu, chức năng và yêu cầu của hệ thống phần mềm. |
| 2 | **Thiết kế hệ thống (System Design)** | Thiết kế kiến trúc, giao diện, cơ sở dữ liệu và mô hình xử lý. |
| 3 | **Lập trình (Implementation)** | Viết mã nguồn để hiện thực hoá bản thiết kế, tạo ra phần mềm. |
| 4 | **Kiểm thử (Testing)** | Kiểm tra, phát hiện và sửa lỗi trong phần mềm. |
| 5 | **Triển khai (Deployment)** | Cài đặt phần mềm lên hệ thống thực tế cho người dùng. |
| 6 | **Bảo trì (Maintenance)** | Sửa lỗi, cập nhật, nâng cấp phần mềm theo yêu cầu mới. |

---

## c. Ưu điểm
- Quy trình rõ ràng, dễ hiểu, dễ quản lý.
- Mỗi giai đoạn có mục tiêu và tài liệu cụ thể.
- Phù hợp cho các dự án **có yêu cầu rõ ràng, ổn định từ đầu**.

---

## d. Nhược điểm
- Khó thay đổi khi yêu cầu mới phát sinh.
- Nếu có lỗi ở giai đoạn trước, phát hiện muộn sẽ rất tốn thời gian sửa.
- Không phù hợp với dự án lớn, phức tạp hoặc yêu cầu linh hoạt.

---

## e. Ví dụ minh họa
Phát triển phần mềm **quản lý thư viện**:
1. **Phân tích yêu cầu**: Thu thập yêu cầu từ nhân viên thư viện.
2. **Thiết kế**: Lên sơ đồ ERD, thiết kế giao diện và cấu trúc cơ sở dữ liệu.
3. **Lập trình**: Viết mã bằng C# hoặc Java.
4. **Kiểm thử**: Chạy thử chức năng mượn – trả sách.
5. **Triển khai**: Cài đặt phần mềm vào hệ thống thư viện.
6. **Bảo trì**: Cập nhật tính năng tìm kiếm nâng cao khi có yêu cầu mới.