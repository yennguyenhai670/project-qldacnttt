# 03. WBS - Cấu trúc phân rã công việc

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`)

---

## 1. Sơ đồ WBS 3 cấp (Work Breakdown Structure)

```mermaid
flowchart TD
    W1["1. Dự án quản lý chi tiêu cho sinh viên"]

    W1 --> W11["1.1. Khởi tạo và phân tích"]
    W1 --> W12["1.2. Thiết kế"]
    W1 --> W13["1.3. Phát triển"]
    W1 --> W14["1.4. Kiểm thử và đánh giá"]
    W1 --> W15["1.5. Đóng gói và bàn giao"]

    W11 --> W111["1.1.1. Xác định bài toán và stakeholders"]
    W11 --> W112["1.1.2. Thu thập yêu cầu nghiệp vụ"]
    W11 --> W113["1.1.3. Xác định phạm vi và tiêu chí nghiệm thu"]

    W12 --> W121["1.2.1. Thiết kế quy trình và use case"]
    W12 --> W122["1.2.2. Thiết kế kiến trúc và cơ sở dữ liệu"]
    W12 --> W123["1.2.3. Thiết kế giao diện prototype"]

    W13 --> W131["1.3.1. Xây dựng backend và API"]
    W13 --> W132["1.3.2. Xây dựng frontend"]
    W13 --> W133["1.3.3. Tích hợp dữ liệu và cảnh báo ngân sách"]

    W14 --> W141["1.4.1. Viết kịch bản kiểm thử"]
    W14 --> W142["1.4.2. Kiểm thử chức năng và giao diện"]
    W14 --> W143["1.4.3. Sửa lỗi và thu thập phản hồi"]

    W15 --> W151["1.5.1. Viết tài liệu hướng dẫn"]
    W15 --> W152["1.5.2. Chuẩn bị báo cáo và slide"]
    W15 --> W153["1.5.3. Tổng hợp hồ sơ và demo cuối"]
```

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

---

## 2. Từ điển WBS (WBS Dictionary)

| Mã WBS | Cấp | Tên gói công việc | Mô tả chi tiết công việc | Đầu ra dự kiến | Phụ trách chính (RACI) |
| :---: | :-: | :--- | :--- | :--- | :--- |
| **1.1** | 2 | **Khởi tạo và phân tích** | Thiết lập nền tảng quản lý dự án, khảo sát nhu cầu người dùng và chốt đường cơ sở phạm vi (Scope Baseline). | Bộ hồ sơ khởi tạo, phân tích yêu cầu và phạm vi | PM & BA |
| `1.1.1` | 3 | Xác định bài toán và stakeholders | Phân tích bối cảnh chi tiêu của sinh viên, mục tiêu SMART, đối tượng sử dụng và các bên liên quan chính. | `01_tong_quan_va_muc_tieu.md`, danh sách stakeholders | Nguyễn Hải Yến |
| `1.1.2` | 3 | Thu thập yêu cầu nghiệp vụ | Khảo sát nhu cầu thu chi của sinh viên, tổng hợp yêu cầu chức năng/phi chức năng, phân loại ưu tiên theo MoSCoW và xác định quy tắc cảnh báo ngân sách. | Tài liệu thu thập yêu cầu & phân tích nghiệp vụ (`docs/01_project_charter/`) | Nguyễn Thùy Dương & Nguyễn Văn Đạt |
| `1.1.3` | 3 | Xác định phạm vi và tiêu chí nghiệm thu | Phân định rõ In-Scope, Out-of-Scope, giả định, ràng buộc và tiêu chí nghiệm thu cho từng sản phẩm bàn giao (`D01`–`D06`). | `02_tuyen_bo_pham_vi.md` đã thống nhất | Nguyễn Thùy Dương |
| **1.2** | 2 | **Thiết kế** | Chuẩn hóa mô hình nghiệp vụ, kiến trúc kỹ thuật, CSDL và giao diện trước khi lập trình. | Bộ tài liệu thiết kế hệ thống | BA & Kỹ thuật |
| `1.2.1` | 3 | Thiết kế quy trình và use case | Xây dựng bảng Use Case, luồng nghiệp vụ ghi nhận giao dịch, thiết lập hạn mức và kích hoạt cảnh báo vượt ngân sách. | Đặc tả Use Case & sơ đồ luồng nghiệp vụ | Nguyễn Thùy Dương & Nguyễn Văn Đạt |
| `1.2.2` | 3 | Thiết kế kiến trúc và cơ sở dữ liệu | Xác định kiến trúc ứng dụng web, thiết kế các bảng dữ liệu (`users`, `categories`, `transactions`, `budgets`, `alerts`) và hợp đồng API. | Sơ đồ kiến trúc & sơ đồ ERD/CSDL | Nguyễn Văn Đạt |
| `1.2.3` | 3 | Thiết kế giao diện prototype | Thiết kế wireframe/mockup cho các màn hình: Đăng nhập, Sổ thu/chi, Thiết lập ngân sách, Dashboard và Cảnh báo. | Bộ wireframe/mockup giao diện | Nguyễn Văn Đạt |
| **1.3** | 2 | **Phát triển** | Hiện thực hóa các chức năng cốt lõi trong phạm vi `In-Scope` thành prototype chạy ổn định. | Mã nguồn ứng dụng web (`src/`) | Kỹ thuật & Dev |
| `1.3.1` | 3 | Xây dựng backend và API | Lập trình xác thực người dùng, CRUD danh mục, CRUD giao dịch thu/chi, thiết lập ngân sách và API tổng hợp dữ liệu. | Backend & REST API hoạt động | Nguyễn Văn Đạt |
| `1.3.2` | 3 | Xây dựng frontend | Lập trình giao diện nhập thu/chi nhanh, bộ lọc theo tháng/danh mục, Dashboard biểu đồ trực quan và hiển thị cảnh báo. | Giao diện frontend responsive cơ bản | Nguyễn Thành Long |
| `1.3.3` | 3 | Tích hợp dữ liệu và cảnh báo ngân sách | Kết nối frontend với backend, cài đặt logic tính tỷ lệ sử dụng ngân sách và sinh cảnh báo tự động theo các ngưỡng cấu hình. | Luồng dữ liệu & cảnh báo hoạt động đồng bộ | Nguyễn Văn Đạt & Nguyễn Thành Long |
| **1.4** | 2 | **Kiểm thử và đánh giá** | Đảm bảo chất lượng chức năng, kiểm soát rủi ro sai sót nghiệp vụ và hoàn thiện theo phản hồi. | Bộ test case, test report & bản sửa lỗi | QA & Nhóm dự án |
| `1.4.1` | 3 | Viết kịch bản kiểm thử | Xây dựng bộ test case cho các luồng thu/chi, thiết lập ngân sách, kiểm tra biên cảnh báo và chuẩn bị dữ liệu mẫu. | Danh sách kịch bản kiểm thử (`Test Cases`) | Nguyễn Thành Long |
| `1.4.2` | 3 | Kiểm thử chức năng và giao diện | Chạy kiểm thử toàn bộ user journey trên trình duyệt máy tính và thiết bị di động, ghi nhận lỗi vào danh sách defect. | Biên bản kiểm thử & danh sách lỗi (`Defect Log`) | Nguyễn Thành Long |
| `1.4.3` | 3 | Sửa lỗi và thu thập phản hồi | Khắc phục các lỗi ưu tiên cao, rà soát rủi ro phát sinh và điều chỉnh giao diện/nghiệp vụ theo phản hồi thử nghiệm nội bộ. | Phiên bản prototype ổn định & sổ rủi ro cập nhật | Nguyễn Văn Đạt & Nguyễn Thành Long |
| **1.5** | 2 | **Đóng gói và bàn giao** | Hoàn thiện tài liệu, chuẩn hóa hồ sơ trên GitHub và sẵn sàng trình bày demo. | Hồ sơ đồ án hoàn chỉnh (`nhom09-66httt1/`) | Cả nhóm |
| `1.5.1` | 3 | Viết tài liệu hướng dẫn | Soạn hướng dẫn cài đặt môi trường, nạp dữ liệu mẫu, chạy ứng dụng và hướng dẫn sử dụng các chức năng chính. | `README.md` & tài liệu hướng dẫn người dùng | Nguyễn Thành Long |
| `1.5.2` | 3 | Chuẩn bị báo cáo và slide | Tổng hợp nội dung phân tích phạm vi, WBS, RACI, thiết kế, kết quả kiểm thử và kiểm soát rủi ro vào báo cáo và slide thuyết trình. | Báo cáo đồ án (`docs/baocao_doan.pdf`) & Slide | Nguyễn Thành Long |
| `1.5.3` | 3 | Tổng hợp hồ sơ và demo cuối | Rà soát chéo toàn bộ tài liệu, kiểm tra điều kiện commit trên nhánh `nhom09-66httt1`, chạy tổng duyệt demo trước khi nộp bài. | Bộ hồ sơ hoàn chỉnh trên nhánh nhóm | Nguyễn Hải Yến |

---

## 3. Ghi chú kiểm soát đồng bộ WBS

- Cấu trúc WBS gồm **3 cấp** (Cấp 1: `1` -> Cấp 2: `1.1`–`1.5` -> Cấp 3: `1.1.1`–`1.5.3`), khớp 1-1 với ma trận trách nhiệm RACI tại tệp `04_raci_va_kiem_soat_pham_vi.md`.
- Mọi thay đổi phát sinh làm thêm, sửa hoặc bỏ gói công việc WBS phải đi qua quy trình **Change Request (CR)** trước khi cập nhật tài liệu Baseline.

## Phân công biên soạn

Người phụ trách chính: **Nguyễn Văn Đạt** (`2451160755`).
