# 03. WBS - Cấu trúc phân rã công việc

## Sơ đồ WBS 3 cấp

```text
1. Dự án quản lý chi tiêu cho sinh viên
├── 1.1. Khởi tạo và phân tích
│   ├── 1.1.1. Xác định bài toán và stakeholders
│   ├── 1.1.2. Thu thập yêu cầu nghiệp vụ
│   └── 1.1.3. Xác định phạm vi và tiêu chí nghiệm thu
├── 1.2. Thiết kế
│   ├── 1.2.1. Thiết kế quy trình và use case
│   ├── 1.2.2. Thiết kế kiến trúc và cơ sở dữ liệu
│   └── 1.2.3. Thiết kế giao diện prototype
├── 1.3. Phát triển
│   ├── 1.3.1. Xây dựng backend và API
│   ├── 1.3.2. Xây dựng frontend
│   └── 1.3.3. Tích hợp dữ liệu và cảnh báo ngân sách
├── 1.4. Kiểm thử và đánh giá
│   ├── 1.4.1. Viết kịch bản kiểm thử
│   ├── 1.4.2. Kiểm thử chức năng và giao diện
│   └── 1.4.3. Sửa lỗi và thu thập phản hồi
└── 1.5. Đóng gói và bàn giao
    ├── 1.5.1. Viết tài liệu hướng dẫn
    ├── 1.5.2. Chuẩn bị báo cáo và slide
    └── 1.5.3. Tổng hợp hồ sơ và demo cuối
```

## Từ điển WBS

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :--- | :--- | :--- | :--- |
| 1.1.1 | Xác định bài toán và stakeholders | Phân tích nhu cầu, đối tượng sử dụng và các bên liên quan | Danh sách stakeholders và phân tích bối cảnh |
| 1.1.2 | Thu thập yêu cầu nghiệp vụ | Tổng hợp chức năng, luồng sử dụng và dữ liệu cần quản lý | Danh sách yêu cầu chức năng và phi chức năng |
| 1.1.3 | Xác định phạm vi | Xác định in-scope, out-of-scope, giả định và ràng buộc | Tuyên bố phạm vi đã thống nhất |
| 1.2.1 | Thiết kế quy trình và use case | Mô tả luồng ghi giao dịch, đặt ngân sách và nhận cảnh báo | Sơ đồ use case và luồng nghiệp vụ |
| 1.2.2 | Thiết kế kiến trúc và cơ sở dữ liệu | Xác định thành phần hệ thống, API và mô hình dữ liệu | Sơ đồ kiến trúc và sơ đồ cơ sở dữ liệu |
| 1.2.3 | Thiết kế giao diện prototype | Thiết kế màn hình quản lý thu chi, ngân sách và báo cáo | Wireframe hoặc mockup giao diện |
| 1.3.1 | Xây dựng backend và API | Lập trình nghiệp vụ, API, xác thực cơ bản và truy xuất dữ liệu | Backend/API có thể chạy |
| 1.3.2 | Xây dựng frontend | Lập trình các màn hình người dùng và gọi API | Giao diện frontend hoàn chỉnh cơ bản |
| 1.3.3 | Tích hợp dữ liệu và cảnh báo | Kết nối frontend/backend và tính toán ngưỡng ngân sách | Luồng dữ liệu và cảnh báo hoạt động |
| 1.4.1 | Viết kịch bản kiểm thử | Xây dựng test case cho chức năng giao dịch và ngân sách | Danh sách kịch bản kiểm thử |
| 1.4.2 | Kiểm thử chức năng và giao diện | Chạy kiểm thử dọc theo user journey và ghi lại lỗi | Biên bản kiểm thử và danh sách defect |
| 1.4.3 | Sửa lỗi và thu thập phản hồi | Khắc phục lỗi ưu tiên và điều chỉnh theo phản hồi nội bộ | Phiên bản prototype ổn định hơn |
| 1.5.1 | Viết tài liệu hướng dẫn | Hướng dẫn cài đặt, chạy demo và sử dụng chức năng | README hoặc hướng dẫn người dùng |
| 1.5.2 | Chuẩn bị báo cáo và slide | Tổng hợp kết quả, kiến trúc, WBS, RACI và demo | Báo cáo đồ án và slide thuyết trình |
| 1.5.3 | Tổng hợp hồ sơ và demo cuối | Kiểm tra toàn bộ file, commit/push và thử nghiệm demo | Bộ hồ sơ hoàn chỉnh trên nhánh nhóm |

## Phân công biên soạn

Người phụ trách chính: **Nguyễn Văn Đạt**.
