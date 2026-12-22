# 03. Đánh giá và cân bằng nguồn lực (Resource Assessment & Leveling)

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`)

> **Cơ sở tính:** Phân bổ dưới đây là person-hours trong tổng `E = 250` giờ của bảng PERT, không phải giờ lịch. Quỹ khả dụng giả định là 72 giờ/người theo thống nhất của nhóm. Phân bổ trước cân bằng giao toàn bộ giờ cho người `R` (các gói có hai `R` chia đều, chênh lệch làm tròn ghi ở bảng); sau cân bằng phản ánh phương án điều chuyển `Assignees` đã cập nhật trên GitHub Projects (Task 02) để loại bỏ quá tải mà không làm tăng tổng `E = 250` giờ. Đây là kế hoạch phân bổ để nhóm theo dõi và cập nhật khi có lịch thực tế, không phải chấm công.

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

Để tránh nhầm lẫn hai loại rủi ro nhân sự trong quản lý dự án, nhóm phân biệt rõ:

- **Skill Gap (Khoảng trống kỹ năng):** Mức kỹ năng hiện tại của người phụ trách **thấp hơn** mức kỹ năng gói công việc WBS yêu cầu.
- **SPOF (Single Point of Failure — Điểm nghẽn đơn điểm):** Gói công việc quan trọng **chỉ có 1 người làm được hoặc nắm chính**, chưa có người dự phòng (`Backup`).

### 2.1. Các Skill Gap cần lưu ý

Mức hiện tại dưới đây đối chiếu theo bảng kỹ năng ban đầu (`*` tạm tính) trong `01_co_cau_va_nang_luc_nguon_luc.md`; mỗi thành viên cần tự xác nhận điểm thực tế trước khi chốt baseline.

| Gói WBS | Kỹ năng yêu cầu | Người phụ trách (sau cân bằng) | Mức hiện tại / Yêu cầu | Biện pháp xử lý (theo 5 nhóm biện pháp) |
| :--- | :--- | :--- | :---: | :--- |
| `1.3.1` | Backend, REST API và kết nối cơ sở dữ liệu | Nguyễn Văn Đạt | 3/5 / 4/5 *(tạm tính)* | **Ghép cặp & Đào tạo ngắn:** Chốt API contract và ERD trước khi code; tổ chức buổi rà API nội bộ cùng Long. **Cộng giờ PERT:** `P = 48h` (`σ = 3.33h`). **Backup:** Long kiểm thử API theo tài liệu. |
| `1.3.2` | Frontend responsive, biểu mẫu và Dashboard | Nguyễn Thành Long | 3/5 / 4/5 *(tạm tính)* | **Ghép cặp & Cộng giờ PERT:** Chia nhỏ 6 màn hình, làm prototype sớm; Đạt hỗ trợ rà tích hợp API, Dương rà luồng nghiệp vụ; `P = 31h` (`σ = 2.00h`). |
| `1.3.3` | Tích hợp dữ liệu và logic cảnh báo ngân sách | Nguyễn Thành Long *(Đạt phối hợp kỹ thuật)* | FE 3/5, BE 2/5 / 4/5 *(tạm tính)* | **Ghép cặp & Đào tạo ngắn:** Thống nhất API contract, ví dụ ngưỡng cảnh báo (an toàn / 80% / vượt 100%) trước khi tích hợp; Đạt hướng dẫn luồng BE. **Cộng giờ PERT:** `P = 17h`. |
| `1.3.4` | Lập trình & tích hợp dự đoán chuỗi thời gian (MA/WMA) | Nguyễn Thành Long *(Đạt & Dương hỗ trợ)* | 2/5 / 4/5 *(tạm tính)* | **Đào tạo ngắn & Ghép cặp:** Chốt công thức MA/WMA `1:2:3` và cửa sổ 3 tháng với Dương (3/5) và Đạt (3/5) trước khi code. **Cộng giờ PERT:** `P = 16h`. |
| `1.4.2` | Kiểm thử chức năng, giao diện và ghi nhận lỗi | Nguyễn Hải Yến *(sau cân bằng; Long hỗ trợ kịch bản test)* | 3/5 / 4/5 *(tạm tính)* | **Điều chuyển phân công & Ghép cặp:** Chuyển đầu mối chạy test từ Long sang Yến (QA 3/5) để giảm tải kỹ thuật; dùng checklist/test case chuẩn do Dương (3/5) lập ở `1.4.1`, Long hỗ trợ tái hiện bug giao diện. |
| `1.4.4` | Đánh giá độ chính xác dự đoán (MAE/RMSE) theo thời gian | Nguyễn Thùy Dương *(sau cân bằng; Long & Đạt hỗ trợ kỹ thuật)* | 3/5 / 4/5 *(tạm tính)* | **Điều chuyển phân công & Đào tạo ngắn:** Chuyển đầu mối đánh giá sang Dương (chuỗi thời gian 3/5) đúng thế mạnh phân tích; thống nhất cách chia tập test 3 tháng cuối và kiểm chứng chéo công thức cùng Đạt (3/5). |

### 2.2. Single Point of Failure (Điểm nghẽn đơn điểm)

Chỉ liệt kê các gói kỹ thuật/trọng yếu **có 1 thành viên nắm chính** sau cân bằng tải trên GitHub Projects:

| Gói WBS trọng yếu | Thành viên nắm chính | Rủi ro nếu thành viên bận/ốm | Người dự phòng (`Backup`) | Phương án đảm bảo khả năng thay thế |
| :--- | :--- | :--- | :--- | :--- |
| `1.2.2` Kiến trúc & CSDL | Nguyễn Văn Đạt | Chậm sơ đồ kiến trúc, ERD 5 bảng và API contract làm tắc `1.3.1` | Nguyễn Thành Long *(CSDL 3/5)* | Đạt chia sẻ sớm bản nháp ERD/API contract trên repo để Long rà soát; nếu Đạt vắng, Long có thể duy trì thảo luận schema cùng Dương. |
| `1.3.1` Backend & API | Nguyễn Văn Đạt | Backend hoặc API chậm, ảnh hưởng tích hợp và kiểm thử | Nguyễn Thành Long *(BE 2/5, CSDL 3/5)* | Đạt cập nhật README/API contract và hướng dẫn chạy local từng module; Long nắm cách chạy/kiểm tra API để tiếp quản kiểm thử cơ bản. |
| `1.3.2` Frontend Web | Nguyễn Thành Long | Giao diện demo hoặc luồng thao tác chính bị chậm | Nguyễn Văn Đạt *(FE 3/5)* | Long chia nhỏ màn hình và push thường xuyên; Đạt có thể tiếp nối kết nối giao diện/API khi cần, Yến/Dương rà nội dung và UX. |
| `1.3.3` Tích hợp & cảnh báo | Nguyễn Thành Long *(sau cân bằng)* | Dễ thành SPOF do giao 1 mình Long trên GitHub; lỗi ghép FE/BE hoặc sai ngưỡng cảnh báo | Nguyễn Văn Đạt *(BE 3/5, FE 3/5)* | Dùng API contract, seed data và checklist tích hợp chung; Đạt rà soát logic tính toán ở BE và sẵn sàng tiếp quản khi Long bận. |
| `1.3.4` Dự đoán chi tiêu | Nguyễn Thành Long *(sau cân bằng)* | Dễ thành SPOF do giao 1 mình Long trên GitHub; sai công thức hoặc thiếu tích hợp UI | Nguyễn Văn Đạt *(kỹ thuật 3/5)* & Nguyễn Thùy Dương *(công thức 3/5)* | Viết tài liệu công thức/cửa sổ 3 tháng và bộ test dữ liệu cố định; Đạt backup phần lập trình, Dương backup kiểm chứng kết quả MA/WMA. |

### 2.3. Tổng hợp áp dụng 5 biện pháp xử lý Skill Gap & SPOF

| STT | Biện pháp | Cách Nhóm 09 áp dụng cụ thể trong dự án |
| :-: | :--- | :--- |
| 1 | **Ghép cặp (Pair Work)** | Đạt (CSDL `4/5`, BE `3/5`) kèm Long (`2/5` BE) khi chốt API và tích hợp `1.3.1`/`1.3.3`; Dương (`3/5`) & Đạt (`3/5`) kèm Long (`2/5`) khi làm thuật toán dự đoán `1.3.4`; Long hỗ trợ Yến chạy lại test ở `1.4.2`. |
| 2 | **Đào tạo ngắn (Upskilling)** | Tổ chức 01–02 buổi trao đổi nội bộ ngắn (1–2 giờ) trước khi vào giai đoạn `1.3` về: API contract, cách chạy SQLite/local server, và công thức MA/WMA – MAE/RMSE trên dữ liệu giả lập. |
| 3 | **Bố trí người dự phòng (Backup)** | Chỉ định rõ 1–2 người Backup cho 5 gói trọng yếu tại Mục 2.2 (Đạt ↔ Long cho nhóm `1.2.2`, `1.3.1`–`1.3.4`; Dương backup nghiệp vụ/công thức cho `1.3.4`). |
| 4 | **Cộng giờ học vào PERT (`M`, `P`)** | Biên độ thời gian tự học, tra cứu tài liệu và sửa lỗi đã được tính vào ước lượng khả dĩ/bi quan trong `02_bang_uoc_luong_pert_wbs.md` (ví dụ `1.3.1`: `M=38h, P=48h`; `1.3.2`: `M=25h, P=31h`; `1.3.3`: `M=13h, P=17h`; `1.3.4`: `M=12h, P=16h`). |
| 5 | **Điều chuyển phân công** | Điều chuyển các gói phù hợp năng lực & còn dư quỹ giờ từ 2 thành viên kỹ thuật sang PM và BA (Mục 4): chuyển `1.2.3`, `1.4.2`, `1.5.1`, `1.5.2` sang Yến; chuyển `1.1.4`, `1.2.1`, `1.2.4`, `1.4.1`, `1.4.4` sang Dương. |

---

## 3. Đánh giá tính khả thi hạ tầng, dữ liệu và ngân sách

- **Dữ liệu (`Seed Data`):** Khả thi nếu nhóm tự tạo dữ liệu giả lập tối thiểu 12 tháng liên tiếp cùng danh mục, ngân sách và tài khoản demo. Không dùng dữ liệu tài chính thật; 3 tháng cuối được giữ làm tập kiểm thử theo thời gian để hai phương pháp có thể so sánh trên cùng dữ liệu.
- **Phần cứng & Hạ tầng:** Phạm vi prototype web chạy local không yêu cầu GPU hoặc máy chủ chuyên dụng. Bốn máy cá nhân dự kiến đáp ứng nếu cài được runtime, cơ sở dữ liệu và trình duyệt cần thiết; nhóm nên kiểm tra khả năng chạy ứng dụng trên ít nhất hai máy trước buổi demo. Nếu máy thành viên không đáp ứng, ưu tiên SQLite và chạy demo trên máy phù hợp nhất của nhóm; không phụ thuộc dịch vụ Cloud trả phí.
- **Ngân sách:** Dự kiến dùng GitHub, VS Code và công cụ open-source/local. Chi phí trực tiếp dự kiến là `0 VNĐ`, không bao gồm chi phí cơ hội hoặc chi phí nhân công quy đổi giả định.

---

## 4. Phương án tối ưu nguồn lực & Bảng so sánh Trước – Sau điều chỉnh

### 4.1. Biện pháp điều chỉnh đã áp dụng

- **Resource Leveling / Điều chuyển đầu mối (`Assignee`):** Thay vì dồn quá nhiều gói thiết kế giao diện, kiểm thử và tài liệu vào Đạt/Long, nhóm giữ tổng `E = 250` giờ cố định và điều chuyển đầu mối các gói phù hợp sang hai thành viên còn dư tải trên GitHub Projects (khớp Bảng 4.2):
  - **Nguyễn Hải Yến (PM):** Nhận đầu mối `1.2.3` (wireframe/prototype, `8h`), `1.4.2` (kiểm thử chức năng & giao diện, `12h`), `1.5.1` (tài liệu hướng dẫn, `6h`), `1.5.2` (báo cáo & slide, `6h`) và đồng phụ trách `Ẩn-02` (`4h`).
  - **Nguyễn Thùy Dương (BA):** Nhận đầu mối `1.1.4` (`5h`), `1.2.1` (`10h`), `1.2.4` (`5h`), `1.4.1` (kịch bản kiểm thử, `8h`), `1.4.4` (đánh giá dự đoán MAE/RMSE, `8h`).
  - **Nguyễn Văn Đạt (Tech Lead):** Giải phóng khỏi các gói giao diện/nghiệp vụ lẻ để tập trung vào `1.2.2` (kiến trúc & CSDL, `16h`), `1.3.1` (backend & API, `38h`), phối hợp `1.1.2` (`4h`) và `1.4.3` (`6h`).
  - **Nguyễn Thành Long (Dev/QA):** Giải phóng khỏi kiểm thử chạy tay/tài liệu để tập trung vào `1.3.2` (frontend, `25h`), `1.3.3` (tích hợp & cảnh báo, `13h`), `1.3.4` (dự đoán chi tiêu, `12h`) và phối hợp sửa lỗi `1.4.3` (`6h`).
- **Sắp xếp lịch theo phụ thuộc (`Start Date` → `Target Date`):** Thực hiện theo chuỗi phụ thuộc đã cập nhật trên GitHub Projects từ `05/12/2026` đến `22/01/2027` (`02_bang_anh_xa_wbs_issues.md`): phân tích → thiết kế → phát triển → kiểm thử → bàn giao. Giai đoạn chuẩn bị test case (`1.4.1`) và seed data (`Ẩn-02`) được lên lịch gối đầu/song song với phát triển; nhóm sẽ điều chỉnh giãn nhẹ các việc không nằm trên đường găng nếu trùng lịch thi cá nhân.
- **Nguyên tắc kiểm soát đồng bộ:** Mọi thay đổi người `R` / `Assignee` cần được nhóm thống nhất và cập nhật đồng bộ giữa RACI, WBS và GitHub Projects; thành viên Backup (Mục 2.2) hỗ trợ rà soát nhưng không làm cộng trùng effort vào `E`.

### 4.2. Phân bổ effort theo WBS trước và sau cân bằng

Mỗi ô là person-hours của thành viên đóng góp cho gói việc. Tổng bốn cột thành viên ở mỗi dòng phải bằng `E` của gói trong `02_bang_uoc_luong_pert_wbs.md`. Cột **Trước** tính theo vai trò `R` trong ma trận RACI ban đầu; cột **Sau** phản ánh phương án cân bằng `Assignees` đã cập nhật trên GitHub Projects (không cộng trùng effort giữa người chính và người hỗ trợ).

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

- **Tổng nhu cầu sau cân bằng:** 250 giờ công, bằng Baseline PERT; không cộng trùng effort; khớp với Bảng 4.2 gồm **`48 / 50 / 64 / 56`** giờ cho 19 gói WBS Cấp 3 (khi tách `1.1.2` là `6h` Dương / `4h` Đạt) cộng **`10 / 10 / 6 / 6`** giờ (`32` giờ công việc hỗ trợ `Ẩn-01`, `Ẩn-02`) = **`58 / 60 / 70 / 62`** giờ. *(Nếu tính trọn `10h` của `1.1.2` cho đầu mối Dương theo `03_phan_cong_va_can_bang_tai.md`, 19 WBS là `48 / 54 / 60 / 56` giờ và tổng gồm `Ẩn` là `58 / 64 / 66 / 62` giờ.)*
- **Chênh lệch Utilization sau cân bằng:** `97.2% - 80.6% = 16.6` điểm phần trăm, đạt mục tiêu `<= 20%`.
- **Kết luận:** Sau cân bằng theo Assignee mới trên GitHub, không còn thành viên nào bị quá tải (`> 100%`). Hai thành viên kỹ thuật (Đạt `97.2%`, Long `86.1%`) ở mức **Cận biên (`High Risk`)** nên không giao thêm việc phát sinh và cần theo dõi sát tiến độ ở giai đoạn `1.3 Phát triển`.

---

## 5. Phân công biên soạn & rà soát

- **Người phụ trách chính:** Nguyễn Thành Long (`2451160807`).
- **Người rà soát & xác nhận số liệu:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Văn Đạt.
