# 01. Tổng hợp dự án và Khóa Baseline (Project Charter & 3 Baselines)

- **Học phần:** CSE392 — Quản lý dự án Công nghệ thông tin
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Hải Yến (`2451160857` — PM)
- **Kho Fork & Nhánh:** `https://github.com/yennguyenhai670/project-qldacnttt` (nhánh `nhom09-66httt1`)
- **GitHub Project:** `https://github.com/users/yennguyenhai670/projects/6`
- **Ngày bảo vệ dự kiến:** `15/01/2027` | **Hạn khóa kho & `M_FINAL` Due Date:** `14/01/2027`

---

## 1. Project Charter rút gọn

### 1.1. Bài toán thực tiễn
Sinh viên đại học thường có nguồn thu cố định hoặc làm thêm nhỏ lẻ nhưng phát sinh nhiều khoản chi tiêu hàng ngày (ăn uống, nhà trọ, học tập, đi lại, giải trí). Việc ghi chép rời rạc khiến sinh viên khó theo dõi số dư theo kỳ, thiếu cảnh báo sớm trước khi chi vượt hạn mức và chưa có cơ sở định lượng để ước lượng chi tiêu tháng tiếp theo. Dự án xây dựng một **ứng dụng web quản lý chi tiêu, cảnh báo vượt ngân sách (3 mức) và đánh giá độ chính xác của hai phương pháp dự đoán chi tiêu thống kê đơn giản (MA, WMA `1:2:3` qua MAE/RMSE)** chạy trên môi trường local/nội bộ.

### 1.2. Ba mục tiêu SMART cốt lõi
1. **Mục tiêu 1 — Chức năng cốt lõi (`Must Have`):** Hoàn thiện 100% luồng nghiệp vụ chính gồm tài khoản demo, CRUD giao dịch Thu–Chi, quản lý danh mục, tính tổng thu/chi/số dư trên Dashboard, thiết lập hạn mức ngân sách và kích hoạt cảnh báo 3 mức (`80%`, `90%`, `100%`).
2. **Mục tiêu 2 — Dự đoán & Kiểm chứng:** Tích hợp 2 phương pháp dự đoán chi tiêu theo tháng (Moving Average & Weighted Moving Average `1:2:3`) trên bộ dữ liệu giả lập tối thiểu `12 tháng` và đánh giá sai số `MAE/RMSE` trên `3 tháng` cuối kỳ.
3. **Mục tiêu 3 — Hồ sơ & Tiến độ học phần:** Hoàn thiện đầy đủ hồ sơ quản trị dự án theo 10 chương CSE392 trên GitHub Projects, vận hành Kanban và khóa kho đúng hạn `14/01/2027` (trước bảo vệ `15/01/2027` 24 giờ).

### 1.3. Thành viên và Vai trò

| STT | Họ và tên | MSV | GitHub Username | Vai trò dự án | Trách nhiệm chính ở Đồ án Cuối kỳ |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | Nguyễn Hải Yến | `2451160857` | `yennguyenhai670` | **PM** | Điều phối nhóm, khóa Baseline (Tệp 01), quản trị GitHub Projects (`M_FINAL`), tổng hợp Tệp 05 & Slide bảo vệ |
| 2 | Nguyễn Thùy Dương | `2451160763` | `thuyduong63` | **BA** | Lập dự toán `BAC`, phân bổ `PV`, giải bài toán **EVM** & lập **Risk Register** (Tệp 02) |
| 3 | Nguyễn Thành Long | `2451160807` | `ThanhLong2311` | **QA/QC** | Định lượng 5 chỉ tiêu **ISO/IEC 25010**, **DoD**, log kiểm thử/review, kênh giao tiếp & 2 biên bản họp (Tệp 03) |
| 4 | Nguyễn Văn Đạt | `2451160755` | `Dat3746` | **Tech Lead / Procurement** | Chuyển đề tài thành **HSMT rút gọn**, **TOR**, điều khoản hợp đồng & chấm thầu 3 nhà thầu A, B, C (Tệp 04) |

### 1.4. Ràng buộc chính của dự án
- **Phạm vi:** Prototype web chạy local/nội bộ với dữ liệu giả lập; không tích hợp ngân hàng thật, không AI/OCR, không thuê Cloud production (`Out-of-Scope`).
- **Nhân lực & Năng lực:** Nhóm có 4 sinh viên, mỗi người có quỹ giờ khả dụng `72h`, tổng cộng `288h`. Tổng nỗ lực dự kiến theo PERT là `250h`, gồm `218h` cho 19 gói WBS, `24h` họp nhóm và đồng bộ GitHub Projects, `8h` chuẩn bị dữ liệu mẫu. Nhóm còn `38h` chưa phân bổ để xử lý công việc phát sinh khi cần.
- **Ngân sách:** Chi phí tiền mặt thực tế mục tiêu `0 VNĐ` (công cụ open-source); dự toán quy đổi giả định `BAC = 55.000.000 VNĐ` (`200.000 VNĐ/giờ`, gồm `10%` dự phòng).
- Chi phí tiền mặt dự kiến là 0 VNĐ.
- Chi phí nhân công quy đổi giả định
  = 250 × 200.000 = 50.000.000 VNĐ.
- Dự phòng 10% = 5.000.000 VNĐ.
- BAC = 55.000.000 VNĐ.
- Đơn giá 200.000 VNĐ/giờ và dự phòng 10%
  được áp dụng cho dự toán cuối kỳ theo yêu cầu đề bài.

---

## 2. Tóm tắt 3 Baseline kế thừa từ Task 01–04

| Đường cơ sở (Baseline) | Nguồn kế thừa | Chỉ số cốt lõi đã khóa |
| :--- | :--- | :--- |
| **1. Scope Baseline** *(Phạm vi)* | Task 01 (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`) | • **19 gói WBS Cấp 3 In-Scope** (`1.1.1`–`1.5.3`) thuộc 5 giai đoạn (`1.1`–`1.5`), khớp 1-1 với 19 Issues (`#2`–`#24`).<br>• **Out-of-Scope:** Liên kết ngân hàng thật, AI/OCR (`CR-01` `#25` đã từ chối), Cloud production, ML phức tạp. |
| **2. Resource Baseline** *(Nguồn lực)* | Task 02 & Task 03 (`02_bang_uoc_luong_pert_wbs.md`, `03_danh_gia_va_can_bang_nguon_luc.md`) | • **Tổng PERT `E`:** `250.00 giờ` (`218.00h` từ 19 WBS + `32.00h` hỗ trợ `Ẩn-01`, `Ẩn-02`); tổng phương sai `ΣVi = 35.33 giờ²`, độ lệch chuẩn `σ = 5.94 giờ`.<br>• **Utilization sau cân bằng tải (gồm giờ hỗ trợ):** Yến `80.6%` (`58h`), Dương `83.3%` (`60h`), Đạt `97.2%` (`70h`), Long `86.1%` (`62h`). Quỹ giờ khả dụng `72h/người`; chênh lệch khoảng `16.7` điểm phần trăm (tính trước khi làm tròn), không ai vượt `100%`. |
| **3. Schedule Baseline** *(Lịch biểu)* | Task 04 (`02_mang_cong_viec_va_duong_gang_cpm.md`, `03_bieu_do_gantt_va_toi_uu_tien_do.md`) | • **Ngày bắt đầu (`Ngày 0`):** `05/12/2026` — **Ngày kết thúc (`D_CP`):** `23/02/2027` (**`80 ngày`** lịch).<br>• **Đường găng (`10` gói):** `1.1.1 → 1.1.2 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.1 → 1.4.2 → 1.4.3 → 1.5.2 → 1.5.3`.<br>• **PERT–CPM:** $\sigma_{CP} = 5.00$ ngày, $T_{\text{mục tiêu}} = 89$ ngày (`04/03/2027`), **`Z = +1.80`**, xác suất đúng hạn **`96.41%`**. |

---

## 3. Nhật ký sửa lỗi tồn đọng Task 01–04

| Task | Lỗi tồn đọng / Nhận xét đã phát hiện | Biện pháp khắc phục đã thực hiện | Commit SHA minh chứng |
| :---: | :--- | :--- | :---: |
| **Task 01** | Tên đề tài ban đầu ghi *"ứng dụng"* dễ hiểu nhầm thành App Mobile; `Must Have` chưa tách rõ thành phần kỹ thuật tạo nên ứng dụng; WBS chưa ghi tường minh họp định kỳ, xử lý rủi ro & kịch bản bảo vệ. | Thống nhất tên đề tài *"ứng dụng web..."*, bổ sung bảng `APP-01..06` vào `Must Have`, cập nhật mô tả `1.1.4`, `1.4.3`, `1.5.2` trong WBS. | [`de36ff2`](https://github.com/yennguyenhai670/project-qldacnttt/commit/de36ff2), [`08b0360`](https://github.com/yennguyenhai670/project-qldacnttt/commit/08b0360) |
| **Task 02** | Tải công việc ban đầu bị lệch nặng (`16h` vs `109h`); 2 Issue mô phỏng vòng đời (`#2`, `#4`) thiếu comment nhận việc, commit `Refs #id` và tick `[x]` Acceptance Criteria. | Cân bằng lại 11 Issues trên GitHub (`48h/54h/60h/56h`); tick `[x]` & comment trên `#2`, `#4`; cập nhật bảng đối chiếu. | [`7dbcc3a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/7dbcc3a), [`e33563a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/e33563a) |
| **Task 03** | Bảng PERT thiếu phương sai $V_i$, $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$, khoảng tin cậy và bảng cảnh báo gói $\sigma$ cao; `Skill Matrix` còn dấu `*` tạm tính. | Bổ sung $V_i$, $\sigma_{\text{tổng}} = 5.94\text{h}$, 3 mức tin cậy (`68.26%/95.45%/99.73%`), cảnh báo `1.3.1`/`1.3.2`; bỏ dấu `*` & xác nhận Skill Matrix. | [`f8f4032`](https://github.com/yennguyenhai670/project-qldacnttt/commit/f8f4032), [`e33563a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/e33563a) |
| **Task 04** | Cần chuẩn hóa lại trạng thái `S14`–`S15` và link Commit SHA đầy đủ của 4 thành viên trong `04_checklist_kiem_tra_lich_bieu.md`. | Chuẩn hóa `[x]` cho `S14`, `S15` và điền đủ 4 link SHA (`09da2bb`, `fae4df7`, `9768e1a`, `962d91a`). | [`e33563a`](https://github.com/yennguyenhai670/project-qldacnttt/commit/e33563a) |

## 4. Danh Sách Issues Cuối Kỳ (`M_FINAL`) Trên GitHub Project
**Phân biệt hai lịch tiến độ**

- Baseline dự án gốc theo Task 04 có thời lượng 80 ngày,
  từ 05/12/2026 đến 23/02/2027.
- Lịch thực hiện hồ sơ đồ án cuối kỳ bắt đầu 28/12/2026,
  khóa kho 14/01/2027 và bảo vệ 15/01/2027.
- M_FINAL theo dõi việc hoàn thiện hồ sơ cuối kỳ.
  Các chỉ số CPM và Z-score được kế thừa từ dự án gốc.

- **Milestone:** `M_FINAL - Đồ án Cuối kỳ CSE392`
- **Due Date:** `2027-01-14`

| Issue # | Tiêu đề | Assignee | Start → Target |
| :---: | :--- | :---: | :---: |
| #26 | `[FINAL-01]` Khóa 3 Baseline & Tổng hợp dự án (Tệp 01) | Nguyễn Hải Yến | `2026-12-28` → `2027-01-03` |
| #27 | `[FINAL-02]` Dự toán BAC, bài toán EVM & Risk Register (Tệp 02) | Nguyễn Thùy Dương | `2026-12-28` → `2027-01-05` |
| #28 | `[FINAL-03]` Quản lý chất lượng ISO 25010, DoD & Truyền thông (Tệp 03) | Nguyễn Thành Long | `2026-12-30` → `2027-01-07` |
| #29 | `[FINAL-04]` Hồ sơ gói thầu CNTT rút gọn & Chấm thầu 3 nhà thầu (Tệp 04) | Nguyễn Văn Đạt | `2026-12-30` → `2027-01-07` |
| #30 | `[FINAL-05]` Tổng hợp Plan vs Actual, Lessons Learned & Checklist F01-F12 (Tệp 05) | Nguyễn Hải Yến | `2027-01-05` → `2027-01-10` |
| #31 | `[FINAL-06]` Hoàn thiện Slide bảo vệ 12-15 trang & Tổng duyệt khóa kho | Nguyễn Hải Yến | `2027-01-10` → `2027-01-12` |
| #32 | `[RISK-01]` Rủi ro trễ gói găng 1.3.1 Backend & API (P×I = 20) | Nguyễn Văn Đạt | `2026-12-28` → `2027-01-12` |
| #33 | `[RISK-02]` Rủi ro phình phạm vi Scope Creep ngoài Baseline (P×I = 16) | Nguyễn Thành Long | `2026-12-28` → `2027-01-12` |
| #34 | `[RISK-03]` Rủi ro trùng lịch ôn thi & bảo vệ 15/01/2027 (P×I = 16) | Nguyễn Thùy Dương | `2026-12-28` → `2027-01-14` |
