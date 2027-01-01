# 03. Chất lượng và Truyền thông

- **Học phần:** CSE392 — Quản lý dự án Công nghệ thông tin
- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807` — QA/QC, GitHub: `ThanhLong2311`)
- **Theo dõi GitHub Issue:** `#28` (`[FINAL-03]`, Milestone `M_FINAL`)

> **Nguyên tắc ghi nhận:** Phân biệt rõ chỉ tiêu chất lượng mục tiêu (kế hoạch), kết quả rà soát/kiểm thử đã thực hiện có minh chứng thực tế và các hạng mục dự kiến. Không ghi `Pass`/`Fail` hoặc nội dung họp chưa diễn ra.

## 1. Kế hoạch chất lượng

### 1.1. Chỉ tiêu ISO/IEC 25010

Các chỉ tiêu dưới đây là **ngưỡng chất lượng mục tiêu** áp dụng cho prototype web chạy local/nội bộ của Nhóm 09 (kế thừa từ `02_tuyen_bo_pham_vi.md` và `01_tong_hop_du_an_va_baseline.md`):

| Đặc tính (ISO/IEC 25010) | Ngưỡng định lượng mục tiêu | Cách kiểm chứng |
| :--- | :--- | :--- |
| **Tính phù hợp chức năng** *(Functional Suitability)* | Đạt **100%** các chức năng cốt lõi `Must Have` (tài khoản demo, CRUD giao dịch Thu–Chi, quản lý danh mục, tổng hợp Dashboard, thiết lập ngân sách, kích hoạt đúng cảnh báo 3 mức `80%` / `90%` / `100%`, tính đúng dự đoán `MA` & `WMA 1:2:3` và sai số `MAE`/`RMSE` trên 3 tháng cuối của bộ dữ liệu `>= 12 tháng`); **0 lỗi nghiêm trọng** làm sai tổng thu/chi/số dư. | Chạy bộ **20–25 Test Cases** (`1.4.1`, `1.4.2`) trên bộ `seed data` chuẩn; đối chiếu tay kết quả tổng hợp & công thức `MA`/`WMA`/`MAE`/`RMSE` với bảng Excel kiểm chứng. |
| **Hiệu năng** *(Performance Efficiency)* | Thời gian phản hồi thao tác CRUD giao dịch và tải trang Dashboard **≤ 2 giây** (trung bình trên máy local với dữ liệu mẫu `120+` giao dịch / `12 tháng`); thời gian tính và hiển thị dự đoán `MA`/`WMA` **≤ 1 giây**. | Đo trực tiếp bằng tab **Network** của Chrome DevTools trên ít nhất **2 máy cá nhân** của thành viên trước buổi demo (`1.4.2`). |
| **An toàn thông tin** *(Security)* | **100%** dữ liệu phân tách theo tài khoản demo (người dùng A không xem/sửa được giao dịch của người dùng B); **0 dữ liệu tài chính thật** và **0 tệp nhạy cảm** (`.env`, mật khẩu thật, API key) bị đẩy lên kho GitHub; kiểm tra đầu vào ngăn số tiền âm/rỗng (`<= 0`). | Kiểm thử luồng đăng nhập/đăng xuất giữa 2 tài khoản demo, nhập dữ liệu biên âm/chuỗi rỗng; rà soát `.gitignore` và kiểm tra lịch sử commit Git. |
| **Tính khả dụng / Tính sử dụng** *(Usability)* | Người dùng mới (sinh viên dùng thử) hoàn tất thao tác nhập 1 giao dịch thu/chi mới trong **≤ 30 giây** và **≤ 3 bước**; giao diện responsive cơ bản hiển thị không vỡ bố cục ở cả màn hình máy tính (`≥ 1280px`) và điện thoại (`375px`); **100%** lỗi nhập liệu có thông báo tiếng Việt rõ ràng. | Kiểm thử giao diện trên Chrome DevTools Device Toolbar (`Desktop` & `Mobile`) và lấy phản hồi dùng thử nội bộ từ các thành viên nhóm / người dùng thử. |
| **Khả năng bảo trì** *(Maintainability)* | Mã nguồn tách rõ **3 phân hệ** (`src/frontend/`, `src/backend/`, `src/database/`); **100%** thành viên khác có thể cài đặt, nạp `seed data` và khởi chạy lại ứng dụng thành công theo `README.md` trong **≤ 15 phút** mà không cần thao tác ngoài tài liệu. | Thực hiện **clean-install test** trên máy một thành viên không trực tiếp viết backend/frontend theo đúng hướng dẫn trong `nhom09-66httt1/README.md`. |

### 1.2. Definition of Done (DoD)

Một Issue trên GitHub Projects (`Todo → In Progress → In Review → Done`) chỉ được phép chuyển sang trạng thái **`Done`** và đóng Issue khi đáp ứng **đầy đủ 5 điều kiện bắt buộc** sau:

1. **Đạt 100% Tiêu chí nghiệm thu (Acceptance Criteria):** Tất cả các ô checklist `- [ ]` trong phần mô tả Issue đã được thực hiện đầy đủ và đánh dấu `- [x]`, bám sát phạm vi `In-Scope` (không tự ý thêm hạng mục `Out-of-Scope` khi chưa có Change Request được duyệt).
2. **Đảm bảo chất lượng & không lỗi nghiêm trọng:**
   - *Với Issue tài liệu:* Không sai chính tả, không lỗi cú pháp Markdown/bảng biểu/công thức; số liệu khớp 100% với 3 Baseline (`01_tong_hop_du_an_va_baseline.md`) và các Task trước đó.
   - *Với Issue mã nguồn/chức năng:* Đã chạy kiểm thử theo bộ Test Cases tương ứng, đạt các ngưỡng ISO/IEC 25010 tại Mục 1.1 và không còn lỗi mức nghiêm trọng (`Critical/Blocker`) làm sai lệch số dư, cảnh báo ngân sách hoặc kết quả dự đoán.
3. **Tuân thủ kỷ luật Git & liên kết truy vết:** Toàn bộ thay đổi được đẩy lên đúng nhánh nhóm `nhom09-66httt1` bằng tài khoản GitHub cá nhân của người thực hiện, thông điệp commit đúng cú pháp học phần kèm `Refs #<id>` (hoặc `Closes #<id>`), không sửa tệp gốc của kho và không đẩy tệp rác (`.env`, `node_modules/`, `~$*`, `*.zip`).
4. **Qua bước kiểm duyệt chéo (`In Review`):** Đã được ít nhất **01 thành viên khác** (QA/QC hoặc Tech Lead/BA tùy loại Issue) rà soát và ghi nhận kết quả kiểm tra; các lỗi phát hiện trong quá trình review đã được khắc phục.
5. **Được PM xác nhận & đồng bộ bảng tiến độ:** PM (`yennguyenhai670`) bình luận xác nhận nghiệm thu trên Issue, đảm bảo các trường `Assignee`, `Milestone`, `Labels`, `Estimate`, `Start Date`, `Target Date` trên GitHub Projects đã được cập nhật đầy đủ trước khi đóng Issue.

### 1.3. Nhật ký review / kiểm thử

| Mã | Đối tượng | Người thực hiện | Tiêu chí | Pass/Fail | Minh chứng / Ghi chú |
|---|---|---|---|---|---|
| QA-01 | [Điền] | [Điền] | [Điền] | [Điền] | [Link] |
| QA-02 | [Điền] | [Điền] | [Điền] | [Điền] | [Link] |
| QA-03 | [Điền] | [Điền] | [Điền] | [Điền] | [Link] |
| QA-04 | [Điền] | [Điền] | [Điền] | [Điền] | [Link] |
| QA-05 | [Điền] | [Điền] | [Điền] | [Điền] | [Link] |

## 2. Truyền thông và bên liên quan

### 2.1. Số kênh giao tiếp

- Số thành viên n = [Điền].
- K = n × (n − 1) / 2 = [Điền kết quả].

### 2.2. Stakeholder Register

| Bên liên quan | Vai trò | Power | Interest | Chiến lược |
|---|---|---|---|---|
| Giảng viên | [Điền] | | | [Điền] |
| PM | [Điền] | | | [Điền] |
| Thành viên nhóm | [Điền] | | | [Điền] |
| Người dùng thử | [Điền] | | | [Điền] |

### 2.3. Communication Matrix

| Nội dung | Người gửi | Người nhận | Kênh | Tần suất | Minh chứng |
|---|---|---|---|---|---|
| [Điền] | | | | | |
| [Điền] | | | | | |
| [Điền] | | | | | |

### 2.4. Biên bản họp 01

- Thời gian, hình thức: [Điền]
- Người tham dự: [Điền thực tế]
- Việc đã làm: [Điền]
- Vướng mắc và quyết định: [Điền]
- Phân công tiếp theo, người phụ trách, hạn: [Điền]

### 2.5. Biên bản họp 02

- Thời gian, hình thức: [Điền]
- Người tham dự: [Điền thực tế]
- Việc đã làm: [Điền]
- Vướng mắc và quyết định: [Điền]
- Phân công tiếp theo, người phụ trách, hạn: [Điền]

