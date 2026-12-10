# 02. Bảng ước lượng nguồn lực PERT theo WBS Cấp 3 & Dự toán

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`)

> **Cơ sở lập kế hoạch:** Ước lượng dưới đây là person-hours (giờ công người), dựa trên phạm vi và đầu ra mô tả trong WBS. `E` mỗi dòng là tổng effort của gói việc, bao gồm cả phần thực hiện và rà soát/hỗ trợ; bảng phân bổ từng thành viên trước/sau cân bằng nằm ở Mục 4.2 trong `03_danh_gia_va_can_bang_nguon_luc.md`. Đây là baseline sơ bộ để nhóm rà soát, không phải số giờ đã chấm công. Các giá trị PERT được lập đối xứng quanh M để E = M; nhóm cần điều chỉnh O/M/P nếu có thông tin thực tế khác.

---

## 1. Công thức ước lượng PERT 3 điểm (Bottom-Up)

- `O` (*Optimistic*): Giờ công trong điều kiện thuận lợi nhất.
- `M` (*Most Likely*): Giờ công khả dĩ nhất trong điều kiện thực tế.
- `P` (*Pessimistic*): Giờ công khi gặp trở ngại/rủi ro.
- **Ràng buộc:** `O <= M <= P`
- **Công thức:**
  - Giờ công kỳ vọng: `E = (O + 4*M + P) / 6`
  - Độ lệch chuẩn: `sigma = (P - O) / 6`
- **Mức cảnh báo dùng trong bảng:** Thấp nếu `sigma <= 1` giờ; Trung bình nếu `1 < sigma <= 2`; Cao nếu `sigma > 2`.

## 2. Bảng ước lượng PERT cho WBS Cấp 3 và công việc hỗ trợ

*(Đơn vị: `person-hours` — tổng giờ công của các thành viên tham gia; `R` là người chịu trách nhiệm chính. Mức cảnh báo phản ánh độ bất định của ước lượng, không phải mức độ ưu tiên.)*

| Mã WBS | Gói công việc (khớp WBS/GitHub Issue) | Phụ trách (`R`) | `O` | `M` | `P` | `E` | `sigma` | Cảnh báo | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :---: | :--- |
| **1.1.1** | Xác định bài toán và stakeholders | Nguyễn Hải Yến | 6 | 8 | 10 | 8 | 0.67 | Thấp | Một bản tổng quan, mục tiêu SMART và danh sách stakeholders. |
| **1.1.2** | Thu thập yêu cầu nghiệp vụ | Nguyễn Thùy Dương & Nguyễn Văn Đạt | 7 | 10 | 13 | 10 | 1.00 | Thấp | Khảo sát/tổng hợp yêu cầu; nhóm FR/NFR, ưu tiên MoSCoW và quy tắc cảnh báo. |
| **1.1.3** | Xác định phạm vi và tiêu chí nghiệm thu | Nguyễn Thùy Dương | 6 | 8 | 10 | 8 | 0.67 | Thấp | Chốt Scope Baseline, In/Out-of-Scope và tiêu chí nghiệm thu D01–D06. |
| **1.2.1** | Thiết kế quy trình và use case | Nguyễn Thùy Dương & Nguyễn Văn Đạt | 7 | 10 | 13 | 10 | 1.00 | Thấp | Use case và luồng ghi nhận giao dịch, ngân sách, cảnh báo. |
| **1.2.2** | Thiết kế kiến trúc và cơ sở dữ liệu | Nguyễn Văn Đạt | 12 | 16 | 20 | 16 | 1.33 | Trung bình | Sơ đồ kiến trúc, ERD các thực thể cốt lõi và API contract. |
| **1.2.3** | Thiết kế giao diện prototype | Nguyễn Văn Đạt | 5 | 8 | 11 | 8 | 1.00 | Thấp | Wireframe/prototype cho đăng nhập, thu chi, ngân sách, Dashboard và cảnh báo. |
| **1.3.1** | Xây dựng backend và API | Nguyễn Văn Đạt | 28 | 38 | 48 | 38 | 3.33 | Cao | Backend demo, CRUD nghiệp vụ trong phạm vi, xác thực demo và kết nối cơ sở dữ liệu. |
| **1.3.2** | Xây dựng frontend | Nguyễn Thành Long | 19 | 25 | 31 | 25 | 2.00 | Trung bình | Các màn hình chính, biểu mẫu thu chi, bộ lọc và Dashboard responsive cơ bản. |
| **1.3.3** | Tích hợp dữ liệu và cảnh báo ngân sách | Nguyễn Văn Đạt & Nguyễn Thành Long | 9 | 13 | 17 | 13 | 1.33 | Trung bình | Tích hợp FE/BE/DB; kiểm tra tính tổng chi, tỷ lệ sử dụng và trạng thái cảnh báo. |
| **1.4.1** | Viết kịch bản kiểm thử | Nguyễn Thành Long | 6 | 8 | 10 | 8 | 0.67 | Thấp | Test case cho CRUD, ngân sách, dữ liệu biên và các trạng thái cảnh báo. |
| **1.4.2** | Kiểm thử chức năng và giao diện | Nguyễn Thành Long | 8 | 12 | 16 | 12 | 1.33 | Trung bình | Chạy luồng chính trên trình duyệt máy tính/di động; ghi kết quả và defect. |
| **1.4.3** | Sửa lỗi và thu thập phản hồi | Nguyễn Văn Đạt & Nguyễn Thành Long | 7 | 12 | 17 | 12 | 1.67 | Trung bình | Ước lượng xử lý lỗi ưu tiên cao và chỉnh sửa nhỏ sau kiểm thử nội bộ. |
| **1.5.1** | Viết tài liệu hướng dẫn | Nguyễn Thành Long | 4 | 6 | 8 | 6 | 0.67 | Thấp | README hướng dẫn cài đặt/chạy, dữ liệu mẫu và thao tác chức năng chính. |
| **1.5.2** | Chuẩn bị báo cáo và slide | Nguyễn Thành Long | 4 | 6 | 8 | 6 | 0.67 | Thấp | Tổng hợp báo cáo và slide từ tài liệu, thiết kế và kết quả kiểm thử hiện có. |
| **1.5.3** | Tổng hợp hồ sơ và demo cuối | Nguyễn Hải Yến | 6 | 8 | 10 | 8 | 0.67 | Thấp | Rà soát hồ sơ, đồng bộ phiên bản và tổng duyệt demo. |
| **Ẩn-01** | Họp nhóm định kỳ và đồng bộ GitHub Projects | Cả nhóm (PM chủ trì) | 20 | 24 | 28 | 24 | 1.33 | Trung bình | 6 buổi × 1 giờ × 4 người = 24 person-hours. |
| **Ẩn-02** | Chuẩn bị và làm sạch dữ liệu mẫu (`seed data`) | Nguyễn Thùy Dương & Nguyễn Thành Long | 5 | 8 | 11 | 8 | 1.00 | Thấp | Tạo khoảng 50 giao dịch giả lập, danh mục và ngân sách để kiểm thử các ngưỡng. |

Không đưa các hạng mục ngoài phạm vi như AI/OCR, liên kết ngân hàng thật hoặc Cloud production vào ước lượng.

## 3. Tổng hợp Bottom-Up theo Milestone và quỹ dự phòng

| Giai đoạn (WBS Cấp 2) | Tổng giờ kỳ vọng (`E`) | Tỷ trọng |
| :--- | :---: | :---: |
| `1.1` Khởi tạo và phân tích | 26 | 11.82% |
| `1.2` Thiết kế | 34 | 15.45% |
| `1.3` Phát triển | 76 | 34.55% |
| `1.4` Kiểm thử và đánh giá | 32 | 14.54% |
| `1.5` Đóng gói và bàn giao | 20 | 9.09% |
| Công việc hỗ trợ (`Ẩn-01`, `Ẩn-02`) | 32 | 14.55% |
| **Tổng nỗ lực cơ sở (`Baseline Effort`)** | **220** | **100.00%** |
| **Quỹ dự phòng rủi ro (15% Baseline)** | **33** | — |
| **Tổng nỗ lực dự kiến gồm dự phòng** | **253** | — |

Phân bổ nhu cầu giờ công theo thành viên trong phương án trước/sau cân bằng được trình bày tại `03_danh_gia_va_can_bang_nguon_luc.md`. Tổng nhu cầu trước và sau cân bằng đều bằng Baseline 220 giờ; 33 giờ dự phòng là quỹ cấp dự án, không cộng vào tải giao việc cơ sở của từng thành viên.

## 4. Ước lượng tài nguyên phi nhân sự và dự toán chi phí giả định

### 4.1. Tài nguyên phi nhân sự theo giai đoạn

| Nhóm giai đoạn | Thiết bị / Compute cần dùng | Phần mềm / Dữ liệu | Chi phí trực tiếp dự kiến |
| :--- | :--- | :--- | :---: |
| `1.1`–`1.2` Phân tích & Thiết kế | Laptop cá nhân; không cần GPU rời | VS Code, Draw.io/Mermaid, GitHub | 0 VNĐ |
| `1.3`–`1.4` Phát triển & Kiểm thử | Laptop cá nhân chạy local server/database | Stack open-source, trình duyệt, seed data giả lập | 0 VNĐ |
| `1.5` Đóng gói & Demo | Laptop cá nhân và thiết bị trình chiếu sẵn có | GitHub, trình duyệt, PDF/slide | 0 VNĐ |

### 4.2. Dự toán chi phí quy đổi giả định

*(Đơn giá nhân công 50.000 VNĐ/giờ chỉ là giả định phục vụ bài tập; không phải tiền lương hoặc khoản nhóm phải chi.)*

| Khoản mục | Khối lượng | Đơn giá giả định | Thành tiền |
| :--- | :---: | :---: | :---: |
| Nhân công cơ sở (`Baseline Effort`) | 220 giờ | 50.000 VNĐ/giờ | 11.000.000 VNĐ |
| Hạ tầng, API, tên miền | Dùng môi trường local/công cụ miễn phí | — | 0 VNĐ |
| Nhân công dự phòng (15%) | 33 giờ | 50.000 VNĐ/giờ | 1.650.000 VNĐ |
| **Tổng dự toán quy đổi gồm dự phòng** | **253 giờ** | — | **12.650.000 VNĐ** |

---

## 5. Phân công biên soạn & rà soát

- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`).
- **Người cùng rà soát ước lượng `O`, `M`, `P`:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Thành Long.
