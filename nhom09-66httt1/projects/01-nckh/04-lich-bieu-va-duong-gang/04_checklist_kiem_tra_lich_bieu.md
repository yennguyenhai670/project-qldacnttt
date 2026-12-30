# 04. Checklist tự kiểm tra lịch biểu (S01–S15) và Theo dõi đóng góp

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 1. Bảng tự kiểm tra 15 tiêu chí (`S01–S15`)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :-: | :--- |
| `S01` | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | [x] | Đủ 19/19 gói (`1.1.1`–`1.5.3`) tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.3) và `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1). |
| `S02` | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian). | [x] | Dùng `6.00 h/tuần/người` (hoặc `12.00 h/tuần` cho gói 2 người) và `D = ⌈D_tuần × 7⌉` tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.2–1.3). |
| `S03` | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | [x] | Khai báo tuần thi giữa kỳ T6–T7 (`4.50 h/tuần`) tại `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1) và đánh dấu ở các gói `1.3.1`–`1.3.4`. |
| `S04` | Mọi quan hệ PDM (`FS/SS/FF/Lead/Lag`) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | [x] | Bảng 2.1 và checklist DAG 2.2 tại `01_quan_he_phu_thuoc_va_thoi_luong.md`. |
| `S05` | Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1: kiểm tra `EF_i = ES_i + D_i` cho 19/19 gói). |
| `S06` | Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1: kiểm tra `LS_i = LF_i - D_i` cho 19/19 gói). |
| `S07` | Tính đúng Total Float (`TF`) và Free Float (`FF`); thỏa `0 <= FF <= TF` ở mọi gói. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1: 19/19 gói thỏa `0 <= FF <= TF`). |
| `S08` | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.1 & 2.2: chuỗi 10 gói `1.1.1 → ... → 1.5.3` tô lớp `:::crit`). |
| `S09` | Tính đúng `D_CP`, $\sigma_{CP} = \sqrt{\sum \sigma^2_{D,i}}$ trên `CP` và xác suất $P(X \le T_{\text{mục tiêu}})$ qua `Z-score`. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 3: `D_CP = 80d`, `σ_CP = 5.00d`, `Z = +1.80`, `P = 96.41%`). |
| `S10` | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | [x] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.1 & 2.2: khớp ngày và nhãn `crit` cho đúng 10 gói găng). |
| `S11` | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | [x] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1: nén `1.3.1`, `1.4.2`, `1.4.3`, `Utilization` sau nén `80.6%–91.7% <= 100%`, `D_CP` còn `78d`). |
| `S12` | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | [x] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.2: tổng `80 ngày < 89 ngày` mục tiêu). |
| `S13` | 100% Issues trên GitHub Projects khớp `Start`/`Target Date` với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | [x] | Đã đồng bộ đủ 19/19 Issues, 5 Milestones, gắn nhãn `critical-path` (`#B60205`) cho 10 Issue găng và lưu ảnh tại `images/roadmap_baseline.png`. |
| `S14` | 100% thành viên tham gia xây dựng/rá soát lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]`. | [x] | Đã xác minh đủ 4/4 commit `[task04]` từ tài khoản cá nhân của cả 4 thành viên ở bảng 2.2 bên dưới. |
| `S15` | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, `.zip`, `build`). | [x] | Kiểm tra `git status` trên nhánh `nhom09-66httt1`: không sửa nhánh `main`, không có tệp gốc hoặc tệp rác. |

---

## 2. Nhật ký đối chiếu cập nhật GitHub Issues & Commit cá nhân

### 2.1. Nhật ký cập nhật GitHub Issues (`critical-path` & Baseline Dates)

| Issue # | Mã WBS | Start Date mới | Target Date mới | Gắn `critical-path`? | Link Issue / Ghi chú đối chiếu |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `#2` | `1.1.1` | `2026-12-05` | `2026-12-15` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/2` |
| `#3` | `1.1.2` | `2026-12-07` | `2026-12-13` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/3` |
| `#4` | `1.1.3` | `2026-12-10` | `2026-12-20` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/4` |
| `#6` | `1.2.1` | `2026-12-15` | `2026-12-27` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/6` |
| `#7` | `1.2.2` | `2026-12-17` | `2027-01-05` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/7` |
| `#10` | `1.3.1` | `2026-12-20` | `2027-02-03` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/10` |
| `#15` | `1.4.2` | `2027-01-22` | `2027-02-05` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/15` |
| `#16` | `1.4.3` | `2027-02-01` | `2027-02-08` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/16` |
| `#19` | `1.5.2` | `2027-02-06` | `2027-02-13` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/19` |
| `#20` | `1.5.3` | `2027-02-13` | `2027-02-23` | Có | `https://github.com/yennguyenhai670/project-qldacnttt/issues/20` |

### 2.2. Danh sách commit cá nhân (100% thành viên)

| STT | Họ và tên thành viên | GitHub username | Có `[task04]`? | Thông điệp commit | Commit SHA / Link |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | Nguyễn Hải Yến | `yennguyenhai670` | [x] | `docs(nhom09-66httt1): [task04] lap mang PDM, tinh duong gang CPM, Gantt va dong bo Roadmap` | [`09da2bb`](https://github.com/yennguyenhai670/project-qldacnttt/commit/09da2bb) |
| 2 | Nguyễn Thùy Dương | `thuyduong63` | [x] | `docs(nhom09-66httt1): [task04] quan hệ phụ thuộc và thời lượng` | [`fae4df7`](https://github.com/yennguyenhai670/project-qldacnttt/commit/fae4df7) |
| 3 | Nguyễn Văn Đạt | `Dat3746` | [x] | `docs(nhom09-66httt1): [task04] dong bo task 04 khong thay doi noi dung` | [`9768e1a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/9768e1a) |
| 4 | Nguyễn Thành Long | `ThanhLong2311` | [x] | `docs(nhom09-66httt1): [task04] refine gantt milestones, crashing analysis, and post-compression cpm` | [`962d91a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/962d91a) |
