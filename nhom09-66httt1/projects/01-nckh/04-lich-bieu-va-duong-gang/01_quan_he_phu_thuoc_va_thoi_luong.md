# 01. Quan hệ phụ thuộc và thời lượng công việc (PDM & Effort → Duration)

## Thông tin chung nhóm thực hiện

| Thông tin nhóm | Nội dung |
| :--- | :--- |
| **Tên nhóm / lớp** | Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1` |
| **Tên đề tài NCKH** | Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu |
| **Kho Fork (URL)** | `https://github.com/yennguyenhai670/project-qldacnttt` |
| **Nhánh làm bài** | `nhom09-66httt1` |
| **GitHub Project (URL)** | `https://github.com/users/yennguyenhai670/projects/6` |
| **Ngày bắt đầu dự án (Ngày 0)** | `05/12/2026` (`2026-12-05`) |
| **Hạn chót mục tiêu (`T_mục tiêu`)** | `04/03/2027` (`2027-03-04` — Tổng số ngày lịch: **89 ngày**) |

---

## 1. Thiết lập quy ước lịch và quy đổi Effort → Duration

### 1.1. Khai báo khung lịch dự án và các tuần thi / tuần bận

Dựa trên quỹ giờ khả dụng ở Task 03 (`01_co_cau_va_nang_luc_nguon_luc.md`: trung bình `8 giờ rảnh/tuần × 0.75 Focus Factor = 6.00 giờ khả dụng/tuần/thành viên`):

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái | Quỹ giờ khả dụng TB/tuần/TV | Ghi chú tác động |
| :--- | :---: | :--- | :---: | :--- |
| Tuần 1 – Tuần 5 | `05/12/2026 – 08/01/2027` | Bình thường | `6.00 h/tuần` | Triển khai phân tích, thiết kế và khởi tạo Backend/Frontend |
| Tuần 6 – Tuần 7 | `09/01/2027 – 22/01/2027` | Tuần ôn & thi giữa kỳ | `4.50 h/tuần` | Giảm công suất trong tuần thi; đã tính giãn gối đầu ở các gói phát triển/test |
| Tuần 8 – Tuần 11 | `23/01/2027 – 19/02/2027` | Bình thường | `6.00 h/tuần` | Tập trung hoàn thiện tích hợp, kiểm thử, sửa lỗi và đánh giá dự đoán |
| Tuần 12 – Tuần 13 | `20/02/2027 – 04/03/2027` | Tuần hoàn thiện / Bảo vệ | `6.00 h/tuần` | Viết báo cáo NCKH, slide, kịch bản bảo vệ và tổng duyệt demo |

### 1.2. Công thức quy đổi Effort (`E`) sang Duration (`D` — ngày lịch)

- `D_tuần = E_gói / Σ(Giờ khả dụng/tuần của các thành viên trực tiếp làm gói)`
- `D = ⌈D_tuần × 7⌉` (làm tròn lên số nguyên ngày lịch; tuyệt đối không lấy `E / 8 giờ/ngày` như nhân sự toàn thời gian).
- Với các gói có **1 người phụ trách (`R`)**: `Σ giờ khả dụng/tuần = 6.00 h/tuần`.
- Với các gói có **2 người cùng thực hiện (`1.1.2`, `1.4.3`)**: `Σ giờ khả dụng/tuần = 12.00 h/tuần`.

### 1.3. Bảng quy đổi Effort → Duration cho 100% gói WBS Cấp 3 (19/19 gói In-Scope)

| Mã WBS | Issue # | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | Quỹ giờ/tuần (h/w) | `D_tuần` | Trùng thi? | Duration `D` (ngày) |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | :---: | ---: |
| `1.1.1` | `#2` | Xác định bài toán và stakeholders | `yennguyenhai670` | 8.00 | 6.00 | 1.33 | Không | **10** |
| `1.1.2` | `#3` | Thu thập yêu cầu nghiệp vụ | `thuyduong63`, `Dat3746` | 10.00 | 12.00 | 0.83 | Không | **6** |
| `1.1.3` | `#4` | Xác định phạm vi và tiêu chí nghiệm thu | `thuyduong63` | 8.00 | 6.00 | 1.33 | Không | **10** |
| `1.1.4` | `#21` | Xác định dữ liệu và phương pháp đánh giá | `thuyduong63` | 5.00 | 6.00 | 0.83 | Không | **6** |
| `1.2.1` | `#6` | Thiết kế quy trình và use case | `thuyduong63` | 10.00 | 6.00 | 1.67 | Không | **12** |
| `1.2.2` | `#7` | Thiết kế kiến trúc và cơ sở dữ liệu | `Dat3746` | 16.00 | 6.00 | 2.67 | Không | **19** |
| `1.2.3` | `#8` | Thiết kế giao diện prototype | `yennguyenhai670` | 8.00 | 6.00 | 1.33 | Không | **10** |
| `1.2.4` | `#22` | Thiết kế luồng dự đoán chi tiêu | `thuyduong63` | 5.00 | 6.00 | 0.83 | Không | **6** |
| `1.3.1` | `#10` | Xây dựng backend và API | `Dat3746` | 38.00 | 6.00 | 6.33 | Có (T6–T7) | **45** |
| `1.3.2` | `#11` | Xây dựng frontend | `ThanhLong2311` | 25.00 | 6.00 | 4.17 | Có (T6–T7) | **30** |
| `1.3.3` | `#12` | Tích hợp dữ liệu và cảnh báo ngân sách | `ThanhLong2311` | 13.00 | 6.00 | 2.17 | Có (T6–T7) | **16** |
| `1.3.4` | `#23` | Xây dựng và tích hợp phương pháp dự đoán | `ThanhLong2311` | 12.00 | 6.00 | 2.00 | Có (T6–T7) | **14** |
| `1.4.1` | `#14` | Viết kịch bản kiểm thử | `thuyduong63` | 8.00 | 6.00 | 1.33 | Không | **10** |
| `1.4.2` | `#15` | Kiểm thử chức năng và giao diện | `yennguyenhai670` | 12.00 | 6.00 | 2.00 | Không | **14** |
| `1.4.3` | `#16` | Sửa lỗi và thu thập phản hồi | `Dat3746`, `ThanhLong2311` | 12.00 | 12.00 | 1.00 | Không | **7** |
| `1.4.4` | `#24` | Đánh giá độ chính xác dự đoán | `thuyduong63` | 8.00 | 6.00 | 1.33 | Không | **10** |
| `1.5.1` | `#18` | Viết tài liệu hướng dẫn | `yennguyenhai670` | 6.00 | 6.00 | 1.00 | Không | **7** |
| `1.5.2` | `#19` | Chuẩn bị báo cáo và slide | `yennguyenhai670` | 6.00 | 6.00 | 1.00 | Không | **7** |
| `1.5.3` | `#20` | Tổng hợp hồ sơ và demo cuối | `yennguyenhai670` | 8.00 | 6.00 | 1.33 | Không | **10** |

---

## 2. Quan hệ phụ thuộc kỹ thuật (PDM) và Kiểm tra DAG

### 2.1. Bảng phụ thuộc kỹ thuật PDM (100% gói WBS Cấp 3)

| Mã WBS | Tên gói công việc | Tiền nhiệm (Predecessors) | Loại quan hệ | Lead / Lag (ngày) | Lý do phụ thuộc kỹ thuật |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `1.1.1` | Xác định bài toán và stakeholders | `—` *(Khởi đầu)* | `—` | `0` | Gói khởi đầu dự án (`ES = 0`). |
| `1.1.2` | Thu thập yêu cầu nghiệp vụ | `1.1.1` | `SS` | `+2` | Sau khi chốt bài toán sơ bộ 2 ngày, BA bắt đầu khảo sát/thu thập yêu cầu. |
| `1.1.3` | Xác định phạm vi và tiêu chí nghiệm thu | `1.1.2` | `FS` | `-3` | Gối đầu 3 ngày cuối thu thập yêu cầu để tổng hợp Scope Baseline & MoSCoW. |
| `1.1.4` | Xác định dữ liệu và phương pháp đánh giá | `1.1.3` | `SS` | `+3` | Sau khi có khung In-Scope 3 ngày, chốt cấu trúc dữ liệu 12 tháng & MAE/RMSE. |
| `1.2.1` | Thiết kế quy trình và use case | `1.1.3` | `FS` | `-5` | Khi đã rõ danh sách chức năng Must Have, BA bắt đầu vẽ Use Case song song hoàn thiện Scope. |
| `1.2.2` | Thiết kế kiến trúc và cơ sở dữ liệu | `1.2.1` | `SS` | `+2` | Có luồng nghiệp vụ sơ bộ sau 2 ngày là Tech Lead thiết kế kiến trúc & ERD 5 bảng. |
| `1.2.3` | Thiết kế giao diện prototype | `1.2.1` | `SS` | `+2` | Có danh sách Use Case sau 2 ngày là thiết kế wireframe 6 màn hình. |
| `1.2.4` | Thiết kế luồng dự đoán chi tiêu | `1.1.4` | `FS` | `0` | Chốt xong dữ liệu 12 tháng & công thức MAE/RMSE mới thiết kế luồng MA/WMA. |
| `1.3.1` | Xây dựng backend và API | `1.2.2` | `SS` | `+3` | Sau khi chốt cấu trúc thư mục & bảng DB cốt lõi 3 ngày, bắt đầu dựng khung Backend/API. |
| `1.3.2` | Xây dựng frontend | `1.2.3` | `SS` | `+3` | Có wireframe màn hình Login & Thu/Chi sau 3 ngày là code giao diện song song. |
| `1.3.3` | Tích hợp dữ liệu và cảnh báo ngân sách | `1.3.1`, `1.3.2` | `SS`, `SS` | `+14`, `+10` | Khi Backend có API giao dịch/ngân sách và Frontend xong khung form thì bắt đầu ghép nối. |
| `1.3.4` | Xây dựng và tích hợp phương pháp dự đoán | `1.2.4`, `1.3.1` | `FS`, `SS` | `0`, `+12` | Cần xong thiết kế luồng dự đoán (`1.2.4`) và Backend có API tổng hợp chi tiêu (`1.3.1`). |
| `1.4.1` | Viết kịch bản kiểm thử | `1.2.1` | `FS` | `0` | Dựa trên bộ Use Case đã chốt để viết 20–25 test cases chuẩn. |
| `1.4.2` | Kiểm thử chức năng và giao diện | `1.3.1`, `1.3.2`, `1.3.3`, `1.4.1` | `FF`, `FF`, `SS`, `FS` | `+2`, `+4`, `+6`, `0` | Cần đủ test case (`1.4.1`), module tích hợp (`1.3.3`) và chỉ hoàn tất test sau khi BE/FE hoàn thành. |
| `1.4.3` | Sửa lỗi và thu thập phản hồi | `1.4.2` | `FF` | `+3` | Sửa lỗi song song trong lúc test và kết thúc hoàn toàn sau khi kiểm thử xong 3 ngày. |
| `1.4.4` | Đánh giá độ chính xác dự đoán | `1.3.4` | `FS` | `0` | Chức năng MA/WMA chạy xong mới tiến hành chạy thực nghiệm 3 tháng cuối và tính MAE/RMSE. |
| `1.5.1` | Viết tài liệu hướng dẫn | `1.4.3` | `FS` | `-3` | Khi prototype ổn định giai đoạn cuối bug fixing, cập nhật README & hướng dẫn chạy. |
| `1.5.2` | Chuẩn bị báo cáo và slide | `1.4.3`, `1.4.4` | `FS`, `FS` | `-2`, `0` | Cần kết quả đánh giá dự đoán (`1.4.4`) và bản sửa lỗi gần hoàn tất (`1.4.3`) để chốt số liệu báo cáo. |
| `1.5.3` | Tổng hợp hồ sơ và demo cuối | `1.5.1`, `1.5.2` | `FS`, `FS` | `0`, `0` | Đủ README, báo cáo, slide mới rà soát chéo toàn bộ hồ sơ và tổng duyệt demo cuối. |

### 2.2. Kiểm tra tính hợp lệ của mạng công việc (DAG)

- [x] **Không tồn tại vòng lặp (Cycle):** Mọi quan hệ đều đi theo chiều tiến từ `1.1` → `1.2` → `1.3` → `1.4` → `1.5`, đồ thị là DAG hợp lệ.
- [x] **Không tồn tại nút mồ côi:** Mọi gói (trừ gói khởi đầu `1.1.1`) đều có ít nhất 1 Tiền nhiệm; mọi gói (trừ gói kết thúc `1.5.3`) đều có ít nhất 1 kế tiếp.
- [x] **Có giải trình kỹ thuật:** Toàn bộ quan hệ `SS`, `FF` và `Lead/Lag` đều có lý do nghiệp vụ/kỹ thuật rõ ràng.
