# THU THẬP YÊU CẦU VÀ PHÂN TÍCH NGHIỆP VỤ (BA)

- **Dự án:** Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Nguyễn Văn Đạt — MSV: `2451160755` *(Thành viên BA: Thu thập yêu cầu, phân tích nghiệp vụ, hỗ trợ kiểm soát rủi ro và tài liệu)*

---

## 1. Phương Pháp Thu Thập Yêu Cầu (Requirements Elicitation)

Để đảm bảo yêu cầu hệ thống bám sát thói quen tài chính thực tế của sinh viên đại học, nhóm áp dụng kết hợp **3 kỹ thuật thu thập yêu cầu**:

1. **Khảo sát nhanh đối tượng sinh viên mục tiêu:** Thu thập thông tin về nguồn thu chính (trợ cấp gia đình, làm thêm, học bổng), tần suất phát sinh giao dịch mỗi ngày và các nhóm chi tiêu phổ biến (ăn uống, nhà trọ, học tập, đi lại, giải trí).
2. **Phỏng vấn ngắn & trao đổi nhóm người dùng đại diện:** Ghi nhận khó khăn khi dùng sổ tay/Excel hoặc các app tài chính phức tạp (nhiều bước nhập liệu, thiếu cảnh báo sớm theo hạn mức tháng/danh mục).
3. **Phân tích tài liệu & đối chiếu ứng dụng tham khảo:** Khảo sát các ứng dụng quản lý chi tiêu phổ biến để chắt lọc quy trình nhập giao dịch nhanh, tách biệt rạch ròi tính năng cốt lõi (`In-Scope`) với các tính năng rủi ro/ngoài phạm vi như liên kết ngân hàng hay OCR (`Out-of-Scope`).

### Chân dung người dùng mục tiêu (User Personas)

| Nhóm người dùng | Đặc điểm tài chính | Vấn đề gặp phải | Nhu cầu kỳ vọng từ ứng dụng |
| :--- | :--- | :--- | :--- |
| **Sinh viên đại học ở trọ** | Nhận tiền sinh hoạt cố định đầu tháng từ gia đình. | Dễ chi tiêu cảm tính đầu tháng, thiếu hụt vào cuối tháng. | Ghi chép nhanh, biết rõ số dư còn lại và nhận cảnh báo trước khi tiêu quá tay. |
| **Sinh viên đi làm thêm** | Có nhiều khoản thu nhỏ lẻ theo tuần/ca làm và nhiều khoản chi phát sinh. | Khó tổng hợp thu chi theo tháng và tách bạch từng loại chi phí. | Phân loại thu/chi rõ ràng theo danh mục, có biểu đồ và thống kê cuối tháng. |
| **Người dùng phổ thông mới bắt đầu** | Không quen phần mềm kế toán phức tạp. | Bỏ cuộc giữa chừng nếu thao tác rườm rà. | Giao diện đơn giản, dễ dùng trên cả máy tính và điện thoại. |

---

## 2. Danh Sách Yêu Cầu Thu Thập & Ưu Tiên Hóa MoSCoW

### 2.1. Yêu cầu chức năng (Functional Requirements)

| Mã YC | Nhóm chức năng | Mô tả yêu cầu chi tiết | Mức ưu tiên (MoSCoW) | Truy vết Deliverable |
| :---: | :--- | :--- | :---: | :---: |
| **FR-01** | Tài khoản người dùng | Cho phép đăng ký, đăng nhập và sử dụng tài khoản cá nhân hoặc tài khoản demo để quản lý dữ liệu riêng biệt. | **Must Have** | `D02` |
| **FR-02** | Quản lý giao dịch Thu – Chi | Cho phép thêm, sửa, xóa và xem danh sách giao dịch với các thông tin: loại (Thu/Chi), số tiền, danh mục, ngày giao dịch và ghi chú. | **Must Have** | `D02` |
| **FR-03** | Quản lý danh mục Thu – Chi | Cung cấp bộ danh mục mặc định (Ăn uống, Nhà trọ, Học tập, Đi lại, Lương/Trợ cấp...) và cho phép người dùng tạo/sửa/xóa danh mục riêng. | **Must Have** | `D02` |
| **FR-04** | Tính toán số dư & tổng hợp | Tự động tính tổng thu, tổng chi và số dư hiện tại theo kỳ (tháng/tuần) ngay khi có thay đổi giao dịch. | **Must Have** | `D05` |
| **FR-05** | Thiết lập ngân sách | Cho phép đặt hạn mức ngân sách tổng theo tháng và hạn mức riêng cho từng danh mục chi tiêu. | **Must Have** | `D03` |
| **FR-06** | Cảnh báo vượt ngân sách | Theo dõi phần trăm ngân sách đã sử dụng và kích hoạt cảnh báo trực quan khi đạt ngưỡng cảnh báo sớm hoặc vượt hạn mức. | **Must Have** | `D04` |
| **FR-07** | Tìm kiếm, lọc & biểu đồ | Cho phép lọc giao dịch theo thời gian/danh mục/loại giao dịch và hiển thị biểu đồ cơ cấu chi tiêu trên Dashboard. | **Should Have** | `D05` |
| **FR-08** | Hỗ trợ dữ liệu mẫu & xuất báo cáo cơ bản | Cung cấp bộ dữ liệu mẫu để demo/kiểm thử nhanh và hỗ trợ tổng hợp/xuất báo cáo tháng cơ bản (nếu còn nguồn lực). | **Could Have** | `D06` |
| **FR-09** | Liên kết ngân hàng, OCR, đầu tư | Đồng bộ tự động sao kê ngân hàng/ví điện tử, quét hóa đơn AI/OCR, hoặc phân tích tài chính nâng cao. | **Won't Have** | *Out-of-Scope* |
| **FR-10** | Dự đoán chi tiêu tháng tiếp theo | Tổng hợp chi tiêu theo tháng, áp dụng trung bình trượt và trung bình trượt có trọng số `1:2:3` với 3 tháng gần nhất, hiển thị kết quả của cả hai phương pháp trên web; báo thông tin chưa đủ nếu thiếu lịch sử. | **Must Have** | `D07` |
| **FR-11** | Đánh giá độ chính xác phương pháp dự đoán | So sánh hai phương pháp bằng MAE và RMSE trên 3 tháng cuối của bộ dữ liệu tối thiểu 12 tháng, giữ nguyên thứ tự thời gian; ghi nhận kết quả và mô tả cách đánh giá trong báo cáo. | **Must Have** | `D07` |

### 2.1b. Thành phần bắt buộc để tạo nên ứng dụng (Application Must-Have)

Để cấu thành một ứng dụng hoàn chỉnh chạy được (không chỉ dừng ở mô tả chức năng), các thành phần kỹ thuật sau đều là **Must Have**:

| Mã | Thành phần tạo nên ứng dụng | Nội dung bắt buộc | Mức ưu tiên | Liên kết WBS |
| :---: | :--- | :--- | :---: | :---: |
| **APP-01** | **Thiết kế kiến trúc & CSDL** | Thiết kế mô hình dữ liệu (`users`, `categories`, `transactions`, `budgets`, `alerts`), sơ đồ ERD và hợp đồng API. | **Must Have** | `1.2.2` |
| **APP-02** | **Thiết kế giao diện (UI/UX)** | Thiết kế wireframe/prototype các màn hình chính (Đăng nhập, Thu/Chi, Ngân sách, Dashboard, Cảnh báo). | **Must Have** | `1.2.3` |
| **APP-03** | **Xây dựng Backend & REST API** | Lập trình xử lý nghiệp vụ, xác thực, CRUD, tính toán ngân sách/cảnh báo và kết nối CSDL thật. | **Must Have** | `1.3.1` |
| **APP-04** | **Xây dựng Frontend (Web UI)** | Lập trình giao diện web tương tác, biểu mẫu nhập liệu, Dashboard và hiển thị cảnh báo trực quan. | **Must Have** | `1.3.2` |
| **APP-05** | **Tích hợp & Lưu trữ bền vững** | Kết nối thông suốt `Frontend ↔ Backend/API ↔ Database`, đảm bảo dữ liệu không mất khi tải lại trang. | **Must Have** | `1.3.3` |
| **APP-06** | **Kiểm thử & Đóng gói chạy được** | Có dữ liệu mẫu (`seed data`), bộ test case kiểm thử luồng chính và hướng dẫn cài đặt/chạy (`README.md`). | **Must Have** | `1.4`, `1.5.1` |
| **APP-07** | **Dự đoán & hiển thị kết quả** | Tính dự đoán tháng kế tiếp bằng hai phương pháp đơn giản, cung cấp kết quả cho Frontend và hiển thị giá trị dự đoán trên giao diện web. | **Must Have** | `1.2.4`, `1.3.4` |

### 2.2. Yêu cầu phi chức năng (Non-Functional Requirements)

| Mã YC | Tiêu chí | Yêu cầu cụ thể |
| :---: | :--- | :--- |
| **NFR-01** | **Tính khả dụng (Usability)** | Thao tác thêm một giao dịch mới hoàn tất trong tối đa 3–4 bước; giao diện tiếng Việt rõ ràng, hiển thị tốt trên cả desktop và màn hình di động (responsive). |
| **NFR-02** | **Độ chính xác tính toán** | Tổng thu, tổng chi, số dư và tỷ lệ phần trăm sử dụng ngân sách phải khớp chính xác 100% với dữ liệu giao dịch đã lưu. |
| **NFR-03** | **Hiệu năng (Performance)** | Thời gian phản hồi các thao tác CRUD và tải Dashboard tổng hợp trên dữ liệu mẫu dưới 2 giây trong môi trường nội bộ. |
| **NFR-04** | **Tính toàn vẹn dữ liệu** | Không cho phép nhập số tiền âm hoặc bằng 0, bắt buộc chọn danh mục và ngày hợp lệ; cảnh báo xác nhận trước khi xóa giao dịch/danh mục đang có dữ liệu. |
| **NFR-05** | **Bảo mật cơ bản** | Mật khẩu tài khoản phải được băm (hash) khi lưu trữ; dữ liệu mẫu demo không sử dụng thông tin tài chính nhạy cảm thật của sinh viên. |
| **NFR-06** | **Tính hợp lệ của đánh giá dự đoán** | Dữ liệu đánh giá phải được chia theo thứ tự thời gian, không trộn ngẫu nhiên các tháng; MAE/RMSE được tính trên cùng các tháng kiểm thử cho cả hai phương pháp. |

---

## 3. Phân Tích Nghiệp Vụ Cốt Lõi (Business Analysis)

### 3.1. Quy tắc nghiệp vụ quản lý giao dịch & số dư (Business Rules)

- **BR-01 (Tính hợp lệ giao dịch):** Mọi giao dịch bắt buộc có `amount > 0`, `type ∈ {INCOME, EXPENSE}`, `category_id` tồn tại và `transaction_date` hợp lệ.
- **BR-02 (Cập nhật số dư tức thời):**
  $$\text{Số dư trong kỳ} = \sum \text{Khoản Thu trong kỳ} - \sum \text{Khoản Chi trong kỳ}$$
- **BR-03 (Xử lý danh mục có giao dịch):** Không xóa cứng danh mục đang được gắn với các giao dịch lịch sử (ưu tiên ẩn/ngừng sử dụng hoặc yêu cầu chuyển danh mục để bảo toàn lịch sử thống kê).
- **BR-04 (Dự đoán theo tháng):** Chỉ tính tổng khoản chi theo tháng dương lịch; dự đoán tổng chi tháng kế tiếp từ ba tháng liền trước. Trung bình trượt là trung bình cộng của ba tháng; trung bình trượt có trọng số dùng trọng số `1:2:3` từ tháng cũ nhất đến mới nhất. Nếu không có đủ lịch sử hợp lệ, ứng dụng không đưa ra con số dự đoán và hiển thị thông báo.
- **BR-05 (Đánh giá theo thời gian):** Đánh giá hai phương pháp trên cùng ba tháng kiểm thử cuối của bộ dữ liệu tối thiểu 12 tháng, theo kiểu dự đoán một bước tiến; mỗi tháng chỉ sử dụng ba tháng thực tế liền trước, không xáo trộn dữ liệu hoặc dùng dữ liệu tương lai. Tính `MAE = Σ|yᵢ - ŷᵢ| / n` và `RMSE = √(Σ(yᵢ - ŷᵢ)² / n)` trên cùng tập kiểm thử.

### 3.2. Quy tắc nghiệp vụ thiết lập ngân sách & cảnh báo vượt ngưỡng

Khi sinh viên thiết lập hạn mức ngân sách $B > 0$ cho một tháng hoặc một danh mục cụ thể, hệ thống tính tổng chi thực tế $S$ thuộc phạm vi ngân sách đó và xác định tỷ lệ sử dụng $R$:

$$R = \frac{S}{B} \times 100\%$$

Hệ thống áp dụng **quy tắc cảnh báo 3 mức** để nhắc nhở kịp thời trước khi hết ngân sách:

| Mức cảnh báo | Điều kiện ngưỡng ($R$) | Trạng thái hiển thị | Hành động hệ thống |
| :---: | :---: | :--- | :--- |
| **An toàn** | $R < 80\%$ | Xanh lá (`Normal`) | Hiển thị thanh tiến độ bình thường và số tiền còn lại. |
| **Mức 1 — Cảnh báo sớm** | $80\% \le R < 90\%$ | Vàng (`Warning`) | Tạo bản ghi cảnh báo mức 1, nhắc sinh viên cân đối các khoản chi tiếp theo. |
| **Mức 2 — Nguy cơ vượt** | $90\% \le R < 100\%$ | Cam (`High Warning`) | Hiển thị cảnh báo nổi bật trên Dashboard kèm hạn mức còn lại. |
| **Mức 3 — Vượt ngân sách** | $R \ge 100\%$ | Đỏ (`Exceeded`) | Kích hoạt cảnh báo vượt ngân sách và tính rõ phần tiền vượt ($S - B$). |

*(Lưu ý: Khi chỉnh sửa hoặc xóa một giao dịch chi tiêu làm tỷ lệ $R$ giảm xuống dưới ngưỡng, trạng thái cảnh báo của kỳ hiện tại phải được tính toán lại đồng bộ để phản ánh đúng thực tế.)*

### 3.3. Luồng nghiệp vụ ghi nhận chi tiêu và kiểm tra ngân sách

```mermaid
flowchart TD
    A["Sinh viên nhập giao dịch (Loại, Số tiền, Danh mục, Ngày, Ghi chú)"] --> B{"Kiểm tra dữ liệu hợp lệ (BR-01)?"}
    B -- "Không" --> C["Thông báo lỗi nhập liệu & yêu cầu sửa"]
    B -- "Có" --> D["Lưu giao dịch vào CSDL & Cập nhật số dư"]
    D --> E{"Giao dịch là Khoản Chi và có Ngân sách áp dụng?"}
    E -- "Không" --> F["Cập nhật Dashboard thống kê"]
    E -- "Có" --> G["Tính lại Tổng chi (S) và Tỷ lệ sử dụng (R = S / B * 100%)"]
    G --> H{"Kiểm tra ngưỡng R"}
    H -- "R < 80%" --> F
    H -- "80% <= R < 90%" --> I["Sinh cảnh báo Mức 1 (Cảnh báo sớm)"]
    H -- "90% <= R < 100%" --> J["Sinh cảnh báo Mức 2 (Nguy cơ vượt)"]
    H -- "R >= 100%" --> K["Sinh cảnh báo Mức 3 (Vượt ngân sách)"]
    I --> F
    J --> F
    K --> F
```

---

## 4. Đặc Tả Use Case Tổng Quát & Thực Thể Dữ Liệu

### 4.1. Bảng Use Case tổng quát

| Mã UC | Tên Use Case | Tác nhân | Mô tả tóm tắt luồng chính | Liên kết WBS |
| :---: | :--- | :--- | :--- | :---: |
| **UC-01** | Đăng nhập / Đăng ký tài khoản | Sinh viên | Xác thực tài khoản cá nhân hoặc dùng tài khoản demo để vào hệ thống. | `1.3.1` |
| **UC-02** | Quản lý danh mục thu/chi | Sinh viên | Xem danh mục mặc định, tạo mới hoặc chỉnh sửa danh mục cá nhân. | `1.3.1` |
| **UC-03** | Ghi nhận & quản lý giao dịch | Sinh viên | Thêm, sửa, xóa, tìm kiếm và lọc các khoản thu/chi theo ngày và danh mục. | `1.3.2` |
| **UC-04** | Thiết lập hạn mức ngân sách | Sinh viên | Tạo hoặc cập nhật hạn mức chi tiêu cho cả tháng hoặc từng danh mục. | `1.3.3` |
| **UC-05** | Nhận và xem cảnh báo ngân sách | Hệ thống / Sinh viên | Tự động kiểm tra ngưỡng sau mỗi giao dịch chi tiêu và hiển thị danh sách cảnh báo. | `1.3.3` |
| **UC-06** | Xem Dashboard thống kê | Sinh viên | Xem tổng thu, tổng chi, số dư, % tiến độ ngân sách và biểu đồ cơ cấu chi tiêu. | `1.3.2` |
| **UC-07** | Xem dự đoán chi tiêu | Sinh viên | Xem dự đoán tổng chi tháng kế tiếp theo trung bình trượt và trung bình trượt có trọng số; xem thông báo nếu dữ liệu chưa đủ. | `1.3.4` |
| **UC-08** | Đánh giá phương pháp dự đoán | Nhóm dự án | Chạy đánh giá MAE/RMSE trên các tháng kiểm thử theo thời gian và ghi nhận phương pháp có sai số thấp hơn trên bộ dữ liệu thử nghiệm. | `1.4.4` |

### 4.2. Các thực thể nghiệp vụ chính (Domain Entities)

1. **`User`:** Lưu thông tin tài khoản người dùng (`id`, `full_name`, `email`, `password_hash`, `created_at`).
2. **`Category`:** Lưu danh mục thu/chi (`id`, `user_id`, `name`, `type`, `is_default`).
3. **`Transaction`:** Lưu từng khoản thu/chi (`id`, `user_id`, `category_id`, `type`, `amount`, `transaction_date`, `note`).
4. **`Budget`:** Lưu hạn mức ngân sách theo tháng hoặc theo danh mục (`id`, `user_id`, `category_id`, `month_year`, `limit_amount`, `warning_threshold`).
5. **`Alert`:** Lưu lịch sử cảnh báo vượt ngưỡng đã kích hoạt (`id`, `user_id`, `budget_id`, `level`, `usage_percent`, `message`, `is_read`, `created_at`).
