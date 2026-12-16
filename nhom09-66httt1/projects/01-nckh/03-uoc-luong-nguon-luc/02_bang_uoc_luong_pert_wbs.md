# 02. Bảng ước lượng nguồn lực PERT theo WBS Cấp 3 & Dự toán

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`)

> **Cơ sở lập kế hoạch:** Ước lượng dưới đây là `person-hours` (giờ công người), dựa trên phạm vi và đầu ra mô tả trong WBS. Các dòng PERT giữ nguyên giá trị `O`, `M`, `P`, `E` đã đối chiếu với `02_bang_anh_xa_wbs_issues.md` (Task 02) và `03_danh_gia_va_can_bang_nguon_luc.md` (Task 03), đồng thời bổ sung đầy đủ phương sai $V_i = \sigma_i^2$, độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$, phân tích khoảng tin cậy và bảng cảnh báo gói có $\sigma$ cao.

---

## 1. Quy ước tính toán và ngưỡng cảnh báo

Với mỗi gói công việc WBS Cấp 3 thuộc phạm vi In-Scope (đơn vị: **giờ công / person-hours**):

- **Ràng buộc cận:** $0 < O_i \le M_i \le P_i$
- **Giá trị kỳ vọng:** $E_i = \dfrac{O_i + 4M_i + P_i}{6}$
- **Độ lệch chuẩn:** $\sigma_i = \dfrac{P_i - O_i}{6}$
- **Phương sai:** $V_i = \sigma_i^2 = \left(\dfrac{P_i - O_i}{6}\right)^2$
- **Hợp nhất theo Milestone và toàn dự án:**
  - Tổng nỗ lực cơ sở: $E_{\text{tổng}} = \sum_{i=1}^{n} E_i$
  - Độ lệch chuẩn hợp nhất (không cộng tuyến tính $\sum \sigma_i$): $\sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{n} \sigma_i^2} = \sqrt{\sum_{i=1}^{n} V_i}$
- **Quy tắc làm tròn:** Giữ 2 chữ số thập phân trong bảng tính PERT; khi cập nhật lên trường `Estimate` của GitHub Projects làm tròn theo số nguyên giờ (`E` hiện tại của tất cả 19 gói đều là số nguyên).
- **Ngưỡng cảnh báo rủi ro:**
  - **Thấp:** $\sigma_i \le 1.00$ giờ
  - **Trung bình:** $1.00 < \sigma_i < 2.00$ giờ
  - **Cao (Cảnh báo bắt buộc):** $\sigma_i \ge 2.00$ giờ hoặc $P_i - O_i \ge 12$ giờ

---

## 2. Bảng PERT chi tiết cho 100% WBS Cấp 3 (khớp 1-1 GitHub Issues) và Công việc ẩn

*(Đơn vị: `person-hours` — tổng giờ công của các thành viên tham gia; `R` khớp với `Assignees` mới nhất trên GitHub Projects.)*

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| **1.1.1** | `#2` | Xác định bài toán và stakeholders | `yennguyenhai670` | 6 | 8 | 10 | 8.00 | 0.67 | 0.44 | Thấp | 1 tài liệu tổng quan, mục tiêu SMART, 5 nhóm stakeholders, 2 vòng rà soát. |
| **1.1.2** | `#3` | Thu thập yêu cầu nghiệp vụ | `thuyduong63`, `Dat3746` | 7 | 10 | 13 | 10.00 | 1.00 | 1.00 | Thấp | Khảo sát sinh viên; 9 FR, 5 NFR, ưu tiên MoSCoW và quy tắc cảnh báo/dự đoán. |
| **1.1.3** | `#4` | Xác định phạm vi và tiêu chí nghiệm thu | `thuyduong63` | 6 | 8 | 10 | 8.00 | 0.67 | 0.44 | Thấp | Chốt Scope Baseline, In/Out-of-Scope và 7 tiêu chí bàn giao D01–D07. |
| **1.1.4** | `#21` | Xác định dữ liệu và phương pháp đánh giá | `thuyduong63` | 3 | 5 | 7 | 5.00 | 0.67 | 0.44 | Thấp | Chốt cấu trúc tổng chi theo tháng, cửa sổ 3 tháng, tập test 3 tháng cuối và MAE/RMSE. |
| **1.2.1** | `#6` | Thiết kế quy trình và use case | `thuyduong63` | 7 | 10 | 13 | 10.00 | 1.00 | 1.00 | Thấp | 6 Use Case chi tiết và sơ đồ luồng ghi nhận giao dịch, ngân sách, cảnh báo. |
| **1.2.2** | `#7` | Thiết kế kiến trúc và cơ sở dữ liệu | `Dat3746` | 12 | 16 | 20 | 16.00 | 1.33 | 1.78 | Trung bình | Sơ đồ kiến trúc 3 tầng, ERD 5 bảng cốt lõi và API contract (~12–15 endpoints). |
| **1.2.3** | `#8` | Thiết kế giao diện prototype | `yennguyenhai670` | 5 | 8 | 11 | 8.00 | 1.00 | 1.00 | Thấp | Wireframe/prototype 6 màn hình: Login, Thu/Chi, Danh mục, Ngân sách, Dashboard, Dự đoán. |
| **1.2.4** | `#22` | Thiết kế luồng dự đoán chi tiêu | `thuyduong63` | 3 | 5 | 7 | 5.00 | 0.67 | 0.44 | Thấp | Đặc tả 2 phương pháp (MA, WMA `1:2:3`), điều kiện đủ 12 tháng dữ liệu và UI hiển thị. |
| **1.3.1** | `#10` | Xây dựng backend và API | `Dat3746` | 28 | 38 | 48 | 38.00 | 3.33 | 11.11 | **Cao** | ~12–15 REST endpoints CRUD, xác thực demo, tính ngân sách và kết nối SQLite/DB. |
| **1.3.2** | `#11` | Xây dựng frontend | `ThanhLong2311` | 19 | 25 | 31 | 25.00 | 2.00 | 4.00 | **Cao** | 6 màn hình web responsive, biểu mẫu nhập thu/chi nhanh, bộ lọc và biểu đồ Dashboard. |
| **1.3.3** | `#12` | Tích hợp dữ liệu và cảnh báo ngân sách | `ThanhLong2311` | 9 | 13 | 17 | 13.00 | 1.33 | 1.78 | Trung bình | Ghép FE–BE–DB; xử lý logic tính % ngân sách và kích hoạt 3 mức cảnh báo tự động. |
| **1.3.4** | `#23` | Xây dựng và tích hợp phương pháp dự đoán | `ThanhLong2311` | 8 | 12 | 16 | 12.00 | 1.33 | 1.78 | Trung bình | Hàm tổng hợp chi theo tháng, tính MA/WMA trên 3 tháng gần nhất và API/UI kết quả. |
| **1.4.1** | `#14` | Viết kịch bản kiểm thử | `thuyduong63` | 6 | 8 | 10 | 8.00 | 0.67 | 0.44 | Thấp | ~20–25 test cases cho CRUD, ngân sách, dữ liệu biên, 3 mức cảnh báo và dự đoán. |
| **1.4.2** | `#15` | Kiểm thử chức năng và giao diện | `yennguyenhai670` | 8 | 12 | 16 | 12.00 | 1.33 | 1.78 | Trung bình | Chạy 100% test cases trên trình duyệt desktop/mobile; lập biên bản & Defect Log. |
| **1.4.3** | `#16` | Sửa lỗi và thu thập phản hồi | `Dat3746`, `ThanhLong2311` | 7 | 12 | 17 | 12.00 | 1.67 | 2.78 | Trung bình | Khắc phục bug ưu tiên cao/TB sau test nội bộ và họp xử lý rủi ro phát sinh. |
| **1.4.4** | `#24` | Đánh giá độ chính xác dự đoán | `thuyduong63` | 5 | 8 | 11 | 8.00 | 1.00 | 1.00 | Thấp | Chạy MA & WMA trên cùng 3 tháng kiểm thử cuối; tính MAE/RMSE và nhận xét sai số. |
| **1.5.1** | `#18` | Viết tài liệu hướng dẫn | `yennguyenhai670` | 4 | 6 | 8 | 6.00 | 0.67 | 0.44 | Thấp | `README.md` hướng dẫn cài đặt môi trường, nạp seed data, lệnh chạy và tài khoản demo. |
| **1.5.2** | `#19` | Chuẩn bị báo cáo và slide | `yennguyenhai670` | 4 | 6 | 8 | 6.00 | 0.67 | 0.44 | Thấp | Chỉnh sửa tài liệu, viết báo cáo NCKH (`baocao_doan.pdf`), làm slide & kịch bản bảo vệ. |
| **1.5.3** | `#20` | Tổng hợp hồ sơ và demo cuối | `yennguyenhai670` | 6 | 8 | 10 | 8.00 | 0.67 | 0.44 | Thấp | Rà soát chéo toàn bộ hồ sơ Git, đối chiếu checklist và chạy tổng duyệt demo 2–3 lần. |
| **Ẩn-01** | `—` | Họp nhóm định kỳ và đồng bộ GitHub Projects | Cả nhóm (PM chủ trì) | 20 | 24 | 28 | 24.00 | 1.33 | 1.78 | Trung bình | 6 buổi họp định kỳ & xử lý rủi ro × 1 giờ × 4 thành viên = 24 person-hours. |
| **Ẩn-02** | `—` | Chuẩn bị và làm sạch dữ liệu mẫu (`seed data`) | `yennguyenhai670`, `thuyduong63` | 5 | 8 | 11 | 8.00 | 1.00 | 1.00 | Thấp | Tạo và làm sạch bộ dữ liệu giả lập tối thiểu 12 tháng liên tiếp (~120+ giao dịch mẫu). |

*(Không đưa hạng mục `Out-of-Scope` như AI/OCR, liên kết ngân hàng thật, Cloud production vào bảng ước lượng.)*

---

## 3. Bảng tổng hợp Bottom-Up theo Milestone (WBS Cấp 2) và Dự phòng

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` | Tổng `M` | Tổng `P` | Tổng `E` (h) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.1` | Khởi tạo và phân tích | 4 | 22 | 31 | 40 | 31.00 | 2.33 | 1.53 | Rủi ro thấp, phạm vi rõ ràng |
| `1.2` | Thiết kế | 4 | 27 | 39 | 51 | 39.00 | 4.22 | 2.05 | Rủi ro trung bình ở kiến trúc/CSDL |
| `1.3` | Phát triển | 4 | 64 | 88 | 112 | 88.00 | 18.67 | 4.32 | **Độ bất định cao nhất** (chiếm 52.8% tổng phương sai) |
| `1.4` | Kiểm thử và đánh giá | 4 | 26 | 40 | 54 | 40.00 | 6.00 | 2.45 | Rủi ro trung bình do phụ thuộc bug fixing (`1.4.3`) |
| `1.5` | Đóng gói và bàn giao | 3 | 14 | 20 | 26 | 20.00 | 1.33 | 1.15 | Rủi ro thấp, chủ yếu rà soát hồ sơ |
| `Ẩn` | Công việc hỗ trợ (`Ẩn-01`, `Ẩn-02`) | 2 | 25 | 32 | 39 | 32.00 | 2.78 | 1.67 | Rủi ro thấp, lịch họp & seed data chủ động |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **21** | **178** | **250** | **322** | **250.00** | **35.33** | **5.94** | **$\sigma_{\text{tổng}} = \sqrt{35.33} = 5.94$ giờ** |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **37.50** | — | — | Chọn `15%` (giữa khung `10%–20%`) vì có gói lập trình `1.3.1`, `1.3.2` $\sigma \ge 2.00$ và trùng lịch học/thi |
| **Tổng kế hoạch** | **Baseline + Dự phòng** | **21** | — | — | — | **287.50** | — | — | Nằm gọn trong `Available Hours = 288.00` giờ toàn nhóm |

---

## 4. Phân tích khoảng tin cậy thống kê (Confidence Intervals)

Với $E_{\text{tổng}} = 250.00$ giờ và độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = 5.94$ giờ, đối chiếu với tổng quỹ giờ khả dụng của nhóm (`Available Hours = 288.00` giờ theo `01_co_cau_va_nang_luc_nguon_luc.md`):

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`288.00 h`) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :---: |
| `68.26%` | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | `[244.06, 255.94]` | Cận trên `255.94 h < 288.00 h` (dư `32.06 h`) | **Đạt (Khả thi cao)** |
| `95.45%` | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | `[238.11, 261.89]` | Cận trên `261.89 h < 288.00 h` (dư `26.11 h`) | **Đạt (Khả thi)** |
| `99.73%` | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | `[232.17, 267.83]` | Cận trên `267.83 h < 288.00 h` (dư `20.17 h`) | **Đạt (An toàn cả khi gặp rủi ro 3σ)** |

*(Nhận xét: Ngay cả ở mức tin cậy `99.73%`, cận trên `267.83` giờ vẫn thấp hơn quỹ giờ khả dụng `288.00` giờ của 4 thành viên. Khi cộng thêm quỹ dự phòng `37.50` giờ, tổng kế hoạch `287.50` giờ vẫn sát ngưỡng khả thi `288.00` giờ.)*

---

## 5. Danh sách gói rủi ro cao (`sigma` chạm/vượt ngưỡng) và biện pháp giảm thiểu

Các gói có $\sigma_i \ge 2.00$ giờ hoặc $P_i - O_i \ge 12$ giờ (cùng gói cận ngưỡng `1.4.3` có $\sigma = 1.67$ giờ):

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :--- | :---: | ---: | ---: | :--- | :--- |
| **`1.3.1`** | `#10` | 20.00 | **3.33** | Khối lượng API lớn (~12–15 endpoints), xử lý xác thực và ràng buộc dữ liệu ngân sách dễ phát sinh lỗi tích hợp DB. | Chốt sớm API contract và ERD ở `1.2.2`; chia nhỏ theo từng module (Auth → Giao dịch → Ngân sách); ghép cặp kiểm tra API với `ThanhLong2311`. |
| **`1.3.2`** | `#11` | 12.00 | **2.00** | Giao diện responsive cho 6 màn hình + biểu đồ Dashboard có thể tốn thời gian căn chỉnh trên mobile. | Dùng template/CSS gọn nhẹ, ưu tiên chức năng cốt lõi `Must Have` trước, kiểm thử song song trên trình duyệt ngay khi xong từng màn hình. |
| **`1.4.3`** *(cận ngưỡng)* | `#16` | 10.00 | 1.67 | Số lượng lỗi phát hiện sau vòng kiểm thử `1.4.2` phụ thuộc chất lượng code giai đoạn `1.3`. | Áp dụng test sớm từng phần, họp xử lý rủi ro kịp thời và chia đều 2 người (`Dat3746`, `ThanhLong2311`) để sửa song song BE/FE. |

---

## 6. Ước lượng tài nguyên phi nhân sự và dự toán chi phí giả định

### 6.1. Tài nguyên phi nhân sự theo giai đoạn

| Nhóm giai đoạn | Thiết bị / Compute cần dùng | Phần mềm / Dữ liệu | Chi phí trực tiếp dự kiến |
| :--- | :--- | :--- | :---: |
| `1.1`–`1.2` Phân tích & Thiết kế | Laptop cá nhân; không cần GPU rời | VS Code, Draw.io/Mermaid, GitHub | `0 VNĐ` |
| `1.3`–`1.4` Phát triển & Kiểm thử | Laptop cá nhân chạy local server/database | Stack open-source, trình duyệt, seed data giả lập | `0 VNĐ` |
| `1.5` Đóng gói & Demo | Laptop cá nhân và thiết bị trình chiếu sẵn có | GitHub, trình duyệt, PDF/slide | `0 VNĐ` |

### 6.2. Dự toán chi phí quy đổi giả định

*(Đơn giá nhân công `50.000 VNĐ/giờ` chỉ là giả định phục vụ bài tập; không phải tiền lương hoặc khoản nhóm phải chi.)*

| Khoản mục | Khối lượng | Đơn giá giả định | Thành tiền |
| :--- | :---: | :---: | :---: |
| Nhân công cơ sở (`Baseline Effort`) | `250.00` giờ | `50.000 VNĐ/giờ` | `12.500.000 VNĐ` |
| Hạ tầng, API, tên miền | Dùng môi trường local/công cụ miễn phí | — | `0 VNĐ` |
| Nhân công dự phòng (`15%`) | `37.50` giờ | `50.000 VNĐ/giờ` | `1.875.000 VNĐ` |
| **Tổng dự toán quy đổi gồm dự phòng** | **`287.50` giờ** | — | **`14.375.000 VNĐ`** |

---

## 7. Phân công biên soạn & rà soát

- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`).
- **Người cùng rà soát ước lượng `O`, `M`, `P` và thống kê:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Thành Long.
