# 03. WBS - Cấu trúc phân rã công việc

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`)

---

## 1. Sơ đồ WBS 3 cấp (Work Breakdown Structure)

```mermaid
flowchart TD
    W1["1. Web quản lý chi tiêu, cảnh báo ngân sách và đánh giá dự đoán"]

    W1 --> W11["1.1. Khởi tạo và phân tích"]
    W1 --> W12["1.2. Thiết kế"]
    W1 --> W13["1.3. Phát triển"]
    W1 --> W14["1.4. Kiểm thử và đánh giá"]
    W1 --> W15["1.5. Đóng gói và bàn giao"]

    W11 --> W111["1.1.1. Xác định bài toán và stakeholders"]
    W11 --> W112["1.1.2. Thu thập yêu cầu nghiệp vụ"]
    W11 --> W113["1.1.3. Xác định phạm vi và tiêu chí nghiệm thu"]
    W11 --> W114["1.1.4. Xác định dữ liệu và phương pháp đánh giá"]

    W12 --> W121["1.2.1. Thiết kế quy trình và use case"]
    W12 --> W122["1.2.2. Thiết kế kiến trúc và cơ sở dữ liệu"]
    W12 --> W123["1.2.3. Thiết kế giao diện prototype"]
    W12 --> W124["1.2.4. Thiết kế luồng dự đoán chi tiêu"]

    W13 --> W131["1.3.1. Xây dựng backend và API"]
    W13 --> W132["1.3.2. Xây dựng frontend"]
    W13 --> W133["1.3.3. Tích hợp dữ liệu và cảnh báo ngân sách"]
    W13 --> W134["1.3.4. Xây dựng và tích hợp phương pháp dự đoán"]

    W14 --> W141["1.4.1. Viết kịch bản kiểm thử"]
    W14 --> W142["1.4.2. Kiểm thử chức năng và giao diện"]
    W14 --> W143["1.4.3. Sửa lỗi và thu thập phản hồi"]
    W14 --> W144["1.4.4. Đánh giá độ chính xác dự đoán"]

    W15 --> W151["1.5.1. Viết tài liệu hướng dẫn"]
    W15 --> W152["1.5.2. Chuẩn bị báo cáo và slide"]
    W15 --> W153["1.5.3. Tổng hợp hồ sơ và demo cuối"]
```

```text
1. Web quản lý chi tiêu, cảnh báo ngân sách và đánh giá dự đoán
├── 1.1. Khởi tạo và phân tích
│   ├── 1.1.1. Xác định bài toán và stakeholders
│   ├── 1.1.2. Thu thập yêu cầu nghiệp vụ
│   ├── 1.1.3. Xác định phạm vi và tiêu chí nghiệm thu
│   └── 1.1.4. Xác định dữ liệu và phương pháp đánh giá
├── 1.2. Thiết kế
│   ├── 1.2.1. Thiết kế quy trình và use case
│   ├── 1.2.2. Thiết kế kiến trúc và cơ sở dữ liệu
│   ├── 1.2.3. Thiết kế giao diện prototype
│   └── 1.2.4. Thiết kế luồng dự đoán chi tiêu
├── 1.3. Phát triển
│   ├── 1.3.1. Xây dựng backend và API
│   ├── 1.3.2. Xây dựng frontend
│   ├── 1.3.3. Tích hợp dữ liệu và cảnh báo ngân sách
│   └── 1.3.4. Xây dựng và tích hợp phương pháp dự đoán
├── 1.4. Kiểm thử và đánh giá
│   ├── 1.4.1. Viết kịch bản kiểm thử
│   ├── 1.4.2. Kiểm thử chức năng và giao diện
│   ├── 1.4.3. Sửa lỗi và thu thập phản hồi
│   └── 1.4.4. Đánh giá độ chính xác dự đoán
└── 1.5. Đóng gói và bàn giao
    ├── 1.5.1. Viết tài liệu hướng dẫn
    ├── 1.5.2. Chuẩn bị báo cáo và slide
    └── 1.5.3. Tổng hợp hồ sơ và demo cuối
```

---

## 2. Từ điển WBS (WBS Dictionary)

| Mã WBS | Cấp | Tên gói công việc | Mô tả chi tiết công việc | Đầu ra dự kiến | Phụ trách chính (RACI) |
| :---: | :-: | :--- | :--- | :--- | :--- |
| **1.1** | 2 | **Khởi tạo và phân tích** | Thiết lập nền tảng quản lý dự án, khảo sát nhu cầu người dùng và chốt đường cơ sở phạm vi (Scope Baseline). | Bộ hồ sơ khởi tạo, phân tích yêu cầu và phạm vi | PM & BA |
| `1.1.1` | 3 | Xác định bài toán và stakeholders | Phân tích bối cảnh chi tiêu của sinh viên, nhu cầu dự đoán chi tiêu, mục tiêu SMART, đối tượng sử dụng và các bên liên quan chính. | `01_tong_quan_va_muc_tieu.md`, danh sách stakeholders | Nguyễn Hải Yến |
| `1.1.2` | 3 | Thu thập yêu cầu nghiệp vụ | Khảo sát nhu cầu thu chi và tham khảo dự đoán của sinh viên; tổng hợp yêu cầu chức năng/phi chức năng, MoSCoW, cảnh báo và dự đoán. | Tài liệu thu thập yêu cầu & phân tích nghiệp vụ (`docs/01_project_charter/`) | Nguyễn Thùy Dương & Nguyễn Văn Đạt |
| `1.1.3` | 3 | Xác định phạm vi và tiêu chí nghiệm thu | Phân định In-Scope, Out-of-Scope, giả định, ràng buộc và tiêu chí nghiệm thu cho các sản phẩm bàn giao (`D01`–`D07`). | `02_tuyen_bo_pham_vi.md` đã thống nhất | Nguyễn Thùy Dương |
| `1.1.4` | 3 | Xác định dữ liệu và phương pháp đánh giá | Thu thập, chuẩn bị và làm sạch dữ liệu mẫu giả lập 12 tháng (`Ẩn-02`); chốt cấu trúc dữ liệu chi tiêu theo tháng, cửa sổ 3 tháng, tập kiểm thử 3 tháng cuối và cách tính MAE/RMSE. | Đặc tả dữ liệu, bộ dữ liệu mẫu sạch và phương pháp đánh giá | Nguyễn Thùy Dương & Nguyễn Văn Đạt |
| **1.2** | 2 | **Thiết kế** | Chuẩn hóa mô hình nghiệp vụ, kiến trúc kỹ thuật, CSDL và giao diện trước khi lập trình. | Bộ tài liệu thiết kế hệ thống | BA & Kỹ thuật |
| `1.2.1` | 3 | Thiết kế quy trình và use case | Xây dựng Use Case/luồng nghiệp vụ giao dịch, ngân sách, cảnh báo, xem dự đoán và đánh giá phương pháp. | Đặc tả Use Case & sơ đồ luồng nghiệp vụ | Nguyễn Thùy Dương & Nguyễn Văn Đạt |
| `1.2.2` | 3 | Thiết kế kiến trúc và cơ sở dữ liệu | Xác định kiến trúc ứng dụng web, thiết kế các bảng dữ liệu (`users`, `categories`, `transactions`, `budgets`, `alerts`) và hợp đồng API. | Sơ đồ kiến trúc & sơ đồ ERD/CSDL | Nguyễn Văn Đạt |
| `1.2.3` | 3 | Thiết kế giao diện prototype | Thiết kế wireframe/mockup cho đăng nhập, Sổ thu/chi, Ngân sách, Dashboard, Cảnh báo và khu vực dự đoán chi tiêu. | Bộ wireframe/mockup giao diện | Nguyễn Văn Đạt |
| `1.2.4` | 3 | Thiết kế luồng dự đoán chi tiêu | Đặc tả tổng hợp chi theo tháng, điều kiện đủ dữ liệu, trung bình trượt/trung bình trượt có trọng số `1:2:3`, API và cách trình bày dự đoán. | Đặc tả thuật toán đơn giản và luồng giao diện/API | Nguyễn Văn Đạt & Nguyễn Thành Long |
| **1.3** | 2 | **Phát triển** | Hiện thực hóa các chức năng cốt lõi trong phạm vi `In-Scope` thành prototype chạy ổn định. | Mã nguồn ứng dụng web (`src/`) | Kỹ thuật & Dev |
| `1.3.1` | 3 | Xây dựng backend và API | Lập trình xác thực người dùng, CRUD danh mục, CRUD giao dịch thu/chi, thiết lập ngân sách và API tổng hợp dữ liệu. | Backend & REST API hoạt động | Nguyễn Văn Đạt |
| `1.3.2` | 3 | Xây dựng frontend | Lập trình giao diện nhập thu/chi nhanh, bộ lọc theo tháng/danh mục, Dashboard biểu đồ trực quan và hiển thị cảnh báo. | Giao diện frontend responsive cơ bản | Nguyễn Thành Long |
| `1.3.3` | 3 | Tích hợp dữ liệu và cảnh báo ngân sách | Kết nối frontend với backend, tính tỷ lệ sử dụng ngân sách và sinh cảnh báo theo các ngưỡng cấu hình. | Luồng dữ liệu & cảnh báo hoạt động đồng bộ | Nguyễn Văn Đạt & Nguyễn Thành Long |
| `1.3.4` | 3 | Xây dựng và tích hợp phương pháp dự đoán | Tổng hợp chi tiêu theo tháng; lập trình trung bình trượt và trung bình trượt có trọng số `1:2:3` trên 3 tháng gần nhất; cung cấp và hiển thị dự đoán trên web. | Hai phương pháp dự đoán được tích hợp và có thể chạy trên dữ liệu mẫu | Nguyễn Văn Đạt & Nguyễn Thành Long |
| **1.4** | 2 | **Kiểm thử và đánh giá** | Đảm bảo chất lượng chức năng, kiểm soát rủi ro sai sót nghiệp vụ và hoàn thiện theo phản hồi. | Bộ test case, test report & bản sửa lỗi | QA & Nhóm dự án |
| `1.4.1` | 3 | Viết kịch bản kiểm thử | Xây dựng test case cho giao dịch, ngân sách, cảnh báo, điều kiện đủ/thiếu lịch sử và kết quả hai phương pháp dự đoán. | Danh sách kịch bản kiểm thử (`Test Cases`) | Nguyễn Thành Long |
| `1.4.2` | 3 | Kiểm thử chức năng và giao diện | Kiểm thử user journey, dashboard, dự đoán và hiển thị thông báo trên trình duyệt máy tính/di động; ghi nhận lỗi. | Biên bản kiểm thử & danh sách lỗi (`Defect Log`) | Nguyễn Thành Long |
| `1.4.3` | 3 | Sửa lỗi và thu thập phản hồi | Khắc phục lỗi (bug fixing) ưu tiên cao, họp xử lý rủi ro phát sinh và điều chỉnh giao diện/nghiệp vụ theo phản hồi thử nghiệm nội bộ. | Phiên bản prototype ổn định, biên bản xử lý rủi ro & sổ rủi ro cập nhật | Nguyễn Văn Đạt & Nguyễn Thành Long |
| `1.4.4` | 3 | Đánh giá độ chính xác dự đoán | Chạy hai phương pháp trên cùng 3 tháng kiểm thử cuối của bộ dữ liệu tối thiểu 12 tháng; tính MAE/RMSE, so sánh và diễn giải giới hạn kết quả. | Bảng kết quả thực nghiệm và nhận xét trong báo cáo | Nguyễn Thùy Dương & Nguyễn Thành Long |
| **1.5** | 2 | **Đóng gói và bàn giao** | Hoàn thiện tài liệu, chuẩn hóa hồ sơ trên GitHub và sẵn sàng trình bày demo. | Hồ sơ đồ án hoàn chỉnh (`nhom09-66httt1/`) | Cả nhóm |
| `1.5.1` | 3 | Viết tài liệu hướng dẫn | Soạn hướng dẫn cài đặt môi trường, nạp dữ liệu mẫu, chạy ứng dụng và hướng dẫn sử dụng các chức năng chính. | `README.md` & tài liệu hướng dẫn người dùng | Nguyễn Thành Long |
| `1.5.2` | 3 | Chuẩn bị báo cáo và slide | Chỉnh sửa, hoàn thiện tài liệu; viết báo cáo NCKH (phạm vi, WBS, RACI, thiết kế, kiểm thử, kiểm soát rủi ro); chuẩn bị slide và kịch bản bảo vệ. | Báo cáo đồ án (`docs/baocao_doan.pdf`), Slide & Kịch bản bảo vệ | Nguyễn Thành Long |
| `1.5.3` | 3 | Tổng hợp hồ sơ và demo cuối | Rà soát chéo toàn bộ tài liệu, kiểm tra điều kiện commit trên nhánh `nhom09-66httt1`, chạy tổng duyệt demo trước khi nộp bài. | Bộ hồ sơ hoàn chỉnh trên nhánh nhóm | Nguyễn Hải Yến |

---

## 3. Ghi chú kiểm soát đồng bộ WBS

- Cấu trúc WBS gồm **3 cấp** (Cấp 1: `1` -> Cấp 2: `1.1`–`1.5` -> Cấp 3: `1.1.1`–`1.5.3` cùng các gói `1.1.4`, `1.2.4`, `1.3.4`, `1.4.4`), khớp với ma trận trách nhiệm RACI tại tệp `04_raci_va_kiem_soat_pham_vi.md`.
- Hoạt động **họp nhóm định kỳ** xuyên suốt các giai đoạn `1.1`–`1.5` và công việc chuẩn bị/làm sạch dữ liệu mẫu được theo dõi bổ sung qua `Ẩn-01`, `Ẩn-02` tại `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (không làm thay đổi số lượng 19 gói WBS Cấp 3 trên GitHub Issues).
- Mọi thay đổi phát sinh làm thêm, sửa hoặc bỏ gói công việc WBS phải đi qua quy trình **Change Request (CR)** trước khi cập nhật tài liệu Baseline.

## Phân công biên soạn

Người phụ trách chính: **Nguyễn Văn Đạt** (`2451160755`).
