# 01. Cơ cấu và năng lực nguồn lực

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính:** Nguyễn Thùy Dương (`2451160763`)
- **Phạm vi:** Nguồn lực cho prototype web chạy local/máy nội bộ, bao gồm dự đoán bằng trung bình trượt/trung bình trượt có trọng số và đánh giá MAE/RMSE; không bao gồm triển khai production, tích hợp ngân hàng, OCR/AI phức tạp hay cloud trả phí.

> **Cách đọc số liệu:** Vai trò và đầu việc dựa trên danh sách thành viên, WBS, RACI và tuyên bố phạm vi của nhóm. Cấu hình máy, điểm kỹ năng, thời gian 12 tuần × 8 giờ/tuần, stack đề xuất, dữ liệu giả lập tối thiểu 12 tháng và chi phí 0 VNĐ là **giả định lập kế hoạch**, không phải số đo hoặc xác nhận độc lập. Nhóm cần xác nhận các giả định này trước khi dùng làm baseline chính thức.

## 1. Cơ cấu phân rã nguồn lực (RBS)

### 1.1. RBS 1 — Nhân lực (Human Resources)

| Thành viên | MSV | Vai trò | Trách nhiệm và đầu ra chính | Thay thế/phối hợp |
| :--- | :---: | :--- | :--- | :--- |
| Nguyễn Hải Yến | `2451160857` | Nhóm trưởng (PM) | Điều phối nhóm; theo dõi tiến độ, phạm vi và thay đổi; rà soát hồ sơ, thống nhất đầu ra và chuẩn bị demo. | Các thành viên cập nhật trạng thái và ghi lại quyết định để PM có thể bàn giao điều phối khi vắng mặt. |
| Nguyễn Thùy Dương | `2451160763` | Business Analyst (BA) | Thu thập, phân tích yêu cầu; đặc tả nghiệp vụ, Use Case, phạm vi và tiêu chí nghiệm thu; rà soát tính nhất quán tài liệu. | Nguyễn Văn Đạt hỗ trợ phân tích yêu cầu kỹ thuật; PM rà soát phạm vi và tiêu chí. |
| Nguyễn Văn Đạt | `2451160755` | Tech Lead / BA | Thiết kế kiến trúc và CSDL; phụ trách chính Backend/API; phối hợp tích hợp dữ liệu, cảnh báo, sửa lỗi và đánh giá rủi ro kỹ thuật. | Nguyễn Thành Long ghép cặp rà soát API/CSDL và ghi lại hướng dẫn chạy, khởi tạo dữ liệu. |
| Nguyễn Thành Long | `2451160807` | Developer / QA | Phụ trách chính Frontend; viết test case, kiểm thử giao diện/chức năng; phối hợp tích hợp, sửa lỗi, tài liệu hướng dẫn và báo cáo/demo. | Nguyễn Văn Đạt rà soát tích hợp; các thành viên khác được hướng dẫn để chạy lại test case. |

Vai trò và đầu việc chi tiết cần đọc cùng ma trận RACI. Phân công đầu việc không đồng nghĩa với việc các thành viên còn lại không có năng lực hỗ trợ.

### 1.2. RBS 2 — Hạ tầng tính toán và thiết bị (Hardware / Compute)

| Tài nguyên | Nhu cầu lập kế hoạch | Đơn vị theo dõi | Tình trạng và cơ sở |
| :--- | :--- | :--- | :--- |
| Máy phát triển cá nhân | 01 máy/thành viên; CPU x64 tối thiểu 2 nhân, RAM tối thiểu 8 GB, khoảng trống lưu trữ tối thiểu 10 GB. GPU tích hợp đủ cho ứng dụng web. | 4 máy; CPU/RAM; GB trống; giờ sử dụng | Cấu hình tối thiểu dự kiến cho IDE, runtime local và trình duyệt; chưa kiểm kê máy thực tế. Xác nhận từng máy trước khi chốt stack. |
| Môi trường phát triển | Trình duyệt hiện đại, Git, IDE và runtime phù hợp stack được nhóm thống nhất. | 4 môi trường cá nhân | Phiên bản hệ điều hành/runtime hiện có của từng thành viên chưa được ghi nhận. |
| Môi trường chạy thử/demo | Một máy local hoặc máy nội bộ chạy Frontend, Backend/API và cơ sở dữ liệu. | 1 môi trường demo; số giờ chạy thử | Đúng định hướng local/nội bộ trong tuyên bố phạm vi; không yêu cầu server nhiều máy. |
| GPU/Cloud/VPS/hosting | Không yêu cầu GPU, VPS hoặc hosting trả phí; hai phương pháp thống kê baseline chạy bằng CPU local. | 0 giờ GPU; 0 tháng thuê dự kiến | Trung bình trượt và trung bình trượt có trọng số chỉ cần phép tính số học trên dữ liệu theo tháng; mô hình AI/ML phức tạp ngoài baseline. |
| Thiết bị khảo sát/thu thập | Máy tính/điện thoại cá nhân để điền biểu mẫu hoặc phỏng vấn; không cần thiết bị đo chuyên dụng. | Số phản hồi; số buổi khảo sát | Số người tham gia và hình thức khảo sát cần được nhóm ghi lại khi thực hiện. |

**Kiểm tra khả thi:** Cấu hình 2 nhân/8 GB RAM/10 GB trống là ngưỡng lập kế hoạch ban đầu, không phải yêu cầu kiểm chứng của stack cụ thể. Nếu máy thành viên thấp hơn, nhóm thử chạy riêng từng thành phần, giảm dữ liệu mẫu hoặc dùng máy nội bộ khác; không mặc định mua/nâng cấp thiết bị.

### 1.3. RBS 3 — Phần mềm, công cụ, API và dữ liệu

| Hạng mục | Công cụ/nguồn lực | Số lượng hoặc đơn vị | Trạng thái, giới hạn và phương án |
| :--- | :--- | :--- | :--- |
| Quản lý mã nguồn | Git và GitHub | 1 kho nhóm; 4 thành viên | Kho và nhánh nhóm đang được sử dụng. Mỗi thành viên cần dùng tài khoản cá nhân và có quyền phù hợp. |
| Theo dõi công việc | GitHub Projects; có thể dùng Excel/Microsoft Project nếu nhóm thống nhất | 1 project/bảng theo dõi | Cập nhật Estimate và ngày theo kế hoạch Task 02; xác nhận công cụ thực tế của nhóm. |
| Soạn thảo/lập mô hình | VS Code, Draw.io, Mermaid, Excel/Microsoft Project | Tối đa 4 máy cá nhân | Công cụ đề xuất theo nhu cầu; xác nhận công cụ đã cài và phiên bản. Ưu tiên bản miễn phí. |
| Stack ứng dụng (đề xuất) | Frontend HTML/CSS/JavaScript; Backend Node.js/Express; SQLite | 1 stack local | Baseline đề xuất để minh họa, chưa khẳng định đã được nhóm chốt. Nếu đổi stack, cập nhật runtime, yêu cầu phần cứng và chi phí. |
| API bên thứ ba | Không dự kiến dùng API trả phí hoặc API ngân hàng | 0 token trả phí dự kiến | Tránh khóa API/chi phí phát sinh; dùng logic nội bộ của ứng dụng. |
| Dữ liệu demo/kiểm thử | Dữ liệu giả lập do nhóm tự tạo: tài khoản demo, danh mục, giao dịch thu/chi, ngân sách, cảnh báo và chi tiêu theo tháng | Tối thiểu 12 tháng liên tiếp; số giao dịch theo tháng cần đủ để tạo lịch sử chi tiêu | Dùng kiểm tra nghiệp vụ và đánh giá dự đoán; 3 tháng cuối làm tập kiểm thử theo thứ tự thời gian; không chứa dữ liệu tài chính thật hoặc dữ liệu định danh nhạy cảm. |
| Khảo sát yêu cầu | Biểu mẫu hoặc phỏng vấn ngắn với sinh viên | Số phản hồi chưa chốt | Ghi ngày, số mẫu, câu hỏi và kết quả tổng hợp trong hồ sơ yêu cầu; không thu thập số tài khoản, mật khẩu hay sao kê thật. |
| Thư viện/phụ thuộc | Thư viện cần thiết theo stack sau khi thống nhất | Số package chưa xác định | Ưu tiên mã nguồn mở, ghi phiên bản và cách cài đặt trong hướng dẫn; kiểm tra giấy phép và tránh phụ thuộc không cần thiết. |

**Cách chuẩn bị dữ liệu mẫu:** Tạo dữ liệu giả lập gồm tối thiểu 12 tháng liên tiếp, có giao dịch thu/chi bình thường và các trường hợp ngân sách chưa đạt ngưỡng, đạt ngưỡng cảnh báo, vượt ngân sách; bảo đảm có tổng chi theo tháng để chạy hai phương pháp dự đoán và đánh giá trên 3 tháng cuối. Lưu fixture/seed trong repo nếu phù hợp; dữ liệu mẫu không được sao chép từ tài khoản hoặc giao dịch thật của thành viên.

### 1.4. RBS 4 — Ngân sách và quỹ dự phòng (Budget & Contingency)

| Hạng mục | Dự toán ban đầu | Cơ sở tính và cách kiểm soát |
| :--- | :---: | :--- |
| Máy tính, điện thoại và Internet cá nhân | 0 VNĐ chi phí tăng thêm dự kiến | Tạm giả định thành viên dùng thiết bị/kết nối sẵn có; xác nhận nếu có chi phí phát sinh. |
| Phần mềm và công cụ | 0 VNĐ dự kiến | Chỉ chọn công cụ miễn phí/mã nguồn mở hoặc tài khoản sẵn có; xác nhận giấy phép và hạn mức trước khi sử dụng. |
| Cloud, GPU, VPS, hosting, tên miền | 0 VNĐ dự kiến | Phạm vi chạy local/máy nội bộ, không cần dịch vụ trả phí. |
| API bên thứ ba | 0 VNĐ dự kiến | Không dùng API trả phí trong baseline; nếu bổ sung phải nêu hạn mức và phương án thay thế miễn phí. |
| Dữ liệu, khảo sát, in ấn | Chưa xác định; mục tiêu không phát sinh chi phí | Dùng dữ liệu giả lập và khảo sát trực tuyến/trao đổi; ghi nhận riêng nếu in ấn hoặc có khoản chi thực tế. |
| Nhân công quy đổi giả định | Chưa tính thành tiền tại tài liệu này | `Chi phí nhân công = Σ (E theo vai trò × đơn giá giả định/giờ)`. Tổng giờ E và đơn giá giả định được thống nhất/ghi tại bảng PERT, không tính là tiền mặt nhóm phải trả. |
| Quỹ dự phòng rủi ro | Tạm dùng 15% tổng E | `Contingency Reserve = 15% × tổng E`; nằm trong khoảng 10%–20% theo yêu cầu. Tách riêng trong bảng PERT/dự toán, không cộng ẩn vào giờ từng gói việc. |

`0 VNĐ dự kiến` là mục tiêu lập kế hoạch, không phải xác nhận đã thanh toán hoặc bảo đảm không phát sinh chi phí. Khi có chi phí thực tế, ghi rõ hạng mục, đơn giá, số lượng, người xác nhận và phương án miễn phí/thay thế.

## 2. Ma trận kỹ năng (Skill Matrix)

### 2.1. Thang đánh giá

| Điểm | Mô tả năng lực |
| :---: | :--- |
| 1 | Chưa có kinh nghiệm thực hành; cần hướng dẫn từng bước. |
| 2 | Nắm kiến thức cơ bản; cần hỗ trợ thường xuyên và rà soát đầu ra. |
| 3 | Hoàn thành tác vụ phổ biến với hướng dẫn/tài liệu và được rà soát. |
| 4 | Tự thực hiện, xử lý lỗi thường gặp và bàn giao đầu ra. |
| 5 | Có thể thiết kế giải pháp, hướng dẫn người khác và rà soát chuyên sâu. |

Điểm dưới đây là **ước lượng kế hoạch ban đầu theo vai trò và phân công**, không phải kết quả thành viên tự chấm. Mỗi thành viên cần xác nhận điểm thực tế; cập nhật ma trận trước khi dùng làm căn cứ giao việc hoặc kết luận năng lực.

### 2.2. Mức kỹ năng ban đầu

| Kỹ năng cốt lõi | Nguyễn Hải Yến (PM) | Nguyễn Thùy Dương (BA) | Nguyễn Văn Đạt (Tech Lead) | Nguyễn Thành Long (Dev/QA) |
| :--- | :---: | :---: | :---: | :---: |
| Quản lý dự án, WBS, RACI, GitHub Projects | 4* | 3* | 3* | 3* |
| Thu thập yêu cầu, Use Case, đặc tả nghiệp vụ | 3* | 4* | 3* | 2* |
| Thiết kế kiến trúc và CSDL (ERD/SQL) | 2* | 2* | 4* | 3* |
| Backend và REST API | 1* | 2* | 3* | 2* |
| Frontend web và responsive | 2* | 2* | 3* | 3* |
| Test case, kiểm thử chức năng và QA | 3* | 3* | 3* | 3* |
| Phân tích chuỗi thời gian cơ bản, MAE/RMSE | 2* | 3* | 3* | 2* |
| Git và cộng tác trên GitHub | 3* | 3* | 3* | 3* |

`*` Cần cá nhân xác nhận. Điểm này không được dùng thay cho đánh giá chuyên môn, bài kiểm tra kỹ thuật hay bằng chứng sản phẩm.

### 2.3. Khoảng trống năng lực và phương án dự phòng

| Kỹ năng/đầu việc có rủi ro | Dấu hiệu từ phân công hiện tại | Biện pháp giảm rủi ro | Người phối hợp/dự phòng |
| :--- | :--- | :--- | :--- |
| Backend/API, kiến trúc và CSDL | Nguyễn Văn Đạt là người phụ trách chính; mức Backend sơ bộ 3/5. | Ghép cặp với người phụ trách Frontend khi thiết kế API; ghi contract, sơ đồ CSDL, hướng dẫn chạy; review trước khi tích hợp. | Nguyễn Thành Long rà soát tích hợp; BA hỗ trợ xác minh nghiệp vụ. |
| Frontend và kiểm thử giao diện | Nguyễn Thành Long phụ trách chính; các thành viên khác cần nắm được cách chạy test. | Duy trì test case có bước chạy/kết quả mong đợi; yêu cầu ít nhất một thành viên khác chạy lại trước demo. | Nguyễn Văn Đạt hỗ trợ tích hợp; BA rà soát tính đúng nghiệp vụ. |
| Thu thập và chốt yêu cầu | BA phụ trách tài liệu; yêu cầu cần thống nhất với người dùng mục tiêu và phạm vi. | Lưu biên bản/kết quả khảo sát, tiêu chí nghiệm thu và quyết định thay đổi trong repo. | PM phê duyệt thay đổi phạm vi; Tech Lead rà soát tính khả thi. |
| Điều phối, theo dõi và bàn giao | PM là đầu mối điều phối. | Dùng bảng công việc chung, cập nhật người phụ trách/trạng thái/hạn; lưu quyết định và hướng dẫn để thành viên khác có thể tiếp quản. | BA hỗ trợ tổng hợp tài liệu; cả nhóm cùng rà soát. |

**Định nghĩa Skill Gap dùng cho phần đánh giá:** đánh dấu gap khi điểm tự đánh giá của người phụ trách thấp hơn mức kỹ năng cần thiết đã thống nhất cho gói việc. Với gap, bổ sung hoạt động học/ghép cặp, người review và thời gian dự kiến trong bảng PERT. **Single Point of Failure (SPOF)** là gói việc trọng yếu chỉ có một người đủ khả năng thực hiện hoặc bàn giao; các phương án trên cần được thực hiện và kiểm chứng, không chỉ ghi trên kế hoạch.

## 3. Quỹ thời gian khả dụng (Available Hours)

### 3.1. Công thức và giả định lịch

```text
Available Hours/tuần = Giờ rảnh thực tế/tuần × Focus Factor
Available Hours/giai đoạn = Số tuần của giai đoạn × Giờ rảnh thực tế/tuần × Focus Factor
```

Kịch bản lập kế hoạch hiện tại dùng **12 tuần**, **8 giờ rảnh/tuần/người** sau khi trừ lịch học/thi và việc cá nhân, cùng **Focus Factor = 0,75**:

```text
8 giờ/tuần × 0,75 = 6 giờ khả dụng/tuần/người
12 tuần × 8 giờ/tuần × 0,75 = 72 giờ khả dụng/người
72 giờ/người × 4 người = 288 giờ khả dụng toàn nhóm
```

Đây là kịch bản để lập kế hoạch, chưa có lịch học/thi cá nhân hoặc xác nhận bằng văn bản của từng thành viên. Nhóm cần thay 8 giờ/tuần và 12 tuần bằng số liệu lịch thực tế trước khi dùng để kết luận Utilization. Focus Factor 0,75 nằm trong khoảng 0,70–0,80 theo yêu cầu.

### 3.2. Phân bổ quỹ giờ theo giai đoạn dự kiến

Phân bổ dưới đây là khung **12 tuần tham khảo**, không thay thế Start Date/Target Date trên GitHub Projects. Tổng thời lượng từng giai đoạn cần khớp lịch/milestone Task 02.

| Giai đoạn dự kiến | WBS cấp 2 liên quan | Tuần dự kiến | Quỹ giờ/người (8 giờ rảnh/tuần × 0,75) | Quỹ giờ cả nhóm (4 người) |
| :--- | :--- | :---: | :---: | :---: |
| Khởi tạo và phân tích | `1.1` | 1–2 (2 tuần) | 12 giờ | 48 giờ |
| Thiết kế | `1.2` | 3–4 (2 tuần) | 12 giờ | 48 giờ |
| Phát triển | `1.3` | 5–9 (5 tuần) | 30 giờ | 120 giờ |
| Kiểm thử và đánh giá | `1.4` | 10–11 (2 tuần) | 12 giờ | 48 giờ |
| Đóng gói và bàn giao | `1.5` | 12 (1 tuần) | 6 giờ | 24 giờ |
| **Tổng kế hoạch** | `1.1`–`1.5` | **12 tuần** | **72 giờ** | **288 giờ** |

### 3.3. Quỹ giờ theo thành viên

| Thành viên | Giờ rảnh/tuần (giả định) | Focus Factor | Giờ khả dụng/tuần | Số tuần (giả định) | Tổng Available Hours |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Nguyễn Hải Yến | 8 | 0,75 | 6 | 12 | 72 |
| Nguyễn Thùy Dương | 8 | 0,75 | 6 | 12 | 72 |
| Nguyễn Văn Đạt | 8 | 0,75 | 6 | 12 | 72 |
| Nguyễn Thành Long | 8 | 0,75 | 6 | 12 | 72 |
| **Tổng** | **32 giờ/tuần** | — | **24 giờ/tuần** | — | **288** |

Các con số ở bảng là **năng lực khả dụng giả định**, không phải effort được giao. Effort Demand sẽ được lấy từ `E` của các gói WBS Cấp 3 trong `02_bang_uoc_luong_pert_wbs.md`; tính Utilization theo từng người và giai đoạn ở `03_danh_gia_va_can_bang_nguon_luc.md`. Không suy ra tải cân bằng chỉ từ việc mỗi người có cùng 72 giờ.

## 4. Điều kiện cập nhật và kiểm soát nguồn lực

Trước khi chốt bảng PERT và đánh giá tải, nhóm cần:

1. Mỗi thành viên xác nhận điểm kỹ năng của mình và nêu kinh nghiệm/bằng chứng phù hợp (bài tập, chức năng đã làm hoặc công cụ đã sử dụng).
2. Mỗi thành viên xác nhận giờ rảnh theo tuần sau khi trừ lịch học, thi và việc cá nhân; PM cập nhật số tuần/mốc thực tế.
3. Kiểm kê CPU, RAM, dung lượng trống, hệ điều hành của máy dùng để lập trình/demo; xác nhận runtime và stack.
4. Chốt công cụ, nguồn dữ liệu, quy mô dữ liệu mẫu; kiểm tra không chứa dữ liệu nhạy cảm.
5. Ghi nhận chi phí thực tế/đơn giá giả định và phương án miễn phí; tách riêng contingency 15% trong bảng dự toán.
6. Đồng bộ thay đổi nguồn lực với phân công RACI, các issue WBS Cấp 3, Estimate và Target Date trên GitHub Projects.

## 5. Phân công biên soạn và rà soát

- **Người phụ trách chính:** Nguyễn Thùy Dương (`2451160763`).
- **Người cung cấp/xác nhận năng lực và lịch khả dụng:** Nguyễn Hải Yến, Nguyễn Thùy Dương, Nguyễn Văn Đạt, Nguyễn Thành Long.
- **Người rà soát tổng hợp:** Nguyễn Hải Yến (PM); các thành viên xác nhận phần kỹ năng, thiết bị và thời gian của mình.
