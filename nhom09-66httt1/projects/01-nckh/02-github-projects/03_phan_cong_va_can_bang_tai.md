# 03. Phân công, cân bằng tải và mô phỏng Task 02

- **Kho:** https://github.com/yennguyenhai670/project-qldacnttt
- **Project:** https://github.com/users/yennguyenhai670/projects/6
- **Ngày đối chiếu:** 2026-12-12

## 1. Cân bằng tải theo RACI

| Thành viên | GitHub Username | Số Issue R theo RACI | Tổng Estimate (giờ) | Nhận xét |
| :--- | :--- | :-: | :-: | :--- |
| Nguyễn Hải Yến | `yennguyenhai670` | 2 | 16 | Tải thấp hơn các thành viên khác |
| Nguyễn Thùy Dương | `thuyduong63` | 5 | 41 | Tải trung bình |
| Nguyễn Văn Đạt | `Dat3746` | 10 | 129 | Tải cao nhất, cần cân bằng |
| Nguyễn Thành Long | `ThanhLong2311` | 10 | 107 | Tải cao, cần cân bằng |

Kết quả này tính theo RACI, trong đó Issue có nhiều người R được tính cho từng người R. Tổng Estimate theo RACI là 283 giờ, lớn hơn Baseline 250 giờ do Issue dùng chung. Cần phân chia lại R hoặc ghi rõ người phụ trách chính để tránh tải kép.

## 2. Tải công việc hiện tại trên GitHub (Sau cân bằng tải)

| Thành viên | Issue hiện được gán | Số Issue | Tổng Estimate (giờ) | Tỷ trọng |
| :--- | :--- | :-: | :-: | :-: |
| Nguyễn Hải Yến | #2, #8, #15, #18, #19, #20 | 6 | 48 | 22.0% |
| Nguyễn Thùy Dương | #3, #4, #6, #14, #21, #22, #24 | 7 | 54 | 24.8% |
| Nguyễn Văn Đạt | #7, #10, #16 (50%) | 3 | 60 | 27.5% |
| Nguyễn Thành Long | #11, #12, #23, #16 (50%) | 4 | 56 | 25.7% |
| Chưa gán | Không có | 0 | 0 | 0% |

Tổng nỗ lực duy nhất của 19 Issue là **218 giờ** (trung bình **54.5 giờ/người**). Riêng Issue `#16` (12 giờ — Sửa lỗi và thu thập phản hồi) có 2 assignee là Nguyễn Văn Đạt và Nguyễn Thành Long nên được chia đều `6 giờ/người` để phản ánh đúng tải thực tế; các Issue còn lại mỗi Issue chỉ giữ 1 assignee chính. Chênh lệch giữa người cao nhất (`60h`) và thấp nhất (`48h`) là `12 giờ` (~5.5%), không còn thành viên nào bị quá tải.

## 3. Mô phỏng vòng đời tối thiểu 2 Issue

### Kết quả đối chiếu hiện tại

| Issue | Trạng thái hiện tại | Bằng chứng đã có | Bằng chứng còn thiếu |
| :--- | :--- | :--- | :--- |
| [#2](https://github.com/yennguyenhai670/project-qldacnttt/issues/2) | Done | Có assignee, đã đóng, tiêu đề/Description/Milestone/Labels đã chuẩn hóa | Không có comment nhận việc, không có commit `Refs #2`, không có review checklist |
| [#4](https://github.com/yennguyenhai670/project-qldacnttt/issues/4) | Done | Có assignee, đã đóng, tiêu đề/Description/Milestone/Labels đã chuẩn hóa | Không có comment nhận việc, không có commit `Refs #4`, không có review checklist |

Vì chưa có commit `Refs #2` hoặc `Refs #4`, không thể xác nhận đã hoàn thành mô phỏng vòng đời theo Task 02. Cần thực hiện lại 2 Issue hoặc tạo 2 Issue mới có đủ 4 bước.

### Quy trình 4 bước cần thực hiện

1. Assignee chuyển Issue `Todo -> In Progress`, bình luận thời điểm bắt đầu.
2. Commit tài liệu trên nhánh `nhom09-66httt1`, thông điệp có `[task02]` và `Refs #<id>`.
3. Chuyển Issue `In Review`, bình luận link file/commit, PM tick `[x]` Acceptance Criteria và phê duyệt.
4. Chuyển `Done`, đóng Issue.

### Kết quả cần ghi sau khi thực hiện

| Issue | SHA commit | Link commit | Người review | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| Cần thực hiện | Chưa có | Chưa có | Nguyễn Hải Yến | Chưa hoàn tất |
| Cần thực hiện | Chưa có | Chưa có | Nguyễn Hải Yến | Chưa hoàn tất |

## 4. Mô phỏng Change Request [CR-01]

### Tình huống đề xuất

- **Yêu cầu:** Tích hợp OCR/quét hóa đơn tự động.
- **Nguồn:** Yêu cầu mới ngoài phạm vi ban đầu.
- **Đề xuất:** Từ chối đưa vào giai đoạn hiện tại.

### Phân tích tác động

- **Phạm vi/WBS:** Thuộc Out-of-Scope; không có gói WBS hiện hành.
- **Tiến độ:** Cần thêm thời gian nghiên cứu, thiết kế và kiểm thử.
- **Nhân lực:** Cần năng lực OCR/AI vượt khả năng hiện tại.
- **Chất lượng:** Tăng rủi ro và làm chậm các chức năng Must Have.

### Quyết định

- Gắn nhãn `type:change-request` và `out-of-scope`.
- Ghi lý do từ chối trong comment.
- Đóng Issue `Close as not planned`.

### Trạng thái hiện tại

Đã tạo Issue `[CR-01]` tại [#25](https://github.com/yennguyenhai670/project-qldacnttt/issues/25). Issue được gắn `type:change-request` và `out-of-scope`, đóng với lý do `Not planned`.

| Issue CR-01 | Quyết định | Trạng thái |
| :--- | :--- | :--- |
| [#25](https://github.com/yennguyenhai670/project-qldacnttt/issues/25) | Từ chối - Out-of-Scope | Done - Not planned |

## 5. Công việc còn phải hoàn tất

1. Đã gán assignee cho #21, #22, #23, #24.
2. Đã cập nhật Description, Acceptance Criteria, Milestone, Labels, Estimate, Start/Target Date cho 19 Issue.
3. Còn thực hiện vòng đời 2 Issue có commit `Refs #id`.
4. Đã tạo và xử lý Issue `[CR-01]` #25.
5. Còn xác nhận 4 commit mang `[task02]` trên nhánh `nhom09-66httt1`.
6. Đã cập nhật bảng tải sau khi assignee và Estimate được đồng bộ.
