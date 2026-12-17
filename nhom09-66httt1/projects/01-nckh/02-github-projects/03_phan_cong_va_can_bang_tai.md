# 03. Phân công, cân bằng tải và mô phỏng Task 02

- **Kho:** https://github.com/yennguyenhai670/project-qldacnttt
- **Project:** https://github.com/users/yennguyenhai670/projects/6
- **Nhánh làm việc:** `nhom09-66httt1`
- **Ngày đối chiếu:** 2026-12-16
- **Người cập nhật:** Nguyễn Văn Đạt (`2451160755` — GitHub: `Dat3746`)

---

## 1. Thống kê tải công việc theo RACI (Trước cân bằng)

Khi ánh xạ trực tiếp vai trò `R` (Responsible) từ ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`) sang 19 Issue WBS Cấp 3 (mỗi Issue có nhiều người `R` được tính đầy đủ cho từng người):

| Thành viên | GitHub Username | Số Issue giữ vai trò `R` | Tổng Estimate theo RACI (giờ) | Nhận xét |
| :--- | :--- | :---: | :---: | :--- |
| Nguyễn Hải Yến | `yennguyenhai670` | 2 | 16 | Tải rất thấp so với mặt bằng chung |
| Nguyễn Thùy Dương | `thuyduong63` | 5 | 41 | Tải trung bình |
| Nguyễn Văn Đạt | `Dat3746` | 10 | 129 | Quá tải nặng, tập trung nhiều ở Thiết kế & Phát triển |
| Nguyễn Thành Long | `ThanhLong2311` | 10 | 107 | Quá tải, dồn ở Phát triển & Kiểm thử |
| **Tổng cộng theo RACI (có trùng `R`)** | — | **27 lượt gán** | **293** | Lớn hơn Baseline 19 Issue (`218 giờ`) do có 8 lượt đồng phụ trách |

**Đánh giá trước cân bằng:**
- Tổng nỗ lực duy nhất của 19 gói WBS Cấp 3 là **218 giờ** (nếu tính thêm 2 công việc hỗ trợ `Ẩn-01` = 24 giờ và `Ẩn-02` = 8 giờ tại Task 03 là **250 giờ**).
- Chênh lệch tải theo RACI giữa thành viên cao nhất (`129 giờ`) và thấp nhất (`16 giờ`) lên tới **113 giờ**, gây mất cân bằng nghiêm trọng. Nhóm cần phân định lại người phụ trách chính (`Assignee`) trên GitHub Projects để tránh tải kép và giảm áp lực cho 2 thành viên kỹ thuật.

---

## 2. Thống kê tải công việc trên GitHub Projects (Sau cân bằng tải)

Đối chiếu với danh sách 19 Issue WBS Cấp 3 trên GitHub và bảng `02_bang_anh_xa_wbs_issues.md` (giả định quỹ giờ khả dụng của mỗi thành viên là `72 giờ/người` theo `01_co_cau_va_nang_luc_nguon_luc.md`):

| Thành viên | GitHub Username | Issue phụ trách chính trên GitHub | Số Issue | Tổng Estimate (giờ) | Tỷ trọng / `218h` | Utilization / `72h` | Trạng thái |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Nguyễn Hải Yến | `yennguyenhai670` | `#2`, `#8`, `#15`, `#18`, `#19`, `#20` | 6 | 48 | 22.0% | 66.7% | Tối ưu (`60%–85%`) |
| Nguyễn Thùy Dương | `thuyduong63` | `#3`*, `#4`, `#6`, `#14`, `#21`, `#22`, `#24` | 7 | 54 | 24.8% | 75.0% | Tối ưu (`60%–85%`) |
| Nguyễn Văn Đạt | `Dat3746` | `#7`, `#10`, `#16` (50%) *(phối hợp `#3`)* | 3 | 60 | 27.5% | 83.3% | Tối ưu (`60%–85%`) |
| Nguyễn Thành Long | `ThanhLong2311` | `#11`, `#12`, `#23`, `#16` (50%) | 4 | 56 | 25.7% | 77.8% | Tối ưu (`60%–85%`) |
| Chưa gán (`Unassigned`) | — | Không có | 0 | 0 | 0.0% | — | Đạt 100% đã gán |
| **Tổng Baseline 19 Issue** | — | **`#2`–`#4`, `#6`–`#8`, `#10`–`#12`, `#14`–`#16`, `#18`–`#24`** | **19** | **218** | **100.0%** | **75.7%** *(TB)* | **Cân bằng** |

**Ghi chú phân chia và đánh giá cân bằng tải:**
- **Quy tắc chia Issue đồng phụ trách:**
  - Issue `#16` (`[WBS-1.4.3] Sửa lỗi và thu thập phản hồi` — `12 giờ`) có 2 assignee là `Dat3746` và `ThanhLong2311`, được chia đều `6 giờ/người`.
  - `*` Issue `#3` (`[WBS-1.1.2] Thu thập yêu cầu nghiệp vụ` — `10 giờ`) trên GitHub đang gắn cả `thuyduong63` và `Dat3746`; trong bảng trên `thuyduong63` giữ đầu mối chính `10 giờ` (nếu tách theo tỷ lệ BA/Tech Lead `6h / 4h` như tài liệu Task 03 thì Dương là `50 giờ` và Đạt là `64 giờ`, vẫn dưới ngưỡng quá tải).
- **Mức độ cân bằng tải:**
  - Tổng nỗ lực duy nhất của 19 Issue là **218 giờ** (trung bình **54.5 giờ/người**).
  - Chênh lệch tải giữa người cao nhất (`60 giờ` — `83.3%`) và thấp nhất (`48 giờ` — `66.7%`) là **12 giờ** (`5.5` điểm phần trăm tỷ trọng; chênh lệch Utilization `16.6% <= 20%`).
  - Không có thành viên nào bị quá tải (`> 100%`) trên 19 Issue WBS Cấp 3. Khi cộng thêm `32 giờ` công việc hỗ trợ (`Ẩn-01`, `Ẩn-02`) trong `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`, toàn bộ thành viên vẫn nằm dưới `100%`.

---

## 3. Báo cáo mô phỏng vòng đời tối thiểu 02 Issue

### 3.1. Kết quả đối chiếu thực tế trên GitHub và Git

Kiểm tra trực tiếp trạng thái các Issue trên kho `yennguyenhai670/project-qldacnttt` và lịch sử commit nhánh `nhom09-66httt1` ngày `2026-12-16`:

| Issue | Gói WBS | Assignee | Trạng thái Issue | Bằng chứng đã có | Bằng chứng còn thiếu để hoàn tất 4 bước Task 02 |
| :--- | :---: | :--- | :---: | :--- | :--- |
| [#2](https://github.com/yennguyenhai670/project-qldacnttt/issues/2) | `1.1.1` | `yennguyenhai670` | `closed` | Đã chuẩn hóa tiêu đề, Description 5 mục, Labels (`type:research`, `priority:high`), Milestone và đã đóng. Tài liệu đầu ra đã commit tại `9e89506`. | Issue hiện có `0` bình luận (chưa có comment nhận việc, chưa có comment link commit `Refs #2`, chưa tick `- [x]` Acceptance Criteria). |
| [#4](https://github.com/yennguyenhai670/project-qldacnttt/issues/4) | `1.1.3` | `thuyduong63` | `closed` | Đã chuẩn hóa tiêu đề, Description 5 mục, Labels (`type:research`, `priority:high`), Milestone và đã đóng. Tài liệu đầu ra đã commit tại `f71150e`. | Issue hiện có `0` bình luận (chưa có comment nhận việc, chưa có comment link commit `Refs #4`, chưa tick `- [x]` Acceptance Criteria). |
| [#7](https://github.com/yennguyenhai670/project-qldacnttt/issues/7) | `1.2.2` | `Dat3746` | `closed` | Đã chuẩn hóa tiêu đề, Description 5 mục, Labels (`type:design`, `priority:high`), Milestone và đã đóng. | Issue hiện có `0` bình luận; chưa có commit gắn `Refs #7` và chưa tick `- [x]` Acceptance Criteria trên GitHub. |

### 3.2. Quy trình 4 bước cần bổ sung trên GitHub cho tối thiểu 02 Issue

Để đạt trọn vẹn tiêu chí mô phỏng vòng đời Issue của Task 02 (khuyến nghị thực hiện trên 2 Issue `#2` và `#4`, hoặc 2 Issue đang mở như `#10` và `#14`):

1. **Bước 1 (Nhận việc):** Assignee chuyển trạng thái trên Project `Todo -> In Progress` và bình luận trực tiếp trên Issue xác nhận thời điểm bắt đầu.
2. **Bước 2 (Liên kết Commit):** Thành viên tạo commit cập nhật tài liệu/mã nguồn tương ứng trên nhánh `nhom09-66httt1` kèm cú pháp `Refs #<id>` trong thông điệp commit (ví dụ: `docs(nhom09-66httt1): [task02] cap nhat tai lieu WBS-1.1.1 (Refs #2)`).
3. **Bước 3 (Kiểm duyệt — Review):** Assignee chuyển Issue sang `In Review`, bình luận dẫn link tệp/commit đã hoàn thành; PM (`yennguyenhai670`) đối chiếu và tick `[x]` vào các tiêu chí nghiệm thu trong phần mô tả Issue rồi bình luận phê duyệt.
4. **Bước 4 (Đóng hoàn tất):** Chuyển trạng thái sang `Done` và đóng Issue (`Close issue`).

### 3.3. Bảng ghi nhận kết quả mô phỏng

| Issue mô phỏng | Assignee (`R`) | Commit tài liệu liên quan (hiện có) | Commit có `Refs #<id>` | Người review (`A`) | Trạng thái kiểm chứng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [#2](https://github.com/yennguyenhai670/project-qldacnttt/issues/2) (`1.1.1`) | `yennguyenhai670` | `9e89506` *(chưa gắn `Refs #2`)* | Cần bổ sung commit `Refs #2` | Nguyễn Hải Yến | Chưa đủ comment & tick `[x]` trên GitHub |
| [#4](https://github.com/yennguyenhai670/project-qldacnttt/issues/4) (`1.1.3`) | `thuyduong63` | `f71150e` *(chưa gắn `Refs #4`)* | Cần bổ sung commit `Refs #4` | Nguyễn Hải Yến | Chưa đủ comment & tick `[x]` trên GitHub |

---

## 4. Báo cáo xử lý tình huống Change Request `[CR-01]`

- **Issue theo dõi:** [#25 — `[CR-01] Tích hợp OCR/quét hóa đơn tự động`](https://github.com/yennguyenhai670/project-qldacnttt/issues/25)
- **Nhãn đã gắn:** `type:change-request`, `out-of-scope`
- **Trạng thái hiện tại trên GitHub:** `closed` (`Not planned`)

### 4.1. Nội dung xử lý theo 4 mục chuẩn

1. **Nguồn phát sinh & mô tả yêu cầu mới:** Đề xuất bổ sung chức năng OCR/quét hóa đơn tự động để trích xuất dữ liệu giao dịch từ ảnh hóa đơn.
2. **Phân tích tác động:**
   - **Phạm vi / WBS:** Thuộc danh sách `Out-of-Scope` đã chốt ở Task 01 (`02_tuyen_bo_pham_vi.md`); không nằm trong 19 gói WBS Cấp 3 hiện hành.
   - **Tiến độ:** Làm phát sinh thêm các bước nghiên cứu mô hình/API OCR, xử lý ảnh, thiết kế luồng sửa tay và kiểm thử bổ sung, đe dọa các mốc bàn giao.
   - **Nhân lực:** Đòi hỏi kỹ năng xử lý ảnh/OCR vượt quá quỹ giờ khả dụng (`72 giờ/người`) và phạm vi kỹ năng cốt lõi hiện tại của nhóm.
   - **Chất lượng:** Làm phân tán nguồn lực khỏi các chức năng `Must Have` (ghi nhận thu/chi, ngân sách, cảnh báo, dự đoán MA/WMA).
3. **Đề xuất phương án xử lý:** Từ chối đưa vào giai đoạn đồ án hiện tại; giữ OCR/AI trong danh mục `Out-of-Scope` để tránh Scope Creep.
4. **Quyết định phê duyệt:** PM từ chối yêu cầu cho giai đoạn hiện tại, gắn nhãn `type:change-request` + `out-of-scope` và đóng Issue theo trạng thái `Close as not planned`.

| Issue CR-01 | Nhãn kiểm soát | Quyết định | Trạng thái trên GitHub |
| :--- | :--- | :--- | :--- |
| [#25](https://github.com/yennguyenhai670/project-qldacnttt/issues/25) | `type:change-request`, `out-of-scope` | Từ chối — Giữ ở Out-of-Scope | `Closed (Not planned)` |

---

## 5. Tổng hợp tiến độ hoàn thiện Task 02 trên nhánh `nhom09-66httt1`

| Hạng mục kiểm tra | Trạng thái | Ghi chú đối chiếu |
| :--- | :---: | :--- |
| Gán đủ `Assignee` cho 19/19 Issue WBS (gồm `#21`–`#24`) | Hoàn tất | Đã khớp trên GitHub Issues và `02_bang_anh_xa_wbs_issues.md`. |
| Chuẩn hóa Description 5 mục, Labels, Milestones, Estimate, Dates | Hoàn tất | Đã cấu hình đủ 5 Milestone, bộ Labels và Custom Fields. |
| Xử lý tình huống `[CR-01]` tại Issue `#25` | Hoàn tất | Đã gắn `type:change-request`, `out-of-scope` và đóng `Not planned`. *(PM có thể thêm 01 comment ghi lý do từ chối trực tiếp dưới `#25` để lưu vết thảo luận).* |
| Thực hiện mô phỏng vòng đời tối thiểu 02 Issue (`comment` + `Refs #id` + `tick [x]`) | Cần bổ sung | Các Issue đã đóng hiện đều có `0` bình luận và chưa có commit chứa `Refs #<id>`. |
| Xác nhận 100% thành viên (4 người) có ít nhất 01 commit `[task02]` | Đang hoàn thiện | Đã có commit từ `yennguyenhai670`, `thuyduong63` và `Dat3746`; còn cần `ThanhLong2311` thực hiện tối thiểu 01 commit `[task02]`. |
