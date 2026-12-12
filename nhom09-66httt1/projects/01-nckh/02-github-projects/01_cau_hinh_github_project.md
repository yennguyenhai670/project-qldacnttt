# 01. Cấu hình GitHub Project - Task 02

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu, cảnh báo vượt ngân sách và đánh giá dự đoán chi tiêu
- **Nhóm:** Nhóm 09 - 66HTTT1
- **Kho Fork:** https://github.com/yennguyenhai670/project-qldacnttt
- **Tab Issues:** https://github.com/yennguyenhai670/project-qldacnttt/issues
- **GitHub Project:** https://github.com/users/yennguyenhai670/projects/6
- **Tên Project:** `[QLDACNTT] nhom09-66httt1 - Quản lý chi tiêu và cảnh báo vượt ngân sách`
- **Ngày đối chiếu:** 2026-12-12

## 1. Trạng thái hạ tầng hiện tại

| Hạng mục | Trạng thái | Minh chứng / hành động |
| :--- | :--- | :--- |
| Issues trên kho Fork | Đã bật | Tab Issues mở được và có 14 issue mở |
| Project Public | Đã công khai | Project URL mở được khi chưa đăng nhập |
| Tên Project | Đã khớp cú pháp yêu cầu | Tên hiện tại: `[QLDACNTT] nhom09-66httt1 - Quản lý chi tiêu và cảnh báo vượt ngân sách` |
| Link Project với kho | Đã liên kết | Issue #18 hiển thị Project `[QLDACNTT] nhom09-66httt1 - Quản lý chi tiêu và cảnh báo vượt ngân sách` |
| Quyền Write cho thành viên | Đã xác nhận | 4 thành viên trong Manage access; PM là Admin, 3 thành viên còn lại có quyền Write |

## 2. Milestones

Task 02 yêu cầu 01 Milestone cho mỗi hạng mục WBS Cấp 2, có Due date.

| Milestone cần tạo | Hạng mục WBS | Due date |
| :--- | :--- | :--- |
| `1.1 - Khởi tạo và phân tích` | `1.1` | 12/12/2026 |
| `1.2 - Thiết kế` | `1.2` | 18/12/2026 |
| `1.3 - Phát triển` | `1.3` | 10/01/2027 |
| `1.4 - Kiểm thử và đánh giá` | `1.4` | 19/01/2027 |
| `1.5 - Đóng gói và bàn giao` | `1.5` | 22/01/2027 |

Đã tạo đủ 5 Milestone và gán cho 19 issue WBS Cấp 3.

## 3. Labels bắt buộc

### Nhóm loại công việc

- `type:research`
- `type:docs`
- `type:design`
- `type:dev`
- `type:test`
- `type:change-request`

### Nhóm ưu tiên

- `priority:high`
- `priority:medium`
- `priority:low`

### Nhóm kiểm soát

- `blocked`
- `out-of-scope`

Đã gắn ít nhất 1 nhãn loại công việc và 1 nhãn ưu tiên cho 19 Issue WBS.

## 4. Custom Fields

| Field | Kiểu dữ liệu | Trạng thái hiện tại |
| :--- | :--- | :--- |
| `Status` | Single select | Có: `Todo`, `In Progress`, `In Review`, `Done` |
| `Priority` | Single select | Có: `High`, `Medium`, `Low` |
| `Estimate` | Number | Có; đã nhập giá trị PERT cho 19 Issue WBS |
| `Start date` | Date | Có |
| `Target date` | Date | Có |

Task 02 yêu cầu `Estimate` kiểu Number, `Priority`, `Start date`, `Target date` và Status có 4 cột `Todo -> In Progress -> In Review -> Done`.

## 5. Issue Template chuẩn

```md
## Mã WBS
[WBS-x.y.z]

## Mô tả công việc
Mô tả công việc cần thực hiện.

## Sản phẩm đầu ra (Deliverable)
- Đầu ra cụ thể

## Phụ thuộc
Depends on #<issue-id>

## Tiêu chí nghiệm thu
- [ ] Tiêu chí 1
- [ ] Tiêu chí 2
```

Mỗi Issue WBS Cấp 3 phải có ít nhất 2 tiêu chí nghiệm thu dạng checklist.

## 6. Các khung nhìn bắt buộc

| View | URL | Trạng thái |
| :--- | :--- | :--- |
| Table | https://github.com/users/yennguyenhai670/projects/6/views/5 | Có |
| Board | https://github.com/users/yennguyenhai670/projects/6/views/1 | Có |
| Roadmap | https://github.com/users/yennguyenhai670/projects/6/views/3 | Có |

Table hiện hiển thị `Title`, `Assignees`, `Status`, `Linked pull requests`, `Sub-issues progress`, `Estimate`, `Priority`, `Milestone`, `Labels`, `start date`, `target date`. Table đã được Group by Milestone.

## 7. Ảnh minh chứng

![Table view](images/table_view.png)

![Board view](images/board_view.png)

![Roadmap view](images/roadmap_view.png)

![Issue review sample](images/issue_review_sample.png)

Ảnh `issue_review_sample.png` hiện là Issue #18 sau khi cập nhật tiêu đề, Description, Labels và Milestone.

## 8. Công việc còn phải hoàn tất trên GitHub

1. Đã đổi tên Project theo cú pháp yêu cầu.
2. Đã tạo 5 Milestone và gán cho 19 Issue WBS.
3. Đã tạo đủ bộ Labels.
4. Đã thêm field `Estimate` kiểu Number và `Priority`.
5. Đã thêm trạng thái `In Review`.
6. Đã cập nhật Table view theo đủ cột yêu cầu và Group by Milestone.
7. Đã cập nhật tiêu đề, Description, Labels, Estimate, Start/Target Date cho 19 Issue.
8. Đã tạo Issue `[CR-01]` #25, gắn `type:change-request` và `out-of-scope`, đóng với lý do Not planned.
9. Còn phải thực hiện vòng đời tối thiểu 2 Issue và lưu SHA commit `Refs #id`.
