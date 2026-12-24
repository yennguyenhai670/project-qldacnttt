# 03. Biểu đồ Gantt, Giả lập nén tiến độ và Schedule Baseline

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Ngày bắt đầu (`Ngày 0`):** `05/12/2026` • **Hạn chót mục tiêu (`T_mục tiêu`):** `04/03/2027` (`89` ngày lịch)
- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`)

---

## 1. Giả lập trễ 7 ngày và Nén tiến độ (Bước 6)

### 1.1. Kịch bản giả lập bắt buộc

Chọn gói kỹ thuật có độ lệch chuẩn lớn nhất trên Đường găng `CP`:

| Thông tin kịch bản giả lập | Nội dung nhóm điền |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày** | `1.3.1 — Xây dựng backend và API` (`#10`, $\sigma_D = 3.89$ ngày) |
| **Nguyên nhân trễ giả định** | Phát sinh lỗi xử lý xác thực demo & ràng buộc ngưỡng cảnh báo ngân sách khi ghép DB kết hợp trùng tuần thi giữa kỳ |
| **Tác động nếu không xử lý** | `D_CP` tăng từ **80 ngày** lên **87 ngày** (`D_1.3.1: 45 → 52 ngày`); `Z` mới $= (89 - 87) / 5.00 = +0.40$; `P(X <= 89)` tụt xuống **65.54%** (`< 85%`, rủi ro trễ hạn cao) |

### 1.2. Thiết kế và so sánh Fast Tracking vs Crashing

| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (`Rework / CP mới`) | Chọn? |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking** *(Song song hóa)* | `1.4.2`, `1.4.3` | Chốt sớm API contract & mock data để `1.4.2` chạy song song hoàn tất cùng ngày với `1.3.1` (`FF+2d → FF+0d`) và `1.4.3` đẩy sớm (`FF+3d → FF+1d`). | **−4 ngày** | Không tăng giờ công trực tiếp (`0` giờ tăng thêm) | Rủi ro phải test lại phần nhỏ nếu API thay đổi muộn; kiểm soát bằng API contract cố định. | **[x] Chọn** |
| **Crashing** *(Thêm nguồn lực)* | `1.3.1` | Điều chuyển `Nguyễn Thùy Dương` (`83.3%`, `60/72h`) hỗ trợ `Nguyễn Văn Đạt` phần việc phù hợp năng lực BA (`Backend 2/5`): chuẩn bị dữ liệu seed DB & kiểm thử checklist nghiệp vụ cho các endpoint theo API contract (`6 giờ` tách từ `38h` của Đạt; đã tính `~2 ngày` điều phối/bàn giao nên rút ròng `52d → 47d`). | **−5 ngày** | Dương: `60→66h` (`83.3% → 91.7%`); Đạt: `70→64h` (`97.2% → 88.9%`); Long: `62h` (`86.1%`); Yến: `58h` (`80.6%`). Chênh lệch `11.1% <= 20%`; chi phí tiền mặt `0 VNĐ`. | Cần đồng bộ git branch chặt chẽ và rà contract rõ ràng giữa Đạt và Dương để tránh xung đột. | **[x] Chọn** |
| **Kết hợp cả 2** | `1.3.1`, `1.4.2`, `1.4.3` | Kết hợp song song hóa test-fix + hỗ trợ nhân lực cho `1.3.1`. | **−9 ngày** | Đưa `D_CP` từ **87 ngày** xuống **78 ngày** (`Z = +2.20`, `P = 98.61%`) | Nhánh `1.5.1` vẫn giữ `TF >= 1`, không phát sinh đường găng mới vượt hạn chót. | **[x] Phương án chốt khi có sự cố** |

### 1.3. Kiểm tra ràng buộc và tính lại CPM sau nén tiến độ

| Mã WBS (sau nén) | Thay đổi áp dụng | `ES` | `D` (ngày) | `EF` | `LS` | `LF` | `TF` | Găng mới? |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1.3.1` | Trễ `+7d` rồi Crashing `−5d` (`45 → 52 → 47d`) | 15 | 47 | 62 | 15 | 62 | **0** | **Có** |
| `1.4.2` | Fast Tracking từ `FF+2d → FF+0d` theo `1.3.1` | 48 | 14 | 62 | 48 | 62 | **0** | **Có** |
| `1.4.3` | Fast Tracking từ `FF+3d → FF+1d` theo `1.4.2` | 56 | 7 | 63 | 56 | 63 | **0** | **Có** |
| `1.5.1` | Giữ `FS-3d` theo `1.4.3` | 60 | 7 | 67 | 61 | 68 | 1 | Không |
| `1.5.2` | Giữ `FS-2d` theo `1.4.3` | 61 | 7 | 68 | 61 | 68 | **0** | **Có** |
| `1.5.3` | Giữ `FS` sau `1.5.1`, `1.5.2` | 68 | 10 | 78 | 68 | 78 | **0** | **Có** |

*(Các gói trước `1.3.1` giữ nguyên `ES/EF/LS/LF/TF`; nhánh phụ trợ `1.3.2–1.3.4`, `1.4.1`, `1.4.4` vẫn có `TF >= 10` ngày.)*

- [x] Tất cả hành động nén đều tác động trực tiếp vào gói nằm trên Đường găng (`1.3.1`, `1.4.2`, `1.4.3` đều có `TF = 0`).
- [x] Đã kiểm tra ngược bảng Capacity/Utilization của Task 03: tổng vẫn giữ `250h`, không ai vượt `100%` (`80.6% – 91.7%`, chênh lệch `11.1% <= 20%`).
- [x] Đã tính lại CPM sau khi nén: `D_CP mới = 78 ngày < 89 ngày` (`Z = +2.20`, `P = 98.61%`), không phát sinh đường găng mới vượt hạn chót.

---

## 2. Biểu đồ Gantt (Mermaid) và Bảng Schedule Baseline (Bước 7)

### 2.1. Biểu đồ Gantt Schedule Baseline (Ngày 0 = `2026-12-05`)

```mermaid
gantt
    title Schedule Baseline - Du an NCKH (nhom09-66httt1)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1 - Khoi tao & Phan tich
    1.1.1 Bai toan & Stakeholders (Gang)   :crit, w111, 2026-12-05, 10d
    1.1.2 Thu thap yeu cau (Gang)          :crit, w112, 2026-12-07, 6d
    1.1.3 Pham vi & Nghiem thu (Gang)      :crit, w113, 2026-12-10, 10d
    1.1.4 Du lieu & Danh gia (TF 19d)      :w114, 2026-12-13, 6d

    section M2 - Thiet ke
    1.2.1 Quy trinh & Use Case (Gang)      :crit, w121, 2026-12-15, 12d
    1.2.2 Kien truc & CSDL (Gang)          :crit, w122, 2026-12-17, 19d
    1.2.3 Giao dien Prototype (TF 13d)     :w123, 2026-12-17, 10d
    1.2.4 Luong du doan chi tieu (TF 19d)  :w124, 2026-12-19, 6d

    section M3 - Phat trien
    1.3.1 Backend & API (Gang)             :crit, w131, 2026-12-20, 45d
    1.3.2 Frontend Web (TF 13d)            :w132, 2026-12-20, 30d
    1.3.3 Tich hop & Canh bao (TF 13d)     :w133, 2027-01-03, 16d
    1.3.4 Tich hop du doan (TF 12d)        :w134, 2027-01-01, 14d

    section M4 - Kiem thu & Danh gia
    1.4.1 Kich ban kiem thu (TF 16d)       :w141, 2026-12-27, 10d
    1.4.2 Kiem thu chuc nang & UI (Gang)   :crit, w142, 2027-01-22, 14d
    1.4.3 Sua loi & Phan hoi (Gang)        :crit, w143, 2027-02-01, 7d
    1.4.4 Danh gia du doan (TF 12d)        :w144, 2027-01-15, 10d

    section M5 - Dong goi & Ban giao
    1.5.1 Tai lieu huong dan (TF 1d)       :w151, 2027-02-05, 7d
    1.5.2 Bao cao NCKH & Slide (Gang)      :crit, w152, 2027-02-06, 7d
    1.5.3 Ho so & Demo cuoi (Gang)         :crit, w153, 2027-02-13, 10d

    section Moc ban giao & Han chot
    M1 Hoan thanh (Ngay 15)                :milestone, m1, 2026-12-20, 0d
    M2 Hoan thanh (Ngay 31)                :milestone, m2, 2027-01-05, 0d
    M3 Hoan thanh (Ngay 60)                :milestone, m3, 2027-02-03, 0d
    M4 Hoan thanh (Ngay 65)                :milestone, m4, 2027-02-08, 0d
    M5 Demo cuoi (Ngay 80)                 :milestone, m5, 2027-02-23, 0d
    Han chot muc tieu (Ngay 89, dem 9d)    :milestone, target, 2027-03-04, 0d
```

### 2.2. Bảng Schedule Baseline chốt cuối cùng (Khớp 100% CPM và Gantt)

*(Quy ước ngày: `Start Date = 2026-12-05 + ES`, `Target Date = 2026-12-05 + EF`)*

| Mã WBS | Issue # | Milestone (Due Date) | Phụ trách (`R`) | Start Date | Target Date | `D` (ngày) | Đường găng? |
| :--- | :---: | :--- | :--- | :---: | :---: | ---: | :---: |
| `1.1.1` | `#2` | `1.1` *(Due: `2026-12-20`)* | `yennguyenhai670` | `2026-12-05` | `2026-12-15` | 10 | **Có** |
| `1.1.2` | `#3` | `1.1` *(Due: `2026-12-20`)* | `thuyduong63`, `Dat3746` | `2026-12-07` | `2026-12-13` | 6 | **Có** |
| `1.1.3` | `#4` | `1.1` *(Due: `2026-12-20`)* | `thuyduong63` | `2026-12-10` | `2026-12-20` | 10 | **Có** |
| `1.1.4` | `#21` | `1.1` *(Due: `2026-12-20`)* | `thuyduong63` | `2026-12-13` | `2026-12-19` | 6 | Không |
| `1.2.1` | `#6` | `1.2` *(Due: `2027-01-05`)* | `thuyduong63` | `2026-12-15` | `2026-12-27` | 12 | **Có** |
| `1.2.2` | `#7` | `1.2` *(Due: `2027-01-05`)* | `Dat3746` | `2026-12-17` | `2027-01-05` | 19 | **Có** |
| `1.2.3` | `#8` | `1.2` *(Due: `2027-01-05`)* | `yennguyenhai670` | `2026-12-17` | `2026-12-27` | 10 | Không |
| `1.2.4` | `#22` | `1.2` *(Due: `2027-01-05`)* | `thuyduong63` | `2026-12-19` | `2026-12-25` | 6 | Không |
| `1.3.1` | `#10` | `1.3` *(Due: `2027-02-03`)* | `Dat3746` | `2026-12-20` | `2027-02-03` | 45 | **Có** |
| `1.3.2` | `#11` | `1.3` *(Due: `2027-02-03`)* | `ThanhLong2311` | `2026-12-20` | `2027-01-19` | 30 | Không |
| `1.3.3` | `#12` | `1.3` *(Due: `2027-02-03`)* | `ThanhLong2311` | `2027-01-03` | `2027-01-19` | 16 | Không |
| `1.3.4` | `#23` | `1.3` *(Due: `2027-02-03`)* | `ThanhLong2311` | `2027-01-01` | `2027-01-15` | 14 | Không |
| `1.4.1` | `#14` | `1.4` *(Due: `2027-02-08`)* | `thuyduong63` | `2026-12-27` | `2027-01-06` | 10 | Không |
| `1.4.2` | `#15` | `1.4` *(Due: `2027-02-08`)* | `yennguyenhai670` | `2027-01-22` | `2027-02-05` | 14 | **Có** |
| `1.4.3` | `#16` | `1.4` *(Due: `2027-02-08`)* | `Dat3746`, `ThanhLong2311` | `2027-02-01` | `2027-02-08` | 7 | **Có** |
| `1.4.4` | `#24` | `1.4` *(Due: `2027-02-08`)* | `thuyduong63` | `2027-01-15` | `2027-01-25` | 10 | Không |
| `1.5.1` | `#18` | `1.5` *(Due: `2027-02-23`)* | `yennguyenhai670` | `2027-02-05` | `2027-02-12` | 7 | Không |
| `1.5.2` | `#19` | `1.5` *(Due: `2027-02-23`)* | `yennguyenhai670` | `2027-02-06` | `2027-02-13` | 7 | **Có** |
| `1.5.3` | `#20` | `1.5` *(Due: `2027-02-23`)* | `yennguyenhai670` | `2027-02-13` | `2027-02-23` | 10 | **Có** |

---

## 3. Đồng bộ Schedule Baseline lên GitHub Projects Roadmap (Bước 8)

### 3.1. Checklist thao tác đồng bộ trên GitHub
- [x] Cập nhật trường `Start Date` và `Target Date` cho 100% Issues (`#2`–`#24`) khớp với bảng Schedule Baseline (Mục 2.2).
- [x] Cập nhật `Due Date` của từng Milestone (`1.1`: `2026-12-20`, `1.2`: `2027-01-05`, `1.3`: `2027-02-03`, `1.4`: `2027-02-08`, `1.5`: `2027-02-23`).
- [x] Tạo nhãn `critical-path` màu đỏ `#B60205` và gắn cho 10 GitHub Issues thuộc Đường găng (`#2`, `#3`, `#4`, `#6`, `#7`, `#10`, `#15`, `#16`, `#19`, `#20`).
- [x] Mở chế độ xem **Roadmap View** trên GitHub Projects, chụp ảnh màn hình rõ nét lưu tại `images/roadmap_baseline.png`.

### 3.2. Minh chứng ảnh Roadmap View

Ảnh chụp màn hình **Roadmap View** trên GitHub Projects (`https://github.com/users/yennguyenhai670/projects/6/views/3`) sau khi đồng bộ `Start Date`, `Target Date`, 5 Milestone và nhãn `critical-path` cho 10 Issue găng (`#2`, `#3`, `#4`, `#6`, `#7`, `#10`, `#15`, `#16`, `#19`, `#20`):

![GitHub Projects Roadmap Baseline](images/roadmap_baseline.png)

*(Ghi chú: Do khung nhìn theo quý trên trình duyệt khá rộng, các thanh mốc cuối `1.4.2`, `1.4.3`, `1.5.1–1.5.3` nằm phía bên phải ảnh; toàn bộ ngày chi tiết được đối chiếu khớp 100% tại Mục 2.2 và `04_checklist_kiem_tra_lich_bieu.md`.)*

---

## 4. Phân công biên soạn & rà soát

- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`).
- **Người rà soát & đối chiếu:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Văn Đạt.
