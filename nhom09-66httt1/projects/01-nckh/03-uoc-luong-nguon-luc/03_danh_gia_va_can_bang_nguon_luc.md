# 03. Đánh giá và cân bằng nguồn lực (Resource Assessment & Leveling)

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`)

> **Cơ sở tính:** Phân bổ dưới đây là person-hours trong tổng `E = 250` giờ của bảng PERT, không phải giờ lịch. Quỹ khả dụng giả định là 72 giờ/người theo thống nhất của nhóm. Phân bổ trước cân bằng giao toàn bộ giờ cho người `R` (các gói có hai `R` chia đều, chênh lệch làm tròn ghi ở bảng); sau cân bằng tính thêm giờ rà soát/điều phối của PM, rà nghiệp vụ của BA và hỗ trợ tích hợp. Đây là phương án đề xuất để nhóm duyệt, không phải chấm công thực tế.

---

## 1. Đánh giá cân bằng tải nhân lực (Capacity vs. Demand) — Trước điều chỉnh

Công thức:
`Utilization (%) = (Tổng giờ ước lượng E được giao / Available Hours) × 100%`

Trước điều chỉnh, giờ của mỗi gói được tính cho người chịu trách nhiệm `R`; gói có hai `R` được chia đều, Ẩn-01 chia đều cho bốn thành viên, Ẩn-02 chia đều cho Dương và Long.

| Thành viên | Quỹ giờ khả dụng | Nhu cầu trước cân bằng | Utilization | Trạng thái |
| :--- | :---: | :---: | :---: | :--- |
| Nguyễn Hải Yến (PM) | 72 | 22 | 30.6% | Dư tải |
| Nguyễn Thùy Dương (BA) | 72 | 36 | 50.0% | Dư tải |
| Nguyễn Văn Đạt (Tech Lead) | 72 | 103 | 143.1% | Quá tải |
| Nguyễn Thành Long (Dev/QA) | 72 | 89 | 123.6% | Quá tải |

- **Tổng nhu cầu cơ sở:** 250 giờ công, khớp tổng `E` ở bảng PERT.
- **Chênh lệch Utilization (Max − Min) trước điều chỉnh:** 112.5 điểm phần trăm.
- **Điểm quá tải:** Đạt vượt quỹ 31 giờ; Long vượt quỹ 17 giờ. Yến và Dương còn năng lực, nên có thể nhận phần rà soát/điều phối và nghiệp vụ phù hợp chuyên môn.

---

## 2. Đánh giá khoảng trống kỹ năng (Skill Gap) & Điểm nghẽn đơn điểm (SPOF)

### 2.1. Các Skill Gap cần lưu ý

Mức hiện tại dưới đây là **giả định sơ bộ theo vai trò**, cần được từng thành viên tự đánh giá/xác nhận theo thang kỹ năng tại tài liệu `01_co_cau_va_nang_luc_nguon_luc.md`.

| Gói WBS | Kỹ năng yêu cầu | Người phụ trách | Mức hiện tại / Yêu cầu | Biện pháp khắc phục |
| :--- | :--- | :--- | :---: | :--- |
| `1.3.1` | Backend, REST API và kết nối cơ sở dữ liệu | Nguyễn Văn Đạt | 3/5 / 4/5 *(tạm tính)* | Chốt API contract và sơ đồ dữ liệu trước khi code; Long rà soát test API, Đạt hướng dẫn cách chạy/debug để có người hỗ trợ khi cần. |
| `1.3.2` | Frontend responsive, biểu mẫu và Dashboard | Nguyễn Thành Long | 3/5 / 4/5 *(tạm tính)* | Chia giao diện thành các màn hình nhỏ, làm prototype sớm; Đạt hỗ trợ rà soát tích hợp API, Dương rà soát luồng nghiệp vụ. |
| `1.3.3` | Tích hợp dữ liệu và logic cảnh báo ngân sách | Đạt & Long | 3/5 / 4/5 *(tạm tính)* | Thống nhất ví dụ dữ liệu và ngưỡng cảnh báo; cùng viết test cho trường hợp dưới ngưỡng, đạt ngưỡng và vượt ngân sách. |
| `1.3.4`, `1.4.4` | Dự đoán chuỗi thời gian cơ bản, MAE/RMSE và kiểm thử theo thời gian | Đạt, Dương & Long | 2–3/5 / 4/5 *(tạm tính)* | Ghép cặp chốt công thức và bộ dữ liệu; BA rà soát cách chia tập, Long kiểm thử kết quả hiển thị, Tech Lead rà soát phép tính và tích hợp. |
| `1.4.2` | Kiểm thử chức năng, giao diện và ghi nhận lỗi | Nguyễn Thành Long | 3/5 / 4/5 *(tạm tính)* | Dương rà soát test theo yêu cầu nghiệp vụ; Yến hỗ trợ theo dõi lỗi, mức độ ưu tiên và quyết định phạm vi xử lý. |

### 2.2. Single Point of Failure (Điểm nghẽn đơn điểm)

| Gói WBS trọng yếu | Thành viên nắm chính | Rủi ro nếu thành viên bận/ốm | Phương án dự phòng (`Backup`) |
| :--- | :--- | :--- | :--- |
| `1.3.1` Backend & API | Nguyễn Văn Đạt | Backend hoặc hợp đồng API chậm, ảnh hưởng tích hợp và kiểm thử | Đạt cập nhật README/API contract và hướng dẫn chạy local; Long có thể hỗ trợ kiểm tra API theo tài liệu, Dương rà soát tính đúng nghiệp vụ. |
| `1.3.2` Frontend Web | Nguyễn Thành Long | Giao diện demo hoặc luồng thao tác chính bị chậm | Long chia nhỏ giao diện, push thường xuyên; Đạt hỗ trợ kết nối API, Yến/Dương có thể rà soát nội dung và luồng sử dụng. |
| `1.3.3` Tích hợp và cảnh báo | Đạt & Long | Lỗi ghép frontend/backend hoặc tính sai trạng thái ngân sách | Dùng API contract, seed data và test case chung; nếu một người vắng, người còn lại có thể tiếp tục theo checklist tích hợp. |
| `1.3.4` Dự đoán chi tiêu | Nguyễn Văn Đạt & Nguyễn Thành Long | Sai công thức, thiếu dữ liệu lịch sử hoặc không tích hợp được kết quả lên web | Ghi rõ công thức/cửa sổ 3 tháng, có test dữ liệu cố định và hướng dẫn chạy; BA rà soát dữ liệu và phương pháp. |

---

## 3. Đánh giá tính khả thi hạ tầng, dữ liệu và ngân sách

- **Dữ liệu (`Seed Data`):** Khả thi nếu nhóm tự tạo dữ liệu giả lập tối thiểu 12 tháng liên tiếp cùng danh mục, ngân sách và tài khoản demo. Không dùng dữ liệu tài chính thật; 3 tháng cuối được giữ làm tập kiểm thử theo thời gian để hai phương pháp có thể so sánh trên cùng dữ liệu.
- **Phần cứng & Hạ tầng:** Phạm vi prototype web chạy local không yêu cầu GPU hoặc máy chủ chuyên dụng. Bốn máy cá nhân dự kiến đáp ứng nếu cài được runtime, cơ sở dữ liệu và trình duyệt cần thiết; nhóm nên kiểm tra khả năng chạy ứng dụng trên ít nhất hai máy trước buổi demo. Nếu máy thành viên không đáp ứng, ưu tiên SQLite và chạy demo trên máy phù hợp nhất của nhóm; không phụ thuộc dịch vụ Cloud trả phí.
- **Ngân sách:** Dự kiến dùng GitHub, VS Code và công cụ open-source/local. Chi phí trực tiếp dự kiến là `0 VNĐ`, không bao gồm chi phí cơ hội hoặc chi phí nhân công quy đổi giả định.

---

## 4. Phương án tối ưu nguồn lực & Bảng so sánh Trước – Sau điều chỉnh

### 4.1. Biện pháp điều chỉnh đề xuất

- **Resource Smoothing / Chia sẻ khối lượng:** Giữ người `R` làm đầu mối và chịu trách nhiệm đầu ra; phân bổ một phần giờ trong chính `E` của gói cho công việc PM rà soát/điều phối, BA rà yêu cầu/tiêu chí và thành viên hỗ trợ tích hợp/kiểm thử. Cụ thể, ở `1.3.1`, Yến dành 7 giờ điều phối/rà soát, Dương 8 giờ rà ánh xạ yêu cầu–API, Đạt 17 giờ triển khai backend và Long 6 giờ hỗ trợ kiểm tra tích hợp; các giờ này nằm trong `E = 38`, không làm tăng tổng effort. Ở các WBS khác, phân công hỗ trợ được liệt kê trong ma trận dưới đây. Nếu nhóm thay đổi người trực tiếp chịu trách nhiệm đầu ra (`R`), cập nhật RACI/WBS tương ứng.
- **Resource Leveling / Sắp xếp lịch:** Thực hiện theo phụ thuộc công việc: phân tích → thiết kế → phát triển → kiểm thử → bàn giao. Chuẩn bị test case và dữ liệu mẫu song song với giai đoạn phát triển; chỉ giãn các việc không nằm trên chuỗi phụ thuộc chính khi lịch thành viên bị trùng. Chưa ghi ngày cụ thể vì nhóm chưa cung cấp lịch học, ngày bắt đầu và hạn nộp đã xác nhận.
- **Nguyên tắc cập nhật:** Nếu thay đổi người `R` trong RACI, nhóm cần thống nhất và cập nhật RACI/WBS cùng Project; việc hỗ trợ hoặc rà soát không tự động thay thế người chịu trách nhiệm chính.

### 4.2. Phân bổ effort theo WBS trước và sau cân bằng

Mỗi ô là person-hours của thành viên đóng góp cho gói việc. Tổng bốn cột thành viên ở mỗi dòng phải bằng `E` của gói trong `02_bang_uoc_luong_pert_wbs.md`. Phân bổ sau cân bằng là đề xuất: PM/BA đóng góp giờ rà soát, điều phối và làm rõ nghiệp vụ trong effort của gói (không phải giờ làm thêm ngoài `E`); người `R` vẫn giữ vai trò đầu mối và chịu trách nhiệm đầu ra. Đạt tập trung phần kiến trúc/backend; Long tập trung frontend/kiểm thử/tài liệu.

| WBS | `E` | Trước: Yến | Trước: Dương | Trước: Đạt | Trước: Long | Sau: Yến | Sau: Dương | Sau: Đạt | Sau: Long |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `1.1.1` | 8 | 8 | 0 | 0 | 0 | 8 | 0 | 0 | 0 |
| `1.1.2` | 10 | 0 | 6 | 4 | 0 | 0 | 6 | 4 | 0 |
| `1.1.3` | 8 | 0 | 8 | 0 | 0 | 0 | 8 | 0 | 0 |
| `1.1.4` | 5 | 0 | 3 | 2 | 0 | 0 | 5 | 0 | 0 |
| `1.2.1` | 10 | 0 | 5 | 5 | 0 | 0 | 10 | 0 | 0 |
| `1.2.2` | 16 | 0 | 0 | 16 | 0 | 0 | 0 | 16 | 0 |
| `1.2.3` | 8 | 0 | 0 | 8 | 0 | 8 | 0 | 0 | 0 |
| `1.2.4` | 5 | 0 | 0 | 5 | 0 | 0 | 5 | 0 | 0 |
| `1.3.1` | 38 | 0 | 0 | 38 | 0 | 0 | 0 | 38 | 0 |
| `1.3.2` | 25 | 0 | 0 | 0 | 25 | 0 | 0 | 0 | 25 |
| `1.3.3` | 13 | 0 | 0 | 7 | 6 | 0 | 0 | 0 | 13 |
| `1.3.4` | 12 | 0 | 0 | 6 | 6 | 0 | 0 | 0 | 12 |
| `1.4.1` | 8 | 0 | 0 | 0 | 8 | 0 | 8 | 0 | 0 |
| `1.4.2` | 12 | 0 | 0 | 0 | 12 | 12 | 0 | 0 | 0 |
| `1.4.3` | 12 | 0 | 0 | 6 | 6 | 0 | 0 | 6 | 6 |
| `1.4.4` | 8 | 0 | 4 | 0 | 4 | 0 | 8 | 0 | 0 |
| `1.5.1` | 6 | 0 | 0 | 0 | 6 | 6 | 0 | 0 | 0 |
| `1.5.2` | 6 | 0 | 0 | 0 | 6 | 6 | 0 | 0 | 0 |
| `1.5.3` | 8 | 8 | 0 | 0 | 0 | 8 | 0 | 0 | 0 |
| `Ẩn-01` | 24 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |
| `Ẩn-02` | 8 | 0 | 4 | 0 | 4 | 4 | 4 | 0 | 0 |
| **Tổng nhu cầu** | **250** | **22** | **36** | **103** | **89** | **58** | **60** | **70** | **62** |

*(Lưu ý: Tại `1.1.2` trên GitHub đang gán đồng thời `thuyduong63` và `Dat3746`, để phản ánh đúng tổng giờ không vượt quỹ của Đạt, sau cân bằng chia phần việc chính `6h` cho Dương và `4h` cho Đạt; hoặc nếu giao hẳn `10h` cho Dương thì Đạt giảm xuống `66h` và Dương thành `64h`.)*

### 4.3. So sánh mức sử dụng trước và sau cân bằng

| Thành viên | Quỹ giờ khả dụng | Trước: giờ / Utilization | Sau: giờ / Utilization | Trạng thái sau |
| :--- | :---: | :---: | :---: | :--- |
| Nguyễn Hải Yến (PM) | 72 | 22 / 30.6% | 58 / 80.6% | Tối ưu (`60%–85%`) |
| Nguyễn Thùy Dương (BA) | 72 | 36 / 50.0% | 60 / 83.3% | Tối ưu (`60%–85%`) |
| Nguyễn Văn Đạt (Tech Lead) | 72 | 103 / 143.1% | 70 / 97.2% | Cận biên (`86%–100%`) |
| Nguyễn Thành Long (Dev/QA) | 72 | 89 / 123.6% | 62 / 86.1% | Cận biên (`86%–100%`) |

- **Tổng nhu cầu sau cân bằng:** 250 giờ công, bằng Baseline PERT; không cộng trùng effort; khớp hoàn toàn với `Assignees` mới trên GitHub Projects (`48 / 54 / 60 / 56` giờ cho 19 WBS + `32` giờ công việc hỗ trợ `Ẩn-01`, `Ẩn-02`).
- **Chênh lệch Utilization sau cân bằng:** `97.2% - 80.6% = 16.6` điểm phần trăm, đạt mục tiêu `<= 20%`.
- **Kết luận:** Sau cân bằng theo Assignee mới trên GitHub, không còn thành viên nào bị quá tải (`> 100%`). Hai thành viên kỹ thuật (Đạt `97.2%`, Long `86.1%`) ở mức **Cận biên (`High Risk`)** nên không giao thêm việc phát sinh và cần theo dõi sát tiến độ ở giai đoạn `1.3 Phát triển`.

---

## 5. Phân công biên soạn & rà soát

- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`).
- **Người rà soát & xác nhận số liệu:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Văn Đạt.
