# 02. Bảng ước lượng nguồn lực PERT theo WBS Cấp 3 & Dự toán

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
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
| **1.1.2** | Thu thập yêu cầu nghiệp vụ | Nguyễn Thùy Dương & Nguyễn Văn Đạt | 7 | 10 | 13 | 10 | 1.00 | Thấp | Khảo sát/tổng hợp yêu cầu; nhóm FR/NFR, ưu tiên MoSCoW và quy tắc cảnh báo/dự đoán. |
| **1.1.3** | Xác định phạm vi và tiêu chí nghiệm thu | Nguyễn Thùy Dương | 6 | 8 | 10 | 8 | 0.67 | Thấp | Chốt Scope Baseline, In/Out-of-Scope và tiêu chí nghiệm thu D01–D07. |
| **1.1.4** | Xác định dữ liệu và phương pháp đánh giá | Nguyễn Thùy Dương & Nguyễn Văn Đạt | 3 | 5 | 7 | 5 | 0.67 | Thấp | Chốt tổng chi theo tháng, cửa sổ dự đoán 3 tháng, tập kiểm thử cuối kỳ và công thức MAE/RMSE. |
| **1.2.1** | Thiết kế quy trình và use case | Nguyễn Thùy Dương & Nguyễn Văn Đạt | 7 | 10 | 13 | 10 | 1.00 | Thấp | Use case và luồng ghi nhận giao dịch, ngân sách, cảnh báo. |
| **1.2.2** | Thiết kế kiến trúc và cơ sở dữ liệu | Nguyễn Văn Đạt | 12 | 16 | 20 | 16 | 1.33 | Trung bình | Sơ đồ kiến trúc, ERD các thực thể cốt lõi và API contract. |
| **1.2.3** | Thiết kế giao diện prototype | Nguyễn Văn Đạt | 5 | 8 | 11 | 8 | 1.00 | Thấp | Wireframe/prototype cho đăng nhập, thu chi, ngân sách, Dashboard, cảnh báo và dự đoán. |
| **1.2.4** | Thiết kế luồng dự đoán chi tiêu | Nguyễn Văn Đạt & Nguyễn Thành Long | 3 | 5 | 7 | 5 | 0.67 | Thấp | Đặc tả hai phương pháp, điều kiện đủ dữ liệu, API và hiển thị dự đoán. |
| **1.3.1** | Xây dựng backend và API | Nguyễn Văn Đạt | 28 | 38 | 48 | 38 | 3.33 | Cao | Backend demo, CRUD nghiệp vụ trong phạm vi, xác thực demo và kết nối cơ sở dữ liệu. |
| **1.3.2** | Xây dựng frontend | Nguyễn Thành Long | 19 | 25 | 31 | 25 | 2.00 | Trung bình | Các màn hình chính, biểu mẫu thu chi, bộ lọc và Dashboard responsive cơ bản. |
| **1.3.3** | Tích hợp dữ liệu và cảnh báo ngân sách | Nguyễn Văn Đạt & Nguyễn Thành Long | 9 | 13 | 17 | 13 | 1.33 | Trung bình | Tích hợp FE/BE/DB; kiểm tra tính tổng chi, tỷ lệ sử dụng và trạng thái cảnh báo. |
| **1.3.4** | Xây dựng và tích hợp phương pháp dự đoán | Nguyễn Văn Đạt & Nguyễn Thành Long | 8 | 12 | 16 | 12 | 1.33 | Trung bình | Tổng hợp chi tiêu theo tháng; lập trình trung bình trượt/trung bình trượt có trọng số và hiển thị kết quả. |
| **1.4.1** | Viết kịch bản kiểm thử | Nguyễn Thành Long | 6 | 8 | 10 | 8 | 0.67 | Thấp | Test case cho CRUD, ngân sách, dữ liệu biên và các trạng thái cảnh báo. |
| **1.4.2** | Kiểm thử chức năng và giao diện | Nguyễn Thành Long | 8 | 12 | 16 | 12 | 1.33 | Trung bình | Chạy luồng chính trên trình duyệt máy tính/di động; ghi kết quả và defect. |
| **1.4.3** | Sửa lỗi và thu thập phản hồi | Nguyễn Văn Đạt & Nguyễn Thành Long | 7 | 12 | 17 | 12 | 1.67 | Trung bình | Ước lượng xử lý lỗi ưu tiên cao và chỉnh sửa nhỏ sau kiểm thử nội bộ. |
| **1.4.4** | Đánh giá độ chính xác dự đoán | Nguyễn Thùy Dương & Nguyễn Thành Long | 5 | 8 | 11 | 8 | 1.00 | Thấp | Chạy hai phương pháp trên cùng 3 tháng kiểm thử; tính MAE/RMSE và ghi nhận giới hạn kết quả. |
| **1.5.1** | Viết tài liệu hướng dẫn | Nguyễn Thành Long | 4 | 6 | 8 | 6 | 0.67 | Thấp | README hướng dẫn cài đặt/chạy, dữ liệu mẫu và thao tác chức năng chính. |
| **1.5.2** | Chuẩn bị báo cáo và slide | Nguyễn Thành Long | 4 | 6 | 8 | 6 | 0.67 | Thấp | Tổng hợp báo cáo và slide từ tài liệu, thiết kế và kết quả kiểm thử hiện có. |
| **1.5.3** | Tổng hợp hồ sơ và demo cuối | Nguyễn Hải Yến | 6 | 8 | 10 | 8 | 0.67 | Thấp | Rà soát hồ sơ, đồng bộ phiên bản và tổng duyệt demo. |
| **Ẩn-01** | Họp nhóm định kỳ và đồng bộ GitHub Projects | Cả nhóm (PM chủ trì) | 20 | 24 | 28 | 24 | 1.33 | Trung bình | 6 buổi × 1 giờ × 4 người = 24 person-hours. |
| **Ẩn-02** | Chuẩn bị và làm sạch dữ liệu mẫu (`seed data`) | Nguyễn Thùy Dương & Nguyễn Thành Long | 5 | 8 | 11 | 8 | 1.00 | Thấp | Tạo dữ liệu giả lập tối thiểu 12 tháng liên tiếp, gồm giao dịch, danh mục và ngân sách; không dùng dữ liệu tài chính thật. |

Không đưa các hạng mục ngoài phạm vi như mô hình AI/ML phức tạp, OCR, liên kết ngân hàng thật hoặc Cloud production vào ước lượng. Hai phương pháp dự đoán thống kê đơn giản và đánh giá MAE/RMSE thuộc baseline.

## 3. Tổng hợp Bottom-Up theo Milestone và quỹ dự phòng

| Giai đoạn (WBS Cấp 2) | Tổng giờ kỳ vọng (`E`) | Tỷ trọng |
| :--- | :---: | :---: |
| `1.1` Khởi tạo và phân tích | 31 | 12.40% |
| `1.2` Thiết kế | 39 | 15.60% |
| `1.3` Phát triển | 88 | 35.20% |
| `1.4` Kiểm thử và đánh giá | 40 | 16.00% |
| `1.5` Đóng gói và bàn giao | 20 | 8.00% |
| Công việc hỗ trợ (`Ẩn-01`, `Ẩn-02`) | 32 | 12.80% |
| **Tổng nỗ lực cơ sở (`Baseline Effort`)** | **250** | **100.00%** |
| **Quỹ dự phòng rủi ro (15% Baseline)** | **37.5** | — |
| **Tổng nỗ lực dự kiến gồm dự phòng** | **287.5** | — |

Phân bổ nhu cầu giờ công theo thành viên trong phương án trước/sau cân bằng được trình bày tại `03_danh_gia_va_can_bang_nguon_luc.md`. Tổng nhu cầu trước và sau cân bằng đều bằng Baseline 250 giờ; 37.5 giờ dự phòng là quỹ cấp dự án, không cộng vào tải giao việc cơ sở của từng thành viên.

## 4. Ước lượng tài nguyên phi nhân sự và dự toán quy đổi

### 4.1. Tài nguyên phi nhân sự theo giai đoạn

| Nhóm giai đoạn | Thiết bị / Compute cần dùng | Phần mềm / Dữ liệu | Chi phí trực tiếp dự kiến |
| :--- | :--- | :--- | :---: |
| `1.1`–`1.2` Phân tích & Thiết kế | Laptop cá nhân; không cần GPU rời | VS Code, Draw.io/Mermaid, GitHub | 0 VNĐ |
| `1.3`–`1.4` Phát triển & Kiểm thử | Laptop cá nhân chạy local server/SQLite; cloud thử nghiệm không bắt buộc và chỉ dùng gói miễn phí đã xác nhận hạn mức | Stack open-source, trình duyệt, API nội bộ, seed data giả lập; ghi dung lượng dataset sau khi tạo và kiểm tra điều kiện giấy phép nếu dùng nguồn ngoài | 0 VNĐ |
| `1.5` Đóng gói & Demo | Laptop cá nhân và thiết bị trình chiếu sẵn có; không yêu cầu hosting trả phí | GitHub, trình duyệt, PDF/slide | 0 VNĐ |

### 4.2. Giá trị nguồn lực quy đổi và ngân sách tiền mặt

*Đơn giá nhân công 50.000 VNĐ/giờ chỉ là giả định để quy đổi giá trị effort phục vụ bài tập; đây không phải tiền lương hoặc khoản tiền mặt nhóm phải chi. Ngân sách tiền mặt được tổng hợp riêng ở bảng dưới.*

**Giá trị effort quy đổi (không phải ngân sách tiền mặt):**

| Khoản mục | Khối lượng | Đơn giá quy đổi giả định | Giá trị quy đổi |
| :--- | :---: | :---: | :---: |
| Nhân công cơ sở (`Baseline Effort`) | 250 giờ | 50.000 VNĐ/giờ | 12.500.000 VNĐ |
| Nhân công dự phòng (15%) | 37.5 giờ | 50.000 VNĐ/giờ | 1.875.000 VNĐ |
| **Tổng giá trị effort quy đổi** | **287.5 giờ** | — | **14.375.000 VNĐ** |

**Ngân sách tiền mặt dự kiến (đơn vị thống nhất: VNĐ):**

| Khoản mục | Cơ sở dự toán | Dự kiến |
| :--- | :--- | :---: |
| Máy tính, thiết bị và Internet | Dùng thiết bị/kết nối cá nhân sẵn có; chỉ ghi phần chi phí tăng thêm của dự án nếu có | 0 VNĐ |
| Phần mềm, IDE, framework và thư viện | Ưu tiên công cụ miễn phí/mã nguồn mở; chưa dự kiến giấy phép trả phí | 0 VNĐ |
| Cloud thử nghiệm, GPU và lưu trữ | Chạy local; cloud/gói lưu trữ trả phí không bắt buộc | 0 VNĐ |
| API bên thứ ba | Không dùng API trả phí trong baseline | 0 VNĐ |
| Dataset, khảo sát và in ấn | Dữ liệu tự tạo, khảo sát trực tuyến; chưa mua dataset ngoài | 0 VNĐ |
| Hosting và tên miền | Không triển khai production/hosting trả phí trong phạm vi | 0 VNĐ |
| **Tổng chi phí tiền mặt cơ sở** | **Baseline local, công cụ miễn phí và dữ liệu tự tạo** | **0 VNĐ** |
| **Dự phòng ngân sách (15%)** | **15% × tổng chi phí tiền mặt cơ sở** | **0 VNĐ** |
| **Tổng ngân sách tiền mặt gồm dự phòng** | **Tổng cơ sở + dự phòng; cập nhật nếu có phát sinh** | **0 VNĐ** |

---

## 5. Phân công biên soạn & rà soát

- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755`).
- **Người cùng rà soát ước lượng `O`, `M`, `P`:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Thành Long.
