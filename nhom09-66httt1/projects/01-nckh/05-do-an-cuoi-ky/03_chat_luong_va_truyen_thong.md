<!-- HƯỚNG DẪN ĐIỀN VÀ RÀ SOÁT — Nguyễn Thành Long (QA/QC)
- Phần 1: Xác nhận 5 chỉ tiêu ISO/IEC 25010 có ngưỡng đo và cách kiểm chứng; DoD có 4–5 điều kiện.
- Nhật ký: Thay các dòng mẫu bằng ít nhất 5 kết quả review/test thực tế, ghi Pass/Fail và minh chứng.
- Phần 2: Kiểm tra K, ma trận Power/Interest và Communication Matrix.
- Cập nhật 2 biên bản theo cuộc họp thực tế, gồm thời gian, người tham dự, vướng mắc và phân công. Giữ nhãn dự thảo khi chưa họp.
-->

# 03. Quản lý Chất lượng (QA/QC) và Truyền thông Dự án

- **Học phần:** CSE392 — Chương 6 (Quản lý Chất lượng) và Chương 8 (Quản lý Truyền thông & Bên liên quan)
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807` — QA/QC)

---

## Phần 1. Kế hoạch Quản lý Chất lượng (Chương 6)

### 1.1. Năm chỉ tiêu chất lượng theo chuẩn ISO/IEC 25010

| STT | Đặc tính ISO/IEC 25010 | Chỉ tiêu định lượng áp dụng cho đề tài | Cách kiểm chứng (Verification) |
| :-: | :--- | :--- | :--- |
| 1 | **Tính phù hợp chức năng** *(Functional Suitability)* | `100%` các chức năng `Must Have` (`FR-01`–`FR-06`: CRUD thu/chi, danh mục, ngân sách, cảnh báo 3 mức, dự đoán MA/WMA) hoạt động đúng quy tắc `BR-01..03`, không sai số tổng thu/chi/số dư (`0%` sai lệch tính toán). | Chạy bộ `20–25` test cases chức năng & kiểm tra đối chiếu công thức |
| 2 | **Hiệu năng** *(Performance Efficiency)* | Thời gian phản hồi các thao tác CRUD giao dịch, tải Dashboard và tính dự đoán trên tập dữ liệu mẫu `12 tháng` đạt **`<= 2.0 giây`** trên môi trường local/nội bộ. | Đo thời gian phản hồi qua Chrome DevTools Network |
| 3 | **An toàn thông tin** *(Security)* | `100%` mật khẩu người dùng demo được băm (`hash`) khi lưu trong CSDL; không hard-code thông tin nhạy cảm trong repo công khai; dữ liệu mẫu `0%` chứa thông tin tài chính thật. | Review mã nguồn backend & kiểm tra file seed data |
| 4 | **Tính khả dụng** *(Usability)* | Sinh viên hoàn tất nhập 1 giao dịch mới trong tối đa **`3–4` bước thao tác**; giao diện tiếng Việt rõ ràng, hiển thị không vỡ khung trên cả Desktop (`1366×768`) và Mobile (`375×812`). | Kiểm thử UI thực tế trên 2 kích thước màn hình |
| 5 | **Khả năng bảo trì** *(Maintainability)* | Mã nguồn phân tách rõ 3 lớp (`frontend/`, `backend/`, `database/`); `100%` endpoint có tài liệu API contract; có `README.md` giúp người khác cài đặt và chạy lại trong **`<= 10 phút`**. | Review cấu trúc thư mục & chạy thử lại trên máy thành viên khác |

### 1.2. Definition of Done (DoD) cho GitHub Issue

Một GitHub Issue chỉ được phép kéo từ `In Review` sang cột **`Done`** và đóng (`Close`) khi thỏa mãn đầy đủ **5 điều kiện tối thiểu**:
1. Hoàn thành 100% đầu ra và tick `[x]` toàn bộ **Acceptance Criteria** ghi trong mô tả Issue.
2. Có commit liên kết trực tiếp bằng cú pháp `Refs #<id>` hoặc `Closes #<id>` trên nhánh `nhom09-66httt1`.
3. Đã được kiểm tra chéo (peer review tài liệu hoặc chạy test case pass đối với mã nguồn/UI) và ghi kết quả vào bình luận Issue.
4. Dữ liệu/tài liệu không mâu thuẫn với Scope, Resource và Schedule Baseline đã khóa.
5. Được PM (`yennguyenhai670`) xác nhận phê duyệt đóng Issue.

### 1.3. Nhật ký kiểm soát chất lượng / Review mẫu (tối thiểu 5 dòng)

| Mã kiểm tra | Đối tượng kiểm thử / Review | Người thực hiện | Tiêu chí đối chiếu | Kết quả | Ghi chú / Hành động khắc phục |
| :---: | :--- | :--- | :--- | :---: | :--- |
| `QA-01` | Tài liệu Phạm vi & WBS (Task 01) | Nguyễn Thành Long | Khớp 19 gói WBS Cấp 3 với `FR-01..06` và bảng `APP-01..06` | **Pass** | Đã bổ sung mô tả họp định kỳ & kịch bản bảo vệ ở `03_wbs_phan_ra_cong_viec.md` |
| `QA-02` | Bảng PERT & Cân bằng tải (Task 03) | Nguyễn Văn Đạt | Đủ $V_i$, $\sigma_{\text{tổng}} = 5.94\text{h}$, `Utilization <= 100%` | **Pass** | Đã chuẩn hóa theo `f8f4032` và xác nhận Skill Matrix tại `e33563a` |
| `QA-03` | Sơ đồ mạng PDM & Gantt (Task 04) | Nguyễn Hải Yến | `0 <= FF <= TF`, khớp ngày Gantt & GitHub Roadmap | **Pass** | Đã đồng bộ 19 Issues, 5 Milestones & nhãn `critical-path` |
| `QA-04` | Vòng đời Issue `#2`, `#4` trên GitHub | Nguyễn Hải Yến | Có comment nhận việc, `Refs #id`, tick `[x]` Acceptance Criteria | **Fail → Pass** | Ban đầu thiếu comment & tick `[x]` (`Fail`); đã khắc phục xong tại `7dbcc3a` (`Pass`) |
| `QA-05` | Chống trùng lặp & Nhất quán số liệu `BAC` | Nguyễn Thùy Dương | Giá trị `BAC = 55.000.000 VNĐ` khớp giữa Tệp 02 và Tệp 04 | **Pass** | Thống nhất đơn giá `200.000 VNĐ/giờ` và dự phòng `10%` |

---

## Phần 2. Quản lý Truyền thông và Các bên liên quan (Chương 8)

### 2.1. Độ phức tạp kênh giao tiếp

Với số thành viên trực tiếp của nhóm $n = 4$:
$$K = \frac{n(n - 1)}{2} = \frac{4 \times (4 - 1)}{2} = \mathbf{6\text{ kênh giao tiếp}}$$

*(Khi tính cả Giảng viên hướng dẫn là $n = 5$, số kênh mở rộng là $\dfrac{5 \times 4}{2} = 10$ kênh.)*

### 2.2. Stakeholder Register & Phân loại theo ma trận Power / Interest

| Bên liên quan | Vai trò | Quyền lực (`Power`) | Quan tâm (`Interest`) | Nhóm chiến lược (Power/Interest) | Chiến lược tương tác |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **GVHD: Thầy Đỗ Oanh Cường** | Giảng viên hướng dẫn & chấm bảo vệ | Cao | Cao | **Manage Closely** *(Quản lý chặt)* | Báo cáo đúng mốc, tiếp thu phản biện, sửa triệt để lỗi Task 01–04 |
| **Nguyễn Hải Yến (PM)** | Nhóm trưởng, điều phối & khóa Baseline | Cao | Cao | **Manage Closely** | Điều phối họp tuần, rà soát DoD, quản trị GitHub Projects |
| **Dương (BA), Đạt (Tech), Long (QA)** | Thành viên nòng cốt thực hiện dự án | Trung bình–Cao | Cao | **Manage Closely** / **Keep Informed** | Phối hợp trực tiếp qua GitHub Issues, pull/push nhánh nhóm |
| **Sinh viên dùng thử nghiệm** | Người dùng cuối đánh giá giao diện & luồng | Thấp | Trung bình | **Keep Informed** *(Thông báo)* | Thu thập phản hồi khảo sát & thử nghiệm usability |

### 2.3. Communication Matrix (Ma trận truyền thông)

| Nội dung truyền thông | Người gửi | Người nhận | Kênh giao tiếp | Tần suất | Đầu ra / Minh chứng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Tiến độ gói việc & trạng thái Kanban | Từng thành viên (`R`) | PM & Cả nhóm | GitHub Projects / Issues | Hàng tuần / Khi đổi trạng thái | Comment, `Refs/Closes #id` |
| Xử lý lỗi & vướng mắc kỹ thuật | Dev/QA, Tech Lead | Cả nhóm | Nhóm chat & Họp trực tuyến | Khi phát sinh / Hàng tuần | Biên bản họp, Defect Log |
| Báo cáo mốc hoàn thành & giải trình | PM (đại diện nhóm) | Giảng viên hướng dẫn | Nộp GitHub & Buổi học | Theo từng Task & Bảo vệ | Repo nhánh `nhom09-66httt1`, Slide PDF |

### 2.4. Hai Biên bản họp định kỳ *(Mẫu dự thảo từ ngày 28/12/2026)*

> **Ghi chú minh bạch:** Hai biên bản dưới đây được lập dưới dạng **mẫu dự thảo theo lịch triển khai từ `28/12/2026`**, phục vụ nhóm rà soát và điền xác nhận thực tế sau khi họp.

#### Biên bản họp 01 — Khởi động Đồ án Cuối kỳ & Rà soát lỗi tồn đọng *(Mẫu dự thảo)*
- **Thời gian dự kiến:** `28/12/2026` (20:00 – 21:00) | **Hình thức:** Họp trực tuyến nhóm 09 (4/4 thành viên).
- **Nội dung đã làm trước buổi họp:** Hoàn thành rà soát Task 01–04; chốt phương án sửa lỗi tồn đọng (`Skill Matrix`, checklist `S14–S15`, vòng đời `#2` & `#4`).
- **Vướng mắc thảo luận:** Cần thống nhất đơn giá nhân công (`200.000 VNĐ/giờ`) cho Tệp 02 & Tệp 04 và chốt `Due Date` `M_FINAL` (`14/01/2027` trước ngày bảo vệ `15/01/2027`).
- **Phân công tiếp theo:**
  - Yến (`PM`): Tạo `M_FINAL`, 3 labels và Issues `[FINAL-*]` trên GitHub; soạn Tệp 01.
  - Dương (`BA`): Tính `BAC = 55.000.000 VNĐ`, phân bổ `PV`, giải EVM mốc 50% và lập 10 rủi ro (Tệp 02).
  - Long (`QA`): Soạn 5 chỉ tiêu ISO 25010, DoD và truyền thông (Tệp 03).
  - Đạt (`Tech Lead`): Dựng khung HSMT rút gọn & bảng chấm 3 nhà thầu (Tệp 04).

#### Biên bản họp 02 — Rà soát chéo 4 tệp & Chuẩn bị đóng dự án *(Mẫu dự thảo)*
- **Thời gian dự kiến:** `06/01/2027` (20:00 – 21:00) | **Hình thức:** Họp trực tuyến nhóm 09 (4/4 thành viên).
- **Nội dung đã làm:** Hoàn tất bản thảo Tệp 01–04; gắn 3 Issues `risk:high`; cập nhật tiến độ thẻ trên Kanban Board.
- **Vướng mắc thảo luận:** Kiểm tra tính khớp nối giữa `BAC` (Tệp 02) và Giá gói thầu (Tệp 04); chuẩn bị dữ liệu thật từ GitHub cho bảng `Plan vs Actual` ở Tệp 05.
- **Phân công tiếp theo:**
  - Cả nhóm: Thực hiện commit `[final]` gắn `Refs/Closes #id` trước `12/01/2027`.
  - Yến (`PM`): Chụp `board_final.png`, `roadmap_final.png`, hoàn thiện Tệp 05 & xuất `slide_bao_ve_cuoi_ky.pdf` trước hạn khóa kho `14/01/2027`.
