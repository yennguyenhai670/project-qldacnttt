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

> **Phân biệt trạng thái:** Bảng **1.3.1** ghi nhận các hoạt động **QA/review hồ sơ thực tế** đã diễn ra và có Commit SHA minh chứng trên nhánh `nhom09-66httt1`. Bảng **1.3.2** là **hạng mục kiểm thử phần mềm dự kiến** (do mã nguồn `src/` đang ở giai đoạn khởi tạo, chưa thực thi kiểm thử thực tế nên không ghi `Pass`/`Fail`).

#### 1.3.1. Nhật ký QA/Review thực tế (đã thực hiện, có minh chứng Git)

| Mã | Ngày | Đối tượng rà soát | Người thực hiện | Tiêu chí kiểm tra | Kết quả | Minh chứng / Ghi chú |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| `QA-01` | `2026-12-06` | `04_raci_va_kiem_soat_pham_vi.md` vs `03_wbs_phan_ra_cong_viec.md` (Task 01) | Nguyễn Thành Long (`ThanhLong2311`) | Khớp 1-1 mã WBS, vai trò `R` và có Sổ Change Log mẫu | **Fail → Pass** | Phát hiện lệch tên `1.1.3`/`1.3.3`, lệch vai trò `R` ở `1.1.2`/`1.2.1` và thiếu Change Log mẫu; đã sửa tại [`d8e7ff7`](https://github.com/yennguyenhai670/project-qldacnttt/commit/d8e7ff7). |
| `QA-02` | `2026-12-17` | 4 ảnh minh chứng GitHub Projects (`02-github-projects/images/`) (Task 02) | Nguyễn Thành Long (`ThanhLong2311`) | Hiển thị đủ cột Board/Table, không bị popup hoặc header che chữ | **Fail → Pass** | Ảnh cũ bị cắt cột `Done`, dính popup Roadmap và che chữ Issue `#18`; đã chụp lại 4 ảnh PNG chuẩn tại [`ac8bb3b`](https://github.com/yennguyenhai670/project-qldacnttt/commit/ac8bb3b). |
| `QA-03` | `2026-12-23` | `03_danh_gia_va_can_bang_nguon_luc.md` (Task 03) | Nguyễn Thành Long (`ThanhLong2311`) | Đồng bộ số liệu Bảng 4.2/4.3, đủ 5 biện pháp xử lý Skill Gap & SPOF | **Fail → Pass** | Phát hiện mâu thuẫn mô tả `1.3.1` cũ với Bảng 4.2, thiếu biện pháp Upskilling & Cộng giờ PERT; đã sửa tại [`6d2e40b`](https://github.com/yennguyenhai670/project-qldacnttt/commit/6d2e40b). |
| `QA-04` | `2026-12-24` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Task 04) | Nguyễn Thành Long (`ThanhLong2311`) | Khớp CPM, có bảng tính lại sau nén tiến độ & đủ mốc Milestone trên Gantt | **Fail → Pass** | Bổ sung bảng tính lại CPM (`D_CP = 78d`, `Z = +2.20`), mốc Milestone trên Gantt và bỏ ghi chú mẫu Mục 3.2 tại [`962d91a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/962d91a). |
| `QA-05` | `2026-12-30` | Vòng đời Issue `#2`, `#4`, Skill Matrix & Checklist `S14`–`S15` (Task 02–04) | Nguyễn Hải Yến (`yennguyenhai670`) & Nhóm 09 | Có comment nhận việc, `Refs #id`, tick `[x]` Acceptance Criteria, đủ 4 SHA | **Fail → Pass** | Đã bổ sung mô phỏng vòng đời `#2`, `#4`, xác nhận Skill Matrix và chuẩn hóa checklist tại [`e33563a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/e33563a), [`7dbcc3a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/7dbcc3a). |
| `QA-06` | `2026-12-31` | `01_tong_hop_du_an_va_baseline.md` (Đồ án cuối kỳ — `#26`) | Nguyễn Hải Yến (`yennguyenhai670`) | Nhất quán 3 Baseline (19 WBS, `E = 250h`, `D_CP = 80d`, `Z = +1.80`, `BAC = 55M`) | **Pass** | Đã khóa 3 Baseline và đồng bộ phân bổ nguồn lực tại [`bd87d07`](https://github.com/yennguyenhai670/project-qldacnttt/commit/bd87d07), [`d4cb184`](https://github.com/yennguyenhai670/project-qldacnttt/commit/d4cb184). |

#### 1.3.2. Hạng mục kiểm thử phần mềm dự kiến (chưa thực hiện)

| Mã | Đối tượng dự kiến kiểm thử | Phụ trách (theo RACI/Project) | Tiêu chí ISO/IEC 25010 áp dụng | Trạng thái | Ghi chú |
| :---: | :--- | :--- | :--- | :---: | :--- |
| `TC-01` | Đăng nhập demo, CRUD giao dịch Thu–Chi, danh mục & tính số dư Dashboard | Nguyễn Hải Yến (`#15`), Nguyễn Thùy Dương (`#14`) | Tính phù hợp chức năng, An toàn thông tin | **Dự kiến (Chưa chạy)** | Thực hiện sau khi hoàn thành `1.3.1`, `1.3.2` (`#10`, `#11`). |
| `TC-02` | Thiết lập ngân sách & kích hoạt cảnh báo 3 mức (`80%`, `90%`, `100%`) | Nguyễn Hải Yến (`#15`), Nguyễn Thành Long (`#12`) | Tính phù hợp chức năng, Tính sử dụng | **Dự kiến (Chưa chạy)** | Kiểm thử dữ liệu biên dưới ngưỡng, đúng ngưỡng và vượt ngưỡng. |
| `TC-03` | Dự đoán chi tiêu `MA`, `WMA (1:2:3)` & đánh giá `MAE`/`RMSE` (3 tháng cuối) | Nguyễn Thùy Dương (`#24`), Nguyễn Thành Long (`#23`) | Tính phù hợp chức năng, Hiệu năng | **Dự kiến (Chưa chạy)** | Đối chiếu kết quả tính toán trên bộ `seed data >= 12 tháng`. |
| `TC-04` | Hiệu năng tải trang (`≤ 2s`), giao diện Responsive & Clean-install theo `README` | Nguyễn Thành Long (`#16`), Nguyễn Văn Đạt (`#16`) | Hiệu năng, Tính khả dụng, Khả năng bảo trì | **Dự kiến (Chưa chạy)** | Đo bằng Chrome DevTools trên ít nhất 2 máy trước demo cuối. |

## 2. Truyền thông và bên liên quan

### 2.1. Số kênh giao tiếp

Công thức tính số kênh giao tiếp hai chiều trong dự án theo PMBOK:

$$K = \frac{n \times (n - 1)}{2}$$

Trong đó $n$ là số người tham gia trực tiếp vào mạng lưới giao tiếp:

| Phạm vi giao tiếp | Thành phần tham gia | Số người ($n$) | Tính số kênh ($K$) | Ý nghĩa quản trị cho Nhóm 09 |
| :--- | :--- | :-: | :-: | :--- |
| **Nội bộ nhóm thực hiện** | PM (Yến), BA (Dương), Tech Lead (Đạt), QA/QC (Long) | `4` | $K = \dfrac{4 \times 3}{2} =$ **`6` kênh** | Quy mô nhỏ, nhóm có thể trao đổi trực tiếp nhanh qua chat nhóm và đồng bộ tập trung trên GitHub Issues/Projects. |
| **Bao gồm Giảng viên hướng dẫn** | 4 thành viên nhóm + GVHD Đỗ Oanh Cường | `5` | $K = \dfrac{5 \times 4}{2} =$ **`10` kênh** | Chỉ tăng thêm 1 người nhưng số kênh tăng thêm 4 kênh (`+66.7%`). Do đó PM làm đầu mối báo cáo/tiếp nhận phản hồi chính thức với GVHD để tránh truyền đạt mâu thuẫn. |

*(Ghi chú: Khi mở rộng sang giai đoạn dùng thử nội bộ với sinh viên người dùng thử, nhóm thu thập phản hồi qua biểu mẫu chuẩn và đầu mối BA/QA để không làm phình số kênh giao tiếp trực tiếp.)*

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

