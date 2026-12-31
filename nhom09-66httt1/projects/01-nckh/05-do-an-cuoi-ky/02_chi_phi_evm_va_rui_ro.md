<!-- HƯỚNG DẪN ĐIỀN VÀ RÀ SOÁT — Nguyễn Thùy Dương (BA)
- Mục 1: Đối chiếu 250h với Tệp 01, xác nhận đơn giá, dự phòng 10%, BAC và phân bổ PV theo 5 mốc.
- Mục 2: Ghi rõ mốc 50% là giả lập; kiểm tra PV, EV, AC, 6 chỉ số SV/CV/SPI/CPI/EAC/VAC và 2 hành động.
- Mục 3: Kiểm tra ít nhất 8 rủi ro, P, I, P×I, chiến lược, owner; điền số Issue thực tế cho 3 rủi ro cao.
- Sau khi hoàn tất, rà soát chéo với Tệp 01 và 04. Xóa ghi chú này nếu cần.
-->

# 02. Quản lý Chi phí (EVM) và Quản lý Rủi ro

- **Học phần:** CSE392 — Chương 5 (Quản lý Chi phí & EVM) và Chương 9 (Quản lý Rủi ro)
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Người phụ trách chính:** Nguyễn Thùy Dương (`2451160763` — BA)

---

## 1. Dự toán chi phí & Tổng ngân sách dự kiến (`BAC`)

### 1.1. Tham số đầu vào thống nhất
- **Tổng nỗ lực cơ sở (Task 03 — `02_bang_uoc_luong_pert_wbs.md`):** `250.00 giờ` (gồm `218.00 giờ` từ 19 gói WBS Cấp 3 và `32.00 giờ` công việc hỗ trợ `Ẩn-01`, `Ẩn-02`).
- **Đơn giá nhân công quy đổi giả định:** **`200.000 VNĐ/giờ`** *(áp dụng thống nhất cho Tệp 02 và Giá gói thầu tại Tệp 04)*.
- **Chi phí hạ tầng / Cloud / API:** `0 VNĐ` (chạy môi trường local/nội bộ, dùng công cụ open-source).
- **Quỹ dự phòng rủi ro (`Contingency Reserve` — 10%):** `10% × 50.000.000 = 5.000.000 VNĐ`.
- **Tổng ngân sách dự kiến (`BAC`):**
  $$\text{BAC} = (250 \times 200.000) + 0 + 5.000.000 = \mathbf{55.000.000\text{ VNĐ}}$$

### 1.2. Phân bổ Giá trị kế hoạch (`PV`) theo 5 Milestone

*(32 giờ công việc hỗ trợ `Ẩn-01`, `Ẩn-02` được phân bổ tương ứng theo 5 giai đoạn: `M1: +6h`, `M2: +6h`, `M3: +8h`, `M4: +8h`, `M5: +4h`.)*

| Milestone | Giờ WBS (h) | Giờ hỗ trợ (h) | Tổng giờ (h) | `PV` cơ sở (VNĐ) | Dự phòng 10% (VNĐ) | `PV` gồm dự phòng (VNĐ) | Tỷ trọng |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `M1` — `1.1` Khởi tạo và phân tích | 31 | 6 | 37 | 7.400.000 | 740.000 | **8.140.000** | 14.8% |
| `M2` — `1.2` Thiết kế | 39 | 6 | 45 | 9.000.000 | 900.000 | **9.900.000** | 18.0% |
| `M3` — `1.3` Phát triển | 88 | 8 | 96 | 19.200.000 | 1.920.000 | **21.120.000** | 38.4% |
| `M4` — `1.4` Kiểm thử và đánh giá | 40 | 8 | 48 | 9.600.000 | 960.000 | **10.560.000** | 19.2% |
| `M5` — `1.5` Đóng gói và bàn giao | 20 | 4 | 24 | 4.800.000 | 480.000 | **5.280.000** | 9.6% |
| **Tổng cộng (`BAC`)** | **218** | **32** | **250** | **50.000.000** | **5.000.000** | **55.000.000** | **100.0%** |

---

## 2. Bài toán Quản lý Giá trị Thu được (EVM) tại mốc giả lập 50% thời gian

### 2.1. Dữ liệu đầu vào tại mốc 50% thời gian (`T = 40 / 80 ngày` đường găng)
- **Giá trị kế hoạch (`PV`):** Theo tiến độ đến giữa dự án, kế hoạch hoàn thành `M1` (`37h`), `M2` (`45h`) và `50%` của `M3` (`48h`) = `130 giờ` × `200.000` = **`26.000.000 VNĐ`**.
- **Giá trị thu được (`EV`):** Khối lượng thực tế đạt được gồm `M1` (`37h`), `M2` (`45h`) và ~`34.4%` của `M3` (`33h`) = `115 giờ` × `200.000` = **`23.000.000 VNĐ`** *(chậm tiến độ ở `1.3.1 Backend & API`)*.
- **Chi phí thực tế (`AC`):** Thời gian thực tế đã tiêu tốn là `125 giờ` (do phát sinh xử lý lỗi kết nối DB và xác thực demo ở `1.3.1`) × `200.000` = **`25.000.000 VNĐ`**.

### 2.2. Tính toán đầy đủ 6 chỉ số EVM

| Chỉ số | Công thức | Thay số | Kết quả | Đánh giá trạng thái |
| :--- | :--- | :--- | :---: | :--- |
| **SV** *(Chênh lệch tiến độ)* | $\text{SV} = \text{EV} - \text{PV}$ | $23.000.000 - 26.000.000$ | **`-3.000.000 VNĐ`** | `SV < 0` → Chậm tiến độ |
| **CV** *(Chênh lệch chi phí)* | $\text{CV} = \text{EV} - \text{AC}$ | $23.000.000 - 25.000.000$ | **`-2.000.000 VNĐ`** | `CV < 0` → Vượt chi phí |
| **SPI** *(Hiệu suất tiến độ)* | $\text{SPI} = \dfrac{\text{EV}}{\text{PV}}$ | $\dfrac{23.000.000}{26.000.000}$ | **`0.88`** | `SPI < 1` → Đạt 88% tốc độ kế hoạch |
| **CPI** *(Hiệu suất chi phí)* | $\text{CPI} = \dfrac{\text{EV}}{\text{AC}}$ | $\dfrac{23.000.000}{25.000.000}$ | **`0.92`** | `CPI < 1` → Chỉ thu về 0.92đ/1đ chi |
| **EAC** *(Ước tính khi hoàn thành)* | $\text{EAC} = \dfrac{\text{BAC}}{\text{CPI}}$ | $\dfrac{55.000.000}{0.92}$ | **`59.782.609 VNĐ`** | Dự báo tổng chi phí tăng nếu giữ nguyên hiệu suất |
| **VAC** *(Chênh lệch khi hoàn thành)* | $\text{VAC} = \text{BAC} - \text{EAC}$ | $55.000.000 - 59.782.609$ | **`-4.782.609 VNĐ`** | Dự báo vượt ngân sách `BAC` ~4.78 triệu VNĐ |

### 2.3. Hai hành động điều chỉnh đề xuất
1. **Hành động 1 — Kéo `SPI` về `>= 1.00` (Fast Tracking):** Chốt cứng hợp đồng API (`API contract`) và bộ `seed data` để gói kiểm thử `1.4.2` bắt đầu song song ngay khi hoàn thành từng module API của `1.3.1`, bù lại `15 giờ` tiến độ đang bị trễ.
2. **Hành động 2 — Kéo `CPI` về `>= 0.98` (Cân bằng tải nội bộ):** Điều chuyển BA (`Nguyễn Thùy Dương`) hỗ trợ Tech Lead (`Nguyễn Văn Đạt`) viết script seed dữ liệu và unit check đầu vào cho `1.3.1`, giảm thời gian debug thừa mà không phát sinh thêm chi phí tiền mặt.

---

## 3. Sổ đăng ký rủi ro (Risk Register — 10 rủi ro)

*(Thang điểm: `P` Xác suất 1–5, `I` Tác động 1–5; Điểm rủi ro `P × I`: `1–6` Thấp, `8–12` Trung bình, `>= 15` Cao — 3 rủi ro cao nhất gắn Issue `risk:high` trên GitHub.)*

| Mã | Mô tả rủi ro | `P` | `I` | `P × I` | Mức độ | Chiến lược | Biện pháp ứng phó cụ thể | Risk Owner | Issue # |
| :---: | :--- | :-: | :-: | :-: | :---: | :--- | :--- | :--- | :---: |
| **R01** | Gói găng `1.3.1` (Backend & API, `45d`, $\sigma_D = 3.89$) bị trễ do lỗi DB hoặc xác thực demo. | 4 | 5 | **20** | **Cao** | Mitigate | Chốt API contract & ERD sớm; chia nhỏ theo module; ghép cặp kiểm tra API hàng tuần. | Nguyễn Văn Đạt | `[Chờ gắn Issue risk:high #1]` |
| **R02** | Phình phạm vi (*Scope Creep*): phát sinh yêu cầu ngoài baseline (AI/OCR, liên kết ngân hàng). | 4 | 4 | **16** | **Cao** | Avoid | Áp dụng chặt quy trình Change Request; từ chối ngay yêu cầu `Out-of-Scope` (như `CR-01` `#25`). | Nguyễn Hải Yến | `[Chờ gắn Issue risk:high #2]` |
| **R03** | Trùng lịch ôn thi giữa kỳ/cuối kỳ & bảo vệ (`15/01/2027`) làm giảm giờ thực tế của thành viên. | 4 | 4 | **16** | **Cao** | Mitigate | Tính sẵn hệ số `Focus Factor = 0.75`, khai báo tuần thi `4.5h/w` và chuẩn bị phương án Crashing/Fast Tracking. | Nguyễn Hải Yến | `[Chờ gắn Issue risk:high #3]` |
| **R04** | Điểm nghẽn đơn điểm (SPOF) ở `1.3.1` (Đạt) và `1.3.2` (Long) nếu 1 thành viên bận/ốm. | 3 | 4 | **12** | TB | Mitigate | Lưu tài liệu API contract, hướng dẫn chạy local và phân công `Backup` chéo giữa Đạt–Long. | Nguyễn Văn Đạt | — |
| **R05** | Lỗi ghép nối Frontend–Backend làm sai tổng thu/chi hoặc kích hoạt nhầm 3 mức cảnh báo (`80/90/100%`). | 3 | 4 | **12** | TB | Mitigate | Dùng chung bộ test case biên (`79.9%`, `80%`, `90%`, `100%`) và seed data cố định khi tích hợp `1.3.3`. | Nguyễn Thành Long | — |
| **R06** | Dữ liệu giả lập 12 tháng không đủ/thiếu tính nhất quán để tính MA/WMA và MAE/RMSE ở `1.4.4`. | 3 | 3 | **9** | TB | Mitigate | Kiểm tra cấu trúc 12 tháng liên tiếp ngay từ `1.1.4` (`Ẩn-02`) trước khi code `1.3.4`. | Nguyễn Thùy Dương | — |
| **R07** | Giao diện bị vỡ bố cục trên màn hình di động (`Responsive`). | 3 | 3 | **9** | TB | Mitigate | Thiết kế mobile-first gọn nhẹ và kiểm thử song song trên DevTools di động ở `1.4.2`. | Nguyễn Thành Long | — |
| **R08** | Xung đột Git (`merge conflict`) hoặc quên gắn `Refs/Closes #id` khi làm việc song song. | 3 | 2 | **6** | Thấp | Avoid | Quy ước `git pull --rebase` trước khi push; PM rà soát định kỳ GitHub Projects. | Nguyễn Hải Yến | — |
| **R09** | Sai lệch số liệu giữa tài liệu Task 01–04 và `05-do-an-cuoi-ky/`. | 2 | 3 | **6** | Thấp | Mitigate | Khóa Baseline ở Tệp 01 và kiểm tra chéo theo Checklist `F01–F12` trước khi khóa kho 24h. | Nguyễn Hải Yến | — |
| **R10** | Máy demo gặp sự cố môi trường/cơ sở dữ liệu ngay trước buổi bảo vệ `15/01/2027`. | 2 | 3 | **6** | Thấp | Transfer / Mitigate | Cài đặt và chạy thử trên tối thiểu 2 máy cá nhân; sao lưu sẵn file seed DB & bản PDF slide. | Nguyễn Thành Long | — |
