# 02. Tuyên bố phạm vi dự án

## Tên dự án

Xây dựng ứng dụng web quản lý chi tiêu và cảnh báo vượt ngân sách cho sinh viên, đồng thời đánh giá độ chính xác của các phương pháp dự đoán chi tiêu.

## Baseline phạm vi

- **Baseline:** Phiên bản xác định phạm vi được nhóm thống nhất để triển khai và nghiệm thu, không phát sinh thay đổi sau khi phê duyệt.
- **Phạm vi mục tiêu:** Cung cấp prototype web trên môi trường nội bộ để quản lý thu chi/ngân sách, cảnh báo vượt hạn mức, dự đoán tổng chi tháng tiếp theo và đánh giá hai phương pháp dự đoán đơn giản.
- **Tiêu chí hoàn thành:** Chức năng cốt lõi hoạt động trên dữ liệu mẫu; dự đoán hiển thị trên web; báo cáo có kết quả MAE/RMSE trên các tháng kiểm thử theo thời gian; sản phẩm có thể trình diễn trên máy tính và hiển thị cơ bản trên thiết bị di động.
- **Tài liệu tham chiếu:** `01_tong_quan_va_muc_tieu.md` (mục tiêu), `03_wbs_phan_ra_cong_viec.md` (gói công việc), `04_raci_va_kiem_soat_pham_vi.md` (trách nhiệm và kiểm soát thay đổi).

## Sản phẩm bàn giao

| Mã | Sản phẩm bàn giao | Tiêu chí nghiệm thu |
| :--- | :--- | :--- |
| D01 | Tài liệu xác định phạm vi | Có mục tiêu SMART, danh sách stakeholders, In/Out-of-Scope, giả định, ràng buộc, tiêu chí nghiệm thu, tham chiếu WBS/RACI và quy trình thay đổi; đã được PM và nhóm phê duyệt |
| D02 | Ứng dụng quản lý thu chi | Có tài khoản demo; người dùng nhập được loại giao dịch, ngày, số tiền dương, danh mục và ghi chú; hỗ trợ thêm, xem, sửa, xóa; danh sách có thể lọc cơ bản theo kỳ và danh mục |
| D03 | Chức năng ngân sách | Người dùng tạo được hạn mức theo tháng và/hoặc danh mục, xem tổng chi đã sử dụng, phần trăm sử dụng và mức còn lại; cấu hình ngưỡng cảnh báo hợp lệ |
| D04 | Cảnh báo vượt ngân sách | Cảnh báo được kích hoạt khi tổng chi đạt ngưỡng cảnh báo hoặc vượt hạn mức; trạng thái cảnh báo hiển thị rõ trong Dashboard hoặc danh sách ngân sách |
| D05 | Báo cáo tổng hợp | Dashboard hiển thị đúng tổng thu, tổng chi, số dư theo kỳ; tổng hợp giao dịch gần đây và tình trạng từng ngân sách khi dữ liệu thay đổi |
| D06 | Tài liệu demo, hạ tầng và kiểm thử | Có sơ đồ hạ tầng demo, yêu cầu môi trường, hướng dẫn cài đặt/chạy, tài khoản và dữ liệu mẫu, danh sách kịch bản kiểm thử chính, kết quả kiểm thử cơ bản và hướng dẫn trình diễn |
| D07 | Dự đoán và đánh giá độ chính xác | Web hiển thị dự đoán tổng chi tiêu tháng tiếp theo của cả hai phương pháp; báo cáo so sánh trung bình trượt và trung bình trượt có trọng số bằng MAE/RMSE trên dữ liệu kiểm thử theo thứ tự thời gian |

## Trong phạm vi (In-Scope)

- **Quản lý người dùng:** Tạo hoặc sử dụng tài khoản demo; đăng nhập/đăng xuất cơ bản nhằm phân biệt dữ liệu theo người dùng trong môi trường thử nghiệm.
- **Quản lý giao dịch:** Thêm, xem, sửa và xóa giao dịch thu/chi; bắt buộc nhập loại giao dịch, ngày, số tiền và danh mục; ghi chú là trường tùy chọn.
- **Quản lý danh mục:** Cung cấp danh mục mẫu cho thu/chi; cho phép người dùng thêm danh mục cá nhân với tên hiển thị rõ ràng.
- **Thiết lập ngân sách:** Tạo và cập nhật ngân sách theo tháng, danh mục hoặc tổ hợp tháng/danh mục phù hợp với phạm vi ứng dụng.
- **Tính toán tài chính:** Tính tổng thu, tổng chi, số dư theo kỳ; tính tổng chi đã sử dụng, phần trăm sử dụng và phần còn lại của ngân sách.
- **Cảnh báo:** Hiển thị trạng thái an toàn, gần đạt ngưỡng và vượt ngân sách dựa trên ngưỡng do người dùng hoặc ứng dụng cấu hình.
- **Báo cáo cơ bản:** Cung cấp Dashboard tổng hợp, danh sách giao dịch gần đây và tình trạng ngân sách theo dữ liệu hiện tại.
- **Trải nghiệm sử dụng:** Giao diện web responsive cơ bản, dễ thao tác bằng chuột/bàn phím trên máy tính và hiển thị hợp lý trên thiết bị di động.
- **Dữ liệu và trình diễn:** Chuẩn bị dữ liệu mẫu, tài khoản demo, luồng thao tác minh họa và bản ứng dụng chạy được trong môi trường của nhóm.
- **Dự đoán chi tiêu:** Tổng hợp chi tiêu theo tháng; dùng trung bình trượt và trung bình trượt có trọng số (`1:2:3` từ tháng cũ nhất đến mới nhất) với cửa sổ 3 tháng gần nhất; hiển thị kết quả của cả hai phương pháp trên ứng dụng. Bộ dữ liệu đánh giá có tối thiểu 12 tháng liên tiếp và tập kiểm thử gồm 3 tháng cuối, giữ nguyên thứ tự thời gian.
- **Đánh giá độ chính xác:** Tính MAE và RMSE cho các tháng kiểm thử; báo cáo phương pháp, dữ liệu, cách chia tập và kết quả. Không đặt ngưỡng chính xác chung khi chưa có kết quả thực nghiệm.
- **Chất lượng và hồ sơ:** Viết kịch bản kiểm thử cho luồng chính, ghi nhận kết quả kiểm thử cơ bản, hướng dẫn cài đặt/sử dụng và báo cáo đồ án.
- **Công việc liên quan:** Thực hiện các gói WBS `1.1`–`1.5`, bao gồm phân tích, thiết kế, phát triển, kiểm thử, đóng gói và bàn giao hồ sơ.
- **Kiến trúc hạ tầng cơ bản:** Xây dựng hạ tầng demo gồm Frontend, Backend/API, cơ sở dữ liệu và cấu hình chạy ứng dụng trên máy nội bộ hoặc máy chủ nội bộ của nhóm.

### Phân loại ưu tiên xây dựng ứng dụng (MoSCoW — Must Have bắt buộc)

| Mức ưu tiên | Hạng mục | Nội dung bắt buộc đối với sản phẩm ứng dụng |
| :--- | :--- | :--- |
| **Must Have** *(Chức năng cốt lõi)* | Lõi nghiệp vụ ứng dụng (`FR-01`–`FR-06`) | Đăng nhập/tài khoản demo; CRUD giao dịch Thu–Chi; quản lý danh mục; tự động tính tổng thu/chi, số dư & Dashboard; thiết lập hạn mức ngân sách; cảnh báo khi đạt ngưỡng hoặc vượt ngân sách. |
| **Must Have** *(Nghiên cứu và chức năng dự đoán)* | Dự đoán & đánh giá (`FR-10`–`FR-11`) | Dự đoán tổng chi tháng kế tiếp bằng trung bình trượt và trung bình trượt có trọng số; hiển thị dự đoán trên web và so sánh độ chính xác bằng MAE/RMSE trên các tháng kiểm thử theo thời gian. |
| **Must Have** *(Tạo nên ứng dụng — `APP-01`–`APP-07`)* | Kiến trúc, CSDL & Giao diện | Thiết kế kiến trúc hệ thống, mô hình CSDL (`users`, `categories`, `transactions`, `budgets`, `alerts`) và giao diện UI/UX, gồm khu vực hiển thị dự đoán. |
| **Must Have** *(Tạo nên ứng dụng — `APP-01`–`APP-07`)* | Backend/API & Frontend | Xây dựng Backend/REST API xử lý nghiệp vụ, tổng hợp chi theo tháng và hai phương pháp dự đoán; Frontend web kết nối CSDL bền vững và hiển thị kết quả. |
| **Must Have** *(Tạo nên ứng dụng — `APP-01`–`APP-07`)* | Kiểm thử & Triển khai chạy được | Chuẩn bị dữ liệu mẫu tối thiểu 12 tháng, tài khoản demo, kịch bản kiểm thử chức năng/dự đoán, kết quả MAE/RMSE và hướng dẫn chạy (`README.md`). |
| **Should Have** | Trải nghiệm & phân tích bổ trợ (`FR-07`) | Tìm kiếm, lọc giao dịch theo nhiều tiêu chí (thời gian, danh mục, loại) và biểu đồ cơ cấu chi tiêu trực quan. |
| **Could Have** | Tiện ích mở rộng (`FR-08`) | Xuất báo cáo tổng hợp tháng cơ bản (nếu còn thời gian sau khi hoàn thiện toàn bộ nhóm *Must Have*). |
| **Won't Have** | Ngoài phạm vi (`FR-09`) | Liên kết ngân hàng/ví điện tử thật, quét hóa đơn AI/OCR, mô hình AI/ML phức tạp, giao dịch tiền thật (thuộc *Out-of-Scope*). |

## Kiến trúc hạ tầng trong phạm vi

### 1. Thành phần hạ tầng

| Thành phần | Phạm vi triển khai | Yêu cầu cơ bản |
| :--- | :--- | :--- |
| Frontend | Ứng dụng web chạy trên trình duyệt | Giao diện đăng nhập, quản lý giao dịch, danh mục, ngân sách, cảnh báo, Dashboard và kết quả dự đoán |
| Backend/API | Máy chủ ứng dụng nội bộ hoặc máy local | Xử lý xác thực demo, nghiệp vụ thu chi/ngân sách, tổng hợp chi theo tháng, tính dự đoán và cung cấp API cho Frontend |
| Cơ sở dữ liệu | Cơ sở dữ liệu local hoặc embedded trong môi trường demo | Lưu tài khoản demo, danh mục, giao dịch, ngân sách và trạng thái cảnh báo |
| Web server/runtime | Runtime và web server cần thiết để chạy ứng dụng | Cấu hình port, môi trường chạy và hướng dẫn khởi động rõ ràng |
| Dữ liệu demo | Dữ liệu mẫu được nhóm chuẩn bị | Dữ liệu người dùng demo, giao dịch tạo tối thiểu 12 tháng chi tiêu liên tiếp, danh mục và ngân sách để kiểm thử/trình diễn |
| Công cụ phát triển | Công cụ lập trình, quản lý mã nguồn và kiểm thử | Sử dụng công cụ phổ biến, miễn phí hoặc open-source khi có thể |
| Tài liệu triển khai | Hướng dẫn cài đặt và vận hành cơ bản | Mô tả môi trường, các lệnh cài đặt/chạy, tài khoản demo và cách khởi tạo dữ liệu |

### 2. Luồng triển khai và dữ liệu

```text
Người dùng
   |
   v
Trình duyệt -> Frontend web -> Backend/API -> Cơ sở dữ liệu
                                      |
                                      v
                    Tính ngân sách, cảnh báo và dự đoán
                                      |
                                      v
                             Kết quả trả về Frontend
```

- Frontend tiếp nhận thao tác và hiển thị dữ liệu cho người dùng.
- Backend/API thực hiện xác thực demo, kiểm tra dữ liệu đầu vào, truy xuất và cập nhật cơ sở dữ liệu.
- Cơ sở dữ liệu lưu dữ liệu theo từng tài khoản demo và theo danh mục/giai đoạn ngân sách.
- Backend tính tổng thu, tổng chi, số dư, phần trăm sử dụng ngân sách và trạng thái cảnh báo.
- Backend tổng hợp khoản chi theo tháng và tính dự đoán bằng hai phương pháp đã chọn; nhóm đánh giá MAE/RMSE riêng trên dữ liệu kiểm thử theo thời gian.
- Mọi thay đổi giao dịch có thể làm thay đổi tổng hợp Dashboard và trạng thái cảnh báo.

### 3. Môi trường dự án

| Môi trường | Mục đích | Yêu cầu |
| :--- | :--- | :--- |
| Môi trường phát triển | Lập trình, kiểm tra từng chức năng | Thành viên có runtime/IDE và cấu hình cài đặt thống nhất |
| Môi trường kiểm thử | Chạy test case, phát hiện và ghi nhận lỗi | Dữ liệu demo có thể reset/làm mới; kết quả test được ghi lại |
| Môi trường demo | Trình bày sản phẩm trước giảng viên/nhóm đánh giá | Khởi động ổn định, có tài khoản demo và dữ liệu hoàn chỉnh |

### 4. Yêu cầu hạ tầng phi chức năng cơ bản

- Có hướng dẫn cài đặt và chạy ứng dụng bằng các lệnh rõ ràng.
- Ứng dụng có thể khởi động lại sau khi thực hiện theo hướng dẫn trong tài liệu.
- Dữ liệu demo được tách khỏi cấu hình mã nguồn; có thể nạp lại để phục vụ kiểm thử.
- Các biến môi trường nhạy cảm giả lập như khóa, mật khẩu và thông tin cấu hình phải được lưu an toàn ở mức demo, không hard-code trong tài liệu công khai.
- Hệ thống có xử lý lỗi cơ bản tại API và thông báo người dùng phù hợp khi dữ liệu đầu vào không hợp lệ.
- Dữ liệu giao dịch không được làm sai lệch khi thêm, sửa hoặc xóa trong một tài khoản demo.
- Thời gian phản hồi chức năng cốt lõi đủ nhanh để sử dụng trong buổi demo nội bộ.
- Không yêu cầu môi trường nhiều máy chủ, cân bằng tải hoặc độ sẵn sàng 24/7.

### 5. Sao lưu, bảo mật và vận hành ở mức demo

- Trước buổi demo, nhóm thực hiện sao lưu hoặc xuất dữ liệu mẫu để có thể khôi phục tình trạng ban đầu.
- Tài khoản demo chỉ dùng cho mục đích học tập; không lưu mật khẩu ngân hàng hoặc thông tin tài chính thật.
- Ứng dụng không cam kết bảo mật cấp sản xuất, mã hóa dữ liệu chuyên sâu, kiểm soát truy cập doanh nghiệp hoặc tuân thủ tài chính.
- Nếu nhóm sử dụng máy chủ nội bộ, chỉ mở port cần thiết cho demo và cấu hình trong phạm vi mạng được phê duyệt.
- Nhật ký lỗi hoặc log vận hành cơ bản có thể được ghi để hỗ trợ kiểm thử và sửa lỗi trong học phần.

## Ngoài phạm vi (Out-of-Scope)

- Tích hợp trực tiếp hoặc đồng bộ giao dịch với tài khoản ngân hàng, thẻ, ví điện tử và cổng thanh toán.
- Quét hóa đơn bằng AI/OCR, trích xuất hóa đơn tự động hoặc nhận diện chứng từ.
- Dự đoán bằng mô hình AI/ML phức tạp (deep learning, huấn luyện mô hình quy mô lớn), tư vấn đầu tư và đề xuất tài chính tự động.
- Thực hiện giao dịch tài chính, thanh toán, chuyển khoản, rút tiền hoặc nạp tiền thật.
- Hỗ trợ thuế, kế toán doanh nghiệp, kiểm toán, hóa đơn VAT và lập báo cáo tài chính chuyên sâu.
- Chia sẻ sổ thu chi, phối hợp nhóm, tạo nhóm gia đình hoặc phân quyền tài chính nhiều người.
- Ứng dụng native cho iOS/Android, ứng dụng desktop hoặc phát hành trên cửa hàng ứng dụng.
- Tính năng vận hành production nâng cao: cân bằng tải, sao lưu tự động, giám sát 24/7, SLA thương mại hoặc bảo mật cấp ngân hàng.
- Kiến trúc microservices phức tạp, container orchestration, Kubernetes, service mesh và hạ tầng multi-region.
- Triển khai cloud bắt buộc, mua tên miền, mua chứng chỉ TLS thương mại, CDN hoặc dịch vụ hạ tầng trả phí.
- Pipeline CI/CD production, kiểm thử hiệu năng quy mô lớn, penetration test chuyên sâu và chứng nhận bảo mật.
- Disaster recovery tự động, hệ thống backup/restore doanh nghiệp và cam kết RTO/RPO.
- Chạy ứng dụng độc lập trên nhiều máy chủ hoặc hỗ trợ truy cập đồng thời quy mô lớn.
- Đảm bảo tuân thủ tài chính/chứng từ theo tiêu chuẩn thực tế; dữ liệu trong ứng dụng chỉ phục vụ học tập và trình diễn.
- Bổ sung đa ngôn ngữ, đa tiền tệ hoặc quy đổi tỷ giá theo thời gian thực ngoài quy mô của học phần.

## Giả định (Assumptions)

- Dữ liệu chi tiêu được người dùng tự nhập hoặc nạp qua bộ dữ liệu mẫu; không giả định dữ liệu thực từ các nguồn bên ngoài.
- Nhóm có thể tạo dữ liệu chi tiêu giả lập theo tháng tối thiểu 12 tháng để phát triển chức năng và đánh giá dự đoán; dữ liệu mẫu không đại diện cho toàn bộ sinh viên.
- Nhóm có đủ thời gian trong học kỳ để hoàn thiện prototype web, tài liệu, kiểm thử và trình diễn.
- Các thành viên thống nhất công nghệ, định dạng dữ liệu, quyền truy cập kho mã nguồn và quy ước đặt tên trước giai đoạn phát triển.
- Số tiền được xử lý bằng đơn vị tiền tệ giả định; không yêu cầu cập nhật tỷ giá hoặc quy đổi ngoại tệ.
- Người dùng biết được mục đích của ứng dụng là quản lý cá nhân cơ bản và chấp nhận cung cấp dữ liệu giả định.
- Chức năng demo không yêu cầu thông tin tài chính nhạy cảm, tài khoản ngân hàng thật hoặc thông tin cá nhân có giá trị.
- Môi trường demo có trình duyệt phổ biến, kết nối nội bộ để cài đặt và chạy dự án; không phụ thuộc dịch vụ trả phí bắt buộc.
- Các tài liệu, dữ liệu mẫu và kịch bản kiểm thử được lưu trữ đồng bộ trên kho của nhóm để mọi thành viên truy cập.
- Frontend, Backend/API và cơ sở dữ liệu có thể được triển khai trong cùng một máy local hoặc trên máy chủ nội bộ mà không cần hạ tầng cloud.
- Nhóm thống nhất công nghệ và phiên bản runtime trước khi triển khai để hạn chế sai lệch môi trường.
- Môi trường demo cho phép khởi động ứng dụng bằng cấu hình hoặc lệnh được mô tả trong tài liệu hướng dẫn.

## Ràng buộc (Constraints)

- **Thời gian:** Hoàn thành, rà soát và bàn giao theo lịch học phần, các mốc Task và ngày nộp do giảng viên công bố.
- **Nhân lực:** Nhóm gồm 4 thành viên; các vai trò PM, BA, Tech Lead và Dev/QA phải duy trì trách nhiệm và thời gian phản hồi phù hợp.
- **Công nghệ:** Ưu tiên công nghệ web phù hợp kinh nghiệm, dễ cài đặt, mở mã nguồn và chạy ổn định trong môi trường nội bộ.
- **Ngân sách:** Không yêu cầu dịch vụ trả phí bắt buộc; ưu tiên công cụ miễn phí hoặc open-source và tài nguyên do trường/nhóm cung cấp.
- **Dữ liệu:** Chỉ sử dụng dữ liệu demo hoặc dữ liệu do thành viên chủ động tạo; không thu thập thông tin tài chính nhạy cảm của người dùng thật.
- **Chất lượng:** Bàn giao prototype hoạt động và bộ kiểm thử cơ bản, không cam kết mức độ an ninh, hiệu năng hoặc độ sẵn sàng của hệ thống tài chính thực.
- **Đánh giá dự đoán:** MAE/RMSE được tính trên các tháng kiểm thử theo thứ tự thời gian; kết luận chỉ áp dụng cho dữ liệu thử nghiệm của nhóm, không cam kết độ chính xác cho mọi người dùng.
- **Tương thích:** Giao diện responsive cơ bản; không cam kết tương thích đầy đủ với mọi thiết bị, hệ điều hành hoặc phiên bản trình duyệt cũ.
- **Thay đổi:** Mọi thay đổi làm thêm, sửa hoặc bỏ gói công việc trong Baseline phải được ghi nhận bằng Change Request theo tài liệu `04_raci_va_kiem_soat_pham_vi.md`.
- **Hạ tầng:** Chỉ triển khai hạ tầng demo mức local/nội bộ; không sử dụng dịch vụ cloud, container orchestration hoặc network infrastructure phức tạp nếu chưa được phê duyệt.
- **Triển khai:** Ứng dụng phải có hướng dẫn cấu hình port, biến môi trường hoặc dữ liệu khởi tạo phù hợp để thành viên khác có thể chạy lại.
- **Tài nguyên:** Cấu hình server và cơ sở dữ liệu phải phù hợp máy nội bộ/hạ tầng nội bộ; không yêu cầu tăng cấu hình máy chủ hoặc thuê tài nguyên bổ sung.

## Tiêu chí chấp nhận chung

- Sản phẩm có thể chạy theo hướng dẫn và hiển thị đúng Dashboard với dữ liệu mẫu.
- Toàn bộ luồng CRUD giao dịch cơ bản hoạt động mà không làm sai tổng thu, tổng chi hoặc số dư.
- Ngân sách tính đúng số tiền đã sử dụng, phần trăm sử dụng và trạng thái cảnh báo khi chi tiêu thay đổi.
- Chức năng dự đoán chạy được trên bộ dữ liệu mẫu, hiển thị thông báo khi thiếu lịch sử; báo cáo ghi nhận MAE/RMSE và cách chia dữ liệu theo thời gian.
- Không có lỗi nghiêm trọng làm dừng luồng đăng nhập, ghi giao dịch, xem Dashboard hoặc trình diễn.
- Hạ tầng demo khởi động đầy đủ Frontend, Backend/API và cơ sở dữ liệu theo hướng dẫn không cần thao tác không được tài liệu hóa.
- Dữ liệu demo có thể khởi tạo lại hoặc khôi phục trạng thái ban đầu trước buổi kiểm thử/trình diễn.
- Các thành phần hạ tầng trong tài liệu phải có tác dụng rõ ràng và không tạo rủi ro triển khai vượt ngoài phạm vi học phần.
- Tài liệu quản lý và tài liệu demo trùng khớp với mã nguồn, WBS, RACI và kết quả kiểm thử hiện hành.
- Các tính năng ngoài phạm vi không được triển khai trừ khi có Change Request được phê duyệt.

## Phân công biên soạn

Người phụ trách chính: **Nguyễn Thùy Dương**.

## Trạng thái phối hợp nhóm

Các thành viên đã push đầy đủ những thay đổi của mình lên kho lưu trữ chung.
