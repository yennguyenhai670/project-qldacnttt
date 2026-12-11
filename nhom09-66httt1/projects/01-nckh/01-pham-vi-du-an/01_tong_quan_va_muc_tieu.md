# 01. Tổng quan và mục tiêu dự án

## 1. Thông tin dự án

- **Tên đề tài:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu.
- **Mã nhóm:** Nhóm 09 - 66HTTT1.
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường.
- **Chủ đầu tư nội bộ:** Nhóm sinh viên thực hiện dự án.
- **Người dùng dự kiến:** Sinh viên và nhóm người dùng có nhu cầu quản lý thu chi cá nhân.
- **Loại sản phẩm:** Prototype ứng dụng web quản lý tài chính cá nhân, có dự đoán chi tiêu và đánh giá phương pháp dự đoán phục vụ mục đích học tập.

## 2. Bối cảnh và bài toán thực tiễn

Sinh viên thường có thu nhập hạn chế và nhiều khoản chi phát sinh như học tập, ăn uống, đi lại, sinh hoạt và giải trí. Việc ghi chép bằng sổ tay, tin nhắn hoặc ghi nhớ dễ bị bỏ sót, khó phân loại chính xác và không cho thấy bức tranh tổng thể về tình hình tài chính.

Các công cụ phổ biến có thể hỗ trợ ghi chép, nhưng không phải công cụ nào cũng phù hợp với thói quen của sinh viên hoặc cung cấp cơ chế cảnh báo rõ ràng khi chi tiêu sắp đạt hoặc vượt ngân sách đã thiết lập.

Dự án nhằm xây dựng một ứng dụng tập trung để:

- Ghi nhận giao dịch thu và chi theo ngày, danh mục và ghi chú.
- Thiết lập ngân sách theo tháng hoặc theo từng danh mục chi tiêu.
- Tính toán tổng thu, tổng chi, số dư và tỷ lệ sử dụng ngân sách.
- Cảnh báo kịp thời khi chi tiêu đạt ngưỡng cảnh báo hoặc vượt ngân sách.
- Hỗ trợ người dùng xem lại lịch sử giao dịch và rút ra xu hướng chi tiêu cơ bản.
- Dự đoán tổng chi tiêu tháng tiếp theo từ dữ liệu lịch sử và so sánh độ chính xác của phương pháp trung bình trượt với trung bình trượt có trọng số.

## 3. Mục đích dự án

Dự án được thực hiện nhằm:

1. Giảm độ trễ và sai sót trong việc ghi nhận chi tiêu của sinh viên.
2. Giúp người dùng biết chính xác số tiền còn lại trong kỳ ngân sách.
3. Cung cấp cảnh báo sớm để người dùng điều chỉnh thói quen chi tiêu.
4. Thử nghiệm và đánh giá độ chính xác của hai phương pháp dự đoán chi tiêu đơn giản trên dữ liệu theo tháng.
5. Tạo ra một prototype minh họa quy trình quản lý tài chính cá nhân và dự đoán chi tiêu.
6. Rèn luyện khả năng phân tích yêu cầu, lập kế hoạch, kiểm soát phạm vi, phân công công việc và quản lý rủi ro theo môn học.

## 4. Mục tiêu SMART

| Tiêu chí | Mục tiêu cụ thể |
| :--- | :--- |
| **Specific - Cụ thể** | Xây dựng ứng dụng web cho sinh viên quản lý giao dịch, ngân sách, cảnh báo và dashboard; dự đoán tổng chi tiêu tháng kế tiếp bằng trung bình trượt và trung bình trượt có trọng số. |
| **Measurable - Đo lường được** | Hoàn thiện chức năng cốt lõi; tính đúng các tổng hợp tài chính; hiển thị dự đoán trên web; so sánh hai phương pháp bằng MAE và RMSE trên các tháng kiểm thử được tách theo thứ tự thời gian; lưu kết quả và kịch bản kiểm thử. |
| **Achievable - Khả thi** | Nhóm gồm 4 thành viên phân công rõ vai trò PM, BA, kỹ thuật và Dev/QA. Hai phương pháp dự đoán dùng phép tính thống kê đơn giản, chạy trên dữ liệu mẫu theo tháng và không cần GPU hay dịch vụ trả phí. |
| **Relevant - Liên quan** | Giải quyết nhu cầu sinh viên kiểm soát thu chi, tránh chi vượt ngân sách và tham khảo mức chi tiêu dự kiến; đồng thời cung cấp đánh giá có căn cứ về độ chính xác của các phương pháp dự đoán. |
| **Time-bound - Thời gian** | Hoàn thành tài liệu phạm vi, tài liệu phân tích và thiết kế, prototype, kịch bản kiểm thử, báo cáo và slide trước mốc nộp đồ án do giảng viên công bố. |

## 5. Sản phẩm cốt lõi dự kiến

| STT | Sản phẩm | Mô tả ngắn |
| :-: | :--- | :--- |
| 1 | Ứng dụng quản lý thu chi | Cho phép người dùng ghi nhận và quản lý giao dịch thu, chi theo ngày và danh mục. |
| 2 | Quản lý danh mục | Cung cấp danh mục mặc định và cho phép người dùng bổ sung danh mục phù hợp. |
| 3 | Thiết lập ngân sách | Cho phép đặt ngân sách theo tháng hoặc danh mục chi tiêu, kèm ngưỡng cảnh báo. |
| 4 | Hệ thống cảnh báo | Hiển thị cảnh báo khi chi tiêu đạt ngưỡng cảnh báo hoặc đã vượt ngân sách. |
| 5 | Dashboard tổng hợp | Hiển thị tổng thu, tổng chi, số dư, giao dịch gần đây và tình trạng sử dụng ngân sách. |
| 6 | Dự đoán và đánh giá độ chính xác | Hiển thị dự đoán chi tiêu tháng kế tiếp; báo cáo so sánh trung bình trượt và trung bình trượt có trọng số bằng MAE/RMSE. |
| 7 | Tài liệu quản lý dự án | Bao gồm Project Charter, phạm vi, WBS, RACI, rủi ro, kế hoạch và báo cáo tiến độ. |
| 8 | Tài liệu hướng dẫn và kiểm thử | Bao gồm hướng dẫn cài đặt, tài khoản và dữ liệu demo, kịch bản kiểm thử chức năng/dự đoán và kết quả đánh giá. |

## 6. Tiêu chí thành công của dự án

- Người dùng có thể đăng nhập tài khoản demo và thao tác được các chức năng cốt lõi.
- Giao dịch thêm/sửa/xóa được lưu đúng thông tin và tổng hợp chính xác vào dashboard.
- Ngân sách tính đúng tổng chi đã sử dụng và phần trăm còn lại.
- Hệ thống tạo cảnh báo đúng khi vượt ngưỡng đã cấu hình.
- Ứng dụng hiển thị dự đoán chi tiêu tháng tiếp theo từ dữ liệu lịch sử đủ điều kiện.
- Báo cáo so sánh hai phương pháp dự đoán bằng MAE và RMSE trên các tháng kiểm thử theo thứ tự thời gian, nêu rõ dữ liệu và cách chia tập.
- Giao diện có thể sử dụng được trên máy tính và hiển thị cơ bản trên thiết bị di động.
- Dữ liệu demo được chuẩn bị đầy đủ để trình diễn.
- Đầy đủ hồ sơ quản lý dự án, báo cáo đồ án, slide và hướng dẫn chạy trong kho của nhóm.
- Không phát sinh thay đổi phạm vi trầm trọng sau khi đã thống nhất và phê duyệt.

## 7. Stakeholders chính

| Bên liên quan | Vai trò trong dự án | Mức độ quan tâm | Kỳ vọng |
| :--- | :--- | :--- | :--- |
| Giảng viên hướng dẫn: Đỗ Oanh Cường | Tư vấn, đánh giá và nghiệm thu | Cao | Bài làm đúng yêu cầu học phần, có cơ sở phân tích và minh chứng kiểm thử |
| Nhóm sinh viên | Chủ dự án, thực hiện, quản lý và nghiệm thu nội bộ | Cao | Phân công rõ ràng, hoàn thành tiến độ, phát triển kỹ năng làm việc nhóm |
| Sinh viên - người dùng cuối | Sử dụng ứng dụng | Cao | Giao diện dễ dùng, thao tác nhanh, dữ liệu chính xác, cảnh báo hữu ích và dự đoán dễ hiểu |
| Ban giám khảo | Đánh giá sản phẩm và hồ sơ | Cao | Sản phẩm có tính ứng dụng, tài liệu chặt chẽ, demo được và có kết quả đánh giá phương pháp dự đoán |
| Bên hỗ trợ kỹ thuật | Cung cấp hướng dẫn công nghệ khi cần | Trung bình | Giải pháp khả thi, cài đặt và sử dụng ổn định trong môi trường học tập |

## 8. Phân công trách nhiệm ban đầu

| Thành viên | Vai trò | Trách nhiệm liên quan đến tổng quan và mục tiêu |
| :--- | :--- | :--- |
| Nguyễn Hải Yến | Nhóm trưởng (PM) | Điều phối, duy trì phạm vi, theo dõi mục tiêu và tiến độ |
| Nguyễn Thùy Dương | BA | Phân tích bài toán, nhu cầu người dùng và tiêu chí SMART |
| Nguyễn Văn Đạt | Tech Lead | Đánh giá tính khả thi của mục tiêu kỹ thuật |
| Nguyễn Thành Long | Dev/QA | Kiểm tra khả năng hoàn thành chức năng và tiêu chí nghiệm thu |

## 9. Giới hạn tổng quan của giai đoạn

- Tài liệu này xác định mục đích, mục tiêu, sản phẩm cốt lõi và các bên liên quan.
- Chi tiết phạm vi trong/out-of-scope, giả định và ràng buộc được trình bày tại `02_tuyen_bo_pham_vi.md`.
- WBS và gói công việc chi tiết được trình bày tại `03_wbs_phan_ra_cong_viec.md`.
- Ma trận RACI và quy trình kiểm soát thay đổi được trình bày tại `04_raci_va_kiem_soat_pham_vi.md`.

## 10. Phân công biên soạn

- **Người phụ trách chính:** Nguyễn Hải Yến.
- **Người hỗ trợ và rà soát:** Nguyễn Thùy Dương, Nguyễn Văn Đạt, Nguyễn Thành Long.
