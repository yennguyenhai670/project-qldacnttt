# HỒ SƠ KIỂM SOÁT RỦI RO VÀ QUẢN LÝ TÀI LIỆU

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Nguyễn Văn Đạt — MSV: `2451160755` *(Thành viên BA: Thu thập yêu cầu, phân tích nghiệp vụ, hỗ trợ kiểm soát rủi ro và tài liệu)*

---

## 1. Khung Đánh Giá Rủi Ro (Risk Assessment Matrix)

Mỗi rủi ro của dự án được lượng hóa theo 2 tiêu chí: **Xác suất xảy ra (`Probability`)** và **Mức độ ảnh hưởng (`Impact`)** để xác định mức độ ưu tiên xử lý:

| Xác suất \ Ảnh hưởng | Thấp (1) | Trung bình (2) | Cao (3) |
| :--- | :---: | :---: | :---: |
| **Cao (3)** | Trung bình (3) | Cao (6) | Rất cao (9) |
| **Trung bình (2)** | Thấp (2) | Trung bình (4) | Cao (6) |
| **Thấp (1)** | Thấp (1) | Thấp (2) | Trung bình (3) |

---

## 2. Sổ Đăng Ký Rủi Ro (Risk Register)

| Mã RR | Nhóm rủi ro | Mô tả rủi ro | Xác suất | Ảnh hưởng | Mức ưu tiên | Biện pháp phòng ngừa (Mitigation) | Phương án ứng phó (Contingency) | Người theo dõi |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **RSK-01** | Phạm vi | **Phình phạm vi (Scope Creep):** Tự ý bổ sung tính năng ngoài kế hoạch (ví dụ: liên kết ngân hàng, OCR hóa đơn, dự báo ML phức tạp) làm quá tải nguồn lực 4 sinh viên. | Cao | Cao | **Rất cao** | Khóa chặt bảng `In-Scope / Out-of-Scope` trong `02_tuyen_bo_pham_vi.md` và phân loại MoSCoW. | Mọi đề xuất thêm tính năng phải lập phiếu Change Request (CR) theo quy trình tại `04_raci_va_kiem_soat_pham_vi.md`; ưu tiên đẩy vào giai đoạn sau (`Won't Have`). | PM (Yến) & BA (Dương, Đạt) |
| **RSK-02** | Yêu cầu | **Hiểu sai hoặc thiếu nhất quán yêu cầu nghiệp vụ** giữa tài liệu phân tích BA và phần code triển khai của Dev. | Trung bình | Cao | **Cao** | Chuẩn hóa bảng quy tắc nghiệp vụ (BR-01 → BR-03), ngưỡng cảnh báo và mô hình thực thể trước khi code. | Tổ chức rà soát chéo (BA – Dev) cuối mỗi tuần; cập nhật ngay tài liệu đặc tả nếu có điều chỉnh thiết kế. | BA (Đạt, Dương) |
| **RSK-03** | Kỹ thuật | **Sai lệch logic tính tổng thu/chi hoặc kích hoạt cảnh báo vượt ngân sách** (ví dụ: sửa/xóa giao dịch nhưng cảnh báo không cập nhật lại). | Trung bình | Cao | **Cao** | Quy định rõ công thức $R = S / B \times 100\%$ và trường hợp biên (80%, 90%, 100%) trong tài liệu BA & bộ test case. | Kiểm thử hồi quy kỹ ở gói `1.4.2`; tính toán trực tiếp từ giao dịch hợp lệ trong CSDL thay vì lưu cộng dồn rời rạc dễ lệch. | Dev/QA (Long) & BA (Đạt) |
| **RSK-04** | Tiến độ | **Chậm tiến độ tích hợp Backend – Frontend** do nhóm chưa chốt sớm stack công nghệ hoặc lệch cấu trúc API. | Trung bình | Cao | **Cao** | Chốt stack công nghệ và hợp đồng API/CSDL ở gói `1.2.2` trước khi bước sang giai đoạn lập trình `1.3`. | Áp dụng phương pháp ưu tiên MoSCoW: đảm bảo xong nhóm `Must Have` trước (CRUD thu/chi, số dư), sau đó mới ghép `Should Have` / `Could Have`. | PM (Yến) & Long |
| **RSK-05** | Tài nguyên / Git | **Xung đột mã nguồn (Merge Conflict) hoặc sai chuẩn commit/nhánh trên GitHub**, thiếu commit của thành viên làm mất điểm cá nhân. | Trung bình | Trung bình | **Trung bình** | Phân công tệp độc lập cho từng thành viên; luôn chạy `git pull origin nhom09-66httt1` trước khi sửa file và dùng nhánh nhóm viết thường. | Nếu bị từ chối push, chạy `git pull --rebase origin nhom09-66httt1`, giải quyết xung đột theo từng tệp rồi push lại; PM kiểm tra lịch sử commit trước mỗi mốc nộp. | Cả nhóm (Đạt hỗ trợ rà soát) |
| **RSK-06** | Dữ liệu & Bảo mật | **Thiếu dữ liệu kiểm thử thực tế** hoặc làm lộ thông tin cá nhân/tài khoản trong file cấu hình `.env` khi đẩy lên GitHub. | Thấp | Cao | **Trung bình** | Dùng bộ dữ liệu mẫu giả lập (ẩn danh 100%); kiểm tra kỹ `.gitignore` không đẩy `.env`, `node_modules/`, file tạm `~$*`. | Tạo script/SQL seed dữ liệu mẫu cố định; nếu lỡ commit tệp nhạy cảm phải loại bỏ khỏi commit và đổi mật khẩu/key ngay. | Dev/QA (Long) & BA (Đạt) |
| **RSK-07** | Tài liệu | **Tài liệu nhóm thiếu đồng bộ giữa các tệp** (tên đề tài, vai trò thành viên, danh mục deliverables giữa `danhsachnhom.md`, `README.md` và `01`–`04`). | Trung bình | Trung bình | **Trung bình** | Thiết lập bộ quy chuẩn tài liệu và checklist rà soát chéo ở Mục 3 bên dưới. | Thực hiện rà soát toàn bộ thư mục `nhom09-66httt1/` trước mỗi lần nộp Task hoặc mở Pull Request. | BA (Đạt, Dương) |

---

## 3. Quy Trình Kiểm Soát & Chuẩn Hóa Tài Liệu (Documentation Control)

Để hỗ trợ Nhóm trưởng (PM) kiểm soát chất lượng toàn bộ hồ sơ trong `nhom09-66httt1/`, quy ước quản lý tài liệu được áp dụng thống nhất như sau:

### 3.1. Quy tắc đặt tên và cấu trúc lưu trữ
1. Mọi tệp tài liệu dùng **tiếng Việt không dấu, viết thường, phân cách bằng dấu gạch dưới (`_`) hoặc gạch ngang (`-`)**, không chứa khoảng trắng và ký tự đặc biệt.
2. Phân đúng thư mục chức năng:
   - `projects/01-nckh/01-pham-vi-du-an/`: Bộ 4 tệp xác định phạm vi Nhiệm vụ 01 (`01` → `04`).
   - `docs/01_project_charter/`: Hồ sơ khởi tạo, thu thập yêu cầu, phân tích nghiệp vụ.
   - `docs/02_ke_hoach/`: WBS chi tiết, lịch tiến độ, kế hoạch nhân lực.
   - `docs/03_giam_sat_rui_ro/`: Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ.
3. Không tạo tệp tạm của Word/Excel (`~$*.docx`, `~$*.xlsx`) hoặc file nén (`.zip`, `.rar`) bên trong kho Git.

### 3.2. Quy trình rà soát chéo tài liệu (Cross-Review)
```mermaid
flowchart LR
    A["1. Tác giả soạn thảo trên tệp được phân công"] --> B["2. BA rà soát tính nhất quán nội dung & quy tắc nghiệp vụ"]
    B --> C["3. PM kiểm tra đối chiếu phạm vi, RACI & cấu trúc thư mục"]
    C --> D{"4. Đạt Checklist nghiệm thu?"}
    D -- "Chưa đạt" --> A
    D -- "Đạt" --> E["5. Commit chuẩn cú pháp & Push lên nhánh nhom09-66httt1"]
```

### 3.3. Checklist kiểm tra tài liệu trước khi Commit / Nộp bài

| STT | Hạng mục kiểm tra | Tiêu chí đạt | Trạng thái |
| :-: | :--- | :--- | :---: |
| 1 | Vị trí lưu tệp | 100% tệp nằm trong thư mục `nhom09-66httt1/`, không sửa tệp gốc của giảng viên (`README.md`, `.gitignore`, `_template_nhom/`). | Bắt buộc |
| 2 | Thông tin chung đồng bộ | Tên đề tài, tên nhóm (`nhom09-66httt1`), mã sinh viên, giảng viên hướng dẫn (`Đỗ Oanh Cường`) thống nhất trên mọi tệp. | Bắt buộc |
| 3 | Hoàn thiện `danhsachnhom.md` | Không còn nội dung giữ chỗ `[Chưa cung cấp]`, `[Điền...]` đối với thành viên đã tham gia commit. | Bắt buộc |
| 4 | Truy vết WBS – RACI – Scope | Các gói công việc trong WBS (`03`) khớp 1-1 với ma trận RACI (`04`) và danh mục sản phẩm bàn giao (`02`). | Bắt buộc |
| 5 | Thông điệp commit hợp lệ | Dùng đúng cú pháp học phần, ví dụ `docs(nhom09-66httt1): [task01] <mo-ta>` bằng tài khoản GitHub cá nhân. | Bắt buộc |
