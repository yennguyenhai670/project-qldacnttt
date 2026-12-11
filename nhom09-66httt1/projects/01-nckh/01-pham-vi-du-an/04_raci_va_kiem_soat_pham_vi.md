# 04. RACI và kiểm soát phạm vi

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`)

---

## Ma trận RACI

Bảng RACI ánh xạ vai trò giữa các thành viên với các gói công việc WBS:

- **R - Responsible:** Người trực tiếp thực hiện.
- **A - Accountable:** Người chịu trách nhiệm cuối cùng và phê duyệt đầu ra.
- **C - Consulted:** Người được tham vấn trước khi quyết định.
- **I - Informed:** Người được thông báo về kết quả.

| Gói công việc WBS | Nguyễn Hải Yến - PM | Nguyễn Thùy Dương - BA | Nguyễn Văn Đạt - Tech Lead | Nguyễn Thành Long - Dev/QA |
| :--- | :---: | :---: | :---: | :---: |
| 1.1.1 Xác định bài toán và stakeholders | A/R | C | C | I |
| 1.1.2 Thu thập yêu cầu nghiệp vụ | A | R | R | C |
| 1.1.3 Xác định phạm vi và tiêu chí nghiệm thu | A | R | C | C |
| 1.1.4 Xác định dữ liệu và phương pháp đánh giá | A | R | R | C |
| 1.2.1 Thiết kế quy trình và use case | A | R | R | C |
| 1.2.2 Thiết kế kiến trúc và cơ sở dữ liệu | A | C | R | C |
| 1.2.3 Thiết kế giao diện prototype | A | C | R | C |
| 1.2.4 Thiết kế luồng dự đoán chi tiêu | A | C | R | R |
| 1.3.1 Xây dựng backend và API | A | C | R | C |
| 1.3.2 Xây dựng frontend | A | C | C | R |
| 1.3.3 Tích hợp dữ liệu và cảnh báo ngân sách | A | C | R | R |
| 1.3.4 Xây dựng và tích hợp phương pháp dự đoán | A | C | R | R |
| 1.4.1 Viết kịch bản kiểm thử | A | C | C | R |
| 1.4.2 Kiểm thử chức năng và giao diện | A | C | C | R |
| 1.4.3 Sửa lỗi và thu thập phản hồi | A | C | R | R |
| 1.4.4 Đánh giá độ chính xác dự đoán | A | R | C | R |
| 1.5.1 Viết tài liệu hướng dẫn | A | C | C | R |
| 1.5.2 Chuẩn bị báo cáo và slide | A | C | C | R |
| 1.5.3 Tổng hợp hồ sơ và demo cuối | A/R | C | C | C |

## Quy trình kiểm soát thay đổi phạm vi

### 1. Tiếp nhận đề xuất thay đổi

Mọi thành viên có thể tạo Change Request (CR), nêu rõ lý do, tài liệu hoặc chức năng bị ảnh hưởng, lợi ích mong muốn, nguồn lực cần thêm và ngày đề xuất.

### 2. Ghi nhận và phân tích

- PM ghi Change Request vào sổ theo dõi thay đổi.
- BA phân tích tác động đến yêu cầu, phạm vi, người dùng và deliverables.
- Tech Lead đánh giá tác động kỹ thuật, kiến trúc, dữ liệu và effort.
- Dev/QA đánh giá tác động đến tiến độ, kiểm thử, khối lượng lỗi và rủi ro.

### 3. Đánh giá tác động

CR phải xác định rõ tác động đến:

- Thời gian và lịch triển khai.
- Nhân lực và năng lực triển khai.
- Công nghệ, chi phí và rủi ro.
- Chất lượng và tiêu chí nghiệm thu.
- Các phụ thuộc và tài liệu liên quan.

### 4. Phê duyệt

- PM trình đề xuất và kết quả đánh giá với giảng viên hướng dẫn khi thay đổi ảnh hưởng mục tiêu, phạm vi, lịch trình hoặc chất lượng.
- PM hoặc cấp phê duyệt được giảng viên chỉ định quyết định: phê duyệt, từ chối hoặc trì hoãn.
- Nếu được phê duyệt, BA cập nhật phạm vi; Tech Lead cập nhật thiết kế/WBS; toàn nhóm cập nhật kế hoạch và tiến độ.

### 5. Cập nhật và theo dõi

- Cập nhật Change Log, Scope Statement, WBS, RACI và tài liệu liên quan.
- Thông báo trạng thái cho các stakeholders.
- Kiểm tra đầu ra thay đổi bằng test case hoặc tiêu chí nghiệm thu tương ứng.
- Không triển khai thay đổi chưa được phê duyệt.

## Change Request tối thiểu gồm

| Trường | Nội dung |
| :--- | :--- |
| Mã CR | CR-001, CR-002... |
| Người đề xuất | Tên thành viên |
| Ngày đề xuất | Ngày ghi nhận |
| Nội dung thay đổi | Chức năng, tài liệu hoặc ràng buộc đề xuất thay đổi |
| Lý do | Lý do kinh doanh hoặc kỹ thuật |
| Tác động | Thời gian, chi phí, nhân lực, rủi ro, chất lượng |
| Trạng thái | Chờ duyệt / Phê duyệt / Từ chối / Trì hoãn |
| Người phê duyệt | PM và/hoặc giảng viên hướng dẫn |

## Sổ theo dõi thay đổi mẫu (Change Log)

| Mã CR | Người đề xuất | Nội dung thay đổi | Tác động | Trạng thái | Người phê duyệt |
| :--- | :--- | :--- | :--- | :---: | :--- |
| CR-001 | Nguyễn Thành Long | Bổ sung ngưỡng cảnh báo sớm 80% bên cạnh ngưỡng vượt 100% | Thấp (không đổi lịch trình, tăng tính hữu ích cảnh báo) | Phê duyệt | PM (Nguyễn Hải Yến) |
| CR-002 | Thành viên nhóm | Tích hợp quét hóa đơn tự động bằng AI/OCR | Cao (vượt năng lực & thuộc Out-of-Scope tại tệp 02) | Từ chối | PM & GVHD |

## Phân công biên soạn

- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`).
- **Người hỗ trợ và rà soát:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Văn Đạt.
