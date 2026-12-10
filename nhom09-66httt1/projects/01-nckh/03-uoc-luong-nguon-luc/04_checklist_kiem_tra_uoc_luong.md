# 04. Checklist kiểm tra ước lượng nguồn lực (15 Tiêu chí Self-Audit)

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Hải Yến (`2451160857` — PM)

> Đánh dấu `[x]` cho tiêu chí đã đối chiếu được trong tài liệu. Các mục cần lịch thực tế, xác nhận thành viên, cập nhật GitHub hoặc kiểm tra Git vẫn để `[ ]`; không dùng số liệu giả định làm bằng chứng xác nhận thực tế.

---

## Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng / Vị trí đối chiếu:* Đối chiếu 15 gói `1.1.1`–`1.5.3` trong `02_bang_uoc_luong_pert_wbs.md` với 15 issue cấp 3 trong [repository của nhóm](https://github.com/yennguyenhai670/project-qldacnttt) (issue #2–#20, không tính issue cha); đã xác minh ngày 2026-12-10.
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (`1.3.3`, `1.4.1`–`1.4.3`, `1.5.1`–`1.5.2`, `Ẩn-01`, `Ẩn-02`).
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
  - *Minh chứng / Vị trí đối chiếu:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4.2: bảng so sánh Trước – Sau cân bằng tải).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng / Vị trí đối chiếu:* Skill Matrix tại `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 2); Skill Gap, SPOF và phương án backup tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2); cả nhóm đã rà soát và xác nhận hai file ngày 2026-12-10.
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng / Vị trí đối chiếu:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3).

## Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng / Vị trí đối chiếu:* Chưa cập nhật; bổ sung URL Project và ngày đồng bộ sau khi thực hiện.
- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* Chưa xác minh; ghi tên từng thành viên và commit hash/URL sau khi kiểm tra trên nhánh `nhom09-66httt1`.
- [ ] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng / Vị trí đối chiếu:* Kiểm tra `git status` và `git log` trên nhánh `nhom09-66httt1`.

---

## Xác nhận rà soát nhóm

- **PM rà soát & tổng hợp:** Nguyễn Hải Yến (`2451160857`)
- **Các thành viên xác nhận:** Nguyễn Thùy Dương, Nguyễn Văn Đạt, Nguyễn Thành Long

## Các mục cần hoàn tất trước khi chốt

- **C13:** Cập nhật Estimate/Start Date/Target Date trên GitHub Projects rồi ghi link Project và ngày đồng bộ.
- **C14:** Ghi tên và mã/link commit `[task03]` của đủ bốn thành viên sau khi xác minh trên nhánh `nhom09-66httt1`.
- **C15:** Chạy kiểm tra Git trên nhánh làm việc và ghi nhận kết quả trước khi đánh dấu hoàn tất.
