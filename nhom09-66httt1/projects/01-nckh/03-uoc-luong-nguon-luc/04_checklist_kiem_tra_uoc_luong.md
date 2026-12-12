# 04. Checklist kiểm tra ước lượng nguồn lực (15 Tiêu chí Self-Audit)

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Hải Yến (`2451160857` — PM)

> Đánh dấu `[x]` cho tiêu chí đã đối chiếu được trong tài liệu. Các mục cần lịch thực tế, xác nhận thành viên, cập nhật GitHub hoặc kiểm tra Git vẫn để `[ ]`; không dùng số liệu giả định làm bằng chứng xác nhận thực tế.

---

## Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đã được đối chiếu đầy đủ (19/19 gói).
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (19 gói Cấp 3 `1.1.1`–`1.5.3`) khớp 1-1 với 19 Issue (`#2`–`#24`, bao gồm 4 gói dự đoán `1.1.4` → `#21`, `1.2.4` → `#22`, `1.3.4` → `#23`, `1.4.4` → `#24`) trong `02_bang_anh_xa_wbs_issues.md` (đối chiếu ngày 2026-12-12).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, chuẩn bị/làm sạch dữ liệu, tích hợp, kiểm thử chức năng và dự đoán, đánh giá sai số, sửa lỗi, viết báo cáo và chuẩn bị slide.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (`1.1.4`, `1.3.3`–`1.3.4`, `1.4.1`–`1.4.4`, `1.5.1`–`1.5.2`, `Ẩn-01`, `Ẩn-02`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng / Vị trí đối chiếu:* Đối chiếu `02_bang_uoc_luong_pert_wbs.md` với mục `Ngoài phạm vi (Out-of-Scope)` trong `02_tuyen_bo_pham_vi.md`.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/Compute, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1) và `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & Mục 4).

## Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Mục 1 & Mục 2).
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng / Vị trí đối chiếu:* Cột `Cảnh báo bất định` trong `02_bang_uoc_luong_pert_wbs.md`.
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - *Minh chứng / Vị trí đối chiếu:* Cột `Cơ sở ước lượng (Basis of Estimates)` giải thích đầu ra/khối lượng của từng gói trong `02_bang_uoc_luong_pert_wbs.md`; cả nhóm đã rà soát và xác nhận file 02 ngày 2026-12-10.
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3: `Focus Factor = 0.75`) và `02_bang_uoc_luong_pert_wbs.md` (Mục 3: dòng `Quỹ dự phòng rủi ro 15%`).

## Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Theo thống nhất của nhóm, quỹ giờ khả dụng (`Available Hours`) dùng cùng giả định cho từng thành viên và đã tính trừ lịch học, lịch thi, việc cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3: 12 tuần × 8 giờ/tuần × Focus Factor 0.75).
- [x] **C10.** Theo giả định năng lực hiện tại, sau cân bằng tải **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng / Vị trí đối chiếu:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.2 & Mục 4.3, cập nhật ngày 2026-12-12 theo Assignees mới: `Utilization` từ `80.6%` đến `97.2%`, chênh lệch `16.6% <= 20%`).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng / Vị trí đối chiếu:* Skill Matrix tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2); Skill Gap, SPOF và phương án backup tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2); cả nhóm đã rà soát và xác nhận hai file ngày 2026-12-10.
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng / Vị trí đối chiếu:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3).

## Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng / Vị trí đối chiếu:* GitHub Project: https://github.com/users/yennguyenhai670/projects/6/views/3 (Roadmap) và https://github.com/users/yennguyenhai670/projects/6/views/5 (Table). Đối chiếu ngày 2026-12-12:
    - 19/19 Issue đã có `Estimate` PERT, `Start Date`/`Target Date` và đã cân bằng lại `Assignees` khớp với `02_bang_anh_xa_wbs_issues.md` và `03_phan_cong_va_can_bang_tai.md`.
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng:* Đã xác minh đủ 04 commit của Nguyễn Hải Yến (`04174d1`), Nguyễn Thùy Dương (`b78f49e`), Nguyễn Văn Đạt (`2948960`) và Nguyễn Thành Long (`676626c`) trên nhánh `nhom09-66httt1` ngày 2026-12-10.
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng / Vị trí đối chiếu:* Đã kiểm tra ngày 2026-12-10: nhánh hiện tại là `nhom09-66httt1`; các thay đổi nằm trong thư mục nhóm, không có tệp gốc hoặc tệp rác. Sau khi commit/push checklist, xác nhận `git status --short` không còn thay đổi.

---

## Xác nhận rà soát nhóm

- **PM rà soát & tổng hợp:** Nguyễn Hải Yến (`2451160857`)
- **Các thành viên xác nhận:** Nguyễn Thùy Dương, Nguyễn Văn Đạt, Nguyễn Thành Long

