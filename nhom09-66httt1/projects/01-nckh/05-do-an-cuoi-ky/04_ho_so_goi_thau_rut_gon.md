<!-- HƯỚNG DẪN ĐIỀN VÀ RÀ SOÁT — Nguyễn Văn Đạt (Tech Lead / Procurement)
- Phần 1: Đối chiếu giá gói thầu với BAC Tệp 02 và thời gian với Tệp 01. Hoàn thiện năng lực, TOR/SLA, hợp đồng, bảo đảm và thang 100 điểm.
- Kiểm tra căn cứ lựa chọn hình thức nhà thầu theo yêu cầu học phần.
- Phần 2: Chấm 3 nhà thầu, có 1 nhà thầu bị loại kỹ thuật; chỉ lấy Gmin trong nhóm đạt kỹ thuật. Kiểm tra điểm giá, điểm tổng hợp và kết luận.
-->

# 04. Hồ sơ Gói thầu CNTT Rút gọn (HSMT) và Chấm thầu Mẫu

- **Học phần:** CSE392 — Chương 10 (Quản lý Mua sắm & Đấu thầu Dự án CNTT)
- **Nhóm thực hiện:** Nhóm 09 (`nhom09-66httt1`) — Lớp `66HTTT1`
- **Người phụ trách chính:** Nguyễn Văn Đạt (`2451160755` — Tech Lead / Procurement)

---

## Phần 1. Hồ sơ mời thầu (HSMT) rút gọn cho đề tài

### 1.1. Thông tin chung gói thầu
- **Tên gói thầu:** *Thuê ngoài phát triển và kiểm thử prototype ứng dụng web quản lý chi tiêu, cảnh báo vượt ngân sách và đánh giá dự đoán chi tiêu cho sinh viên*.
- **Giá gói thầu:** **`55.000.000 VNĐ`** *(khớp 100% với `BAC` đã tính tại Tệp 02, đã bao gồm dự phòng `10%`)*.
- **Thời gian thực hiện hợp đồng:** **`80 ngày`** lịch *(khớp 100% với Đường găng `D_CP` tại Task 04)*.
- **Hình thức lựa chọn nhà thầu (theo Luật Đấu thầu 2023):** **Chào hàng cạnh tranh rút gọn** *(phù hợp với gói dịch vụ phần mềm quy mô nhỏ, yêu cầu kỹ thuật đã chuẩn hóa rõ ràng, giúp rút ngắn thời gian lựa chọn mà vẫn đảm bảo cạnh tranh về giá và chất lượng)*.
- **Loại hợp đồng:** **Hợp đồng trọn gói (Fixed-Price / Lump Sum)** *(phù hợp vì phạm vi `In-Scope` 19 gói WBS và tiêu chí nghiệm thu `D01`–`D07` đã được khóa chặt ở Task 01, hạn chế rủi ro phát sinh chi phí cho chủ đầu tư)*.

### 1.2. Yêu cầu năng lực và kinh nghiệm nhà thầu
- **Doanh thu bình quân hằng năm (3 năm gần nhất):** Tối thiểu `>= 100.000.000 VNĐ/năm` (hoặc tương đương tối thiểu 1.5 lần giá gói thầu).
- **Hợp đồng tương tự:** Có ít nhất **01 hợp đồng** triển khai ứng dụng web hoặc hệ thống quản lý thông tin quy mô `>= 30.000.000 VNĐ` đã nghiệm thu trong 3 năm gần đây.
- **Nhân sự chủ chốt tối thiểu (03 vị trí):**
  - `01` Quản trị dự án (PM): tối thiểu 1 năm kinh nghiệm quản lý dự án web.
  - `01` Kỹ sư lập trình Fullstack (Tech Lead): thành thạo thiết kế CSDL, REST API và Frontend responsive.
  - `01` Chuyên viên kiểm thử (QA/QC): có kinh nghiệm lập test case và kiểm thử theo ISO/IEC 25010.

### 1.3. Yêu cầu kỹ thuật (TOR) & Cam kết chất lượng (SLA)
- **Phân hệ bắt buộc bàn giao (kế thừa WBS `1.1`–`1.5`):**
  1. Phân hệ Xác thực demo & Quản lý danh mục Thu–Chi.
  2. Phân hệ Quản lý giao dịch Thu–Chi & Dashboard tổng hợp số dư.
  3. Phân hệ Thiết lập hạn mức ngân sách & Cảnh báo 3 mức (`80%`, `90%`, `100%`).
  4. Phân hệ Dự đoán chi tiêu (MA, WMA `1:2:3`) & Bảng đánh giá sai số `MAE/RMSE`.
  5. Hồ sơ tài liệu thiết kế, bộ test cases, dữ liệu mẫu `12 tháng` và `README.md` hướng dẫn chạy.
- **Cam kết mức dịch vụ (SLA — kế thừa Tệp 03):**
  - Thời gian phản hồi thao tác CRUD & Dashboard `<= 2.0 giây`; độ chính xác tính toán tài chính `100%`.
  - Giao diện responsive tốt trên Desktop & Mobile; mật khẩu được hash an toàn.

### 1.4. Điều khoản hợp đồng, Bảo đảm và Thang điểm kỹ thuật
- **Tiến độ thanh toán (3 đợt):**
  - Đợt 1 (`30%` = `16.500.000 VNĐ`): Sau khi ký hợp đồng và bàn giao tài liệu phân tích, thiết kế (`M1`–`M2`).
  - Đợt 2 (`40%` = `22.000.000 VNĐ`): Sau khi hoàn thành lập trình & tích hợp các phân hệ cốt lõi (`M3`).
  - Đợt 3 (`30%` = `16.500.000 VNĐ`): Sau khi nghiệm thu kiểm thử (`M4`), bàn giao đủ hồ sơ & demo (`M5`).
- **Bảo đảm dự thầu:** `1.5%` giá gói thầu (`825.000 VNĐ`).
- **Bảo đảm thực hiện hợp đồng:** `5%` giá hợp đồng (hoàn trả khi hết thời hạn bảo hành).
- **Bảo hành & Phạt chậm tiến độ:** Bảo hành miễn phí **12 tháng** sau nghiệm thu; phạt chậm tiến độ **`0.1%` giá trị hợp đồng/ngày** (tối đa `8%` tổng giá trị hợp đồng).
- **Thang 100 điểm đánh giá kỹ thuật (Ngưỡng đạt: `>= 75 / 100` điểm):**
  - Giải pháp kiến trúc, CSDL & API đáp ứng phân hệ (`35 điểm`).
  - Đáp ứng tiêu chí chất lượng ISO/IEC 25010 & SLA (`25 điểm`).
  - Kế hoạch tiến độ khớp `80 ngày` & nhân sự chủ chốt (`25 điểm`).
  - Phương án kiểm thử, bảo hành `12 tháng` & bàn giao tài liệu (`15 điểm`).

---

## Phần 2. Thực hành chấm thầu 3 nhà thầu (`NT-A`, `NT-B`, `NT-C`)

### 2.1. Phương pháp và công thức chấm thầu
- **Phương pháp:** Kết hợp giữa kỹ thuật và giá với tỷ trọng **`30% Kỹ thuật + 70% Giá`**.
- **Ngưỡng đạt kỹ thuật:** $\text{Đ}_{\text{KT}} \ge 75 / 100$. Nhà thầu có $\text{Đ}_{\text{KT}} < 75$ bị loại ngay ở vòng kỹ thuật và **không đưa vào tập xác định $G_{\min}$**.
- **Công thức tính điểm cho các nhà thầu đạt kỹ thuật:**
  $$\text{Đ}_{\text{Giá}, i} = \frac{G_{\min\text{ (đạt KT)}}}{G_i} \times 100 \qquad ; \qquad \text{Đ}_{\text{TH}, i} = 0.30 \cdot \text{Đ}_{\text{KT}, i} + 0.70 \cdot \text{Đ}_{\text{Giá}, i}$$

### 2.2. Bảng đánh giá kỹ thuật và tổng hợp xếp hạng 3 nhà thầu

| Tiêu chí đánh giá | Điểm tối đa | **NT-A** *(Công ty AlphaSoft)* | **NT-B** *(Công ty BetaTech)* | **NT-C** *(Công ty GammaDev)* |
| :--- | :---: | :---: | :---: | :---: |
| 1. Giải pháp kiến trúc, CSDL & phân hệ chức năng | `35` | 31 | 29 | 23 |
| 2. Đáp ứng ISO/IEC 25010 & SLA | `25` | 22 | 20 | 17 |
| 3. Tiến độ `80 ngày` & nhân sự chủ chốt | `25` | 22 | 21 | 18 |
| 4. Kiểm thử, bảo hành 12 tháng & bàn giao | `15` | 13 | 12 | 10 |
| **Tổng điểm kỹ thuật ($\text{Đ}_{\text{KT}}$)** | **`100`** | **`88`** | **`82`** | **`68`** |
| **Kết luận vòng kỹ thuật (`>= 75`)** | — | **Đạt** | **Đạt** | **Không đạt (Bị loại)** |
| **Giá dự thầu ($G_i$)** | — | `52.000.000 VNĐ` | **`50.000.000 VNĐ`** ($G_{\min}$) | `46.000.000 VNĐ` *(Loại)* |
| **Điểm Giá ($\text{Đ}_{\text{Giá}}$)** | `100` | $\frac{50}{52}\times 100 = \mathbf{96.15}$ | $\frac{50}{50}\times 100 = \mathbf{100.00}$ | *Không xét* |
| **Điểm Tổng hợp ($\text{Đ}_{\text{TH}}$)** | `100` | $0.30(88)+0.70(96.15) = \mathbf{93.71}$ | $0.30(82)+0.70(100.00) = \mathbf{94.60}$ | *Bị loại* |
| **Xếp hạng cuối cùng** | — | **Hạng 2** | **Hạng 1 (Trúng thầu)** | *Loại kỹ thuật* |

### 2.3. Kết luận lựa chọn nhà thầu
- **Nhà thầu `NT-C` (GammaDev)** dù chào giá thấp nhất (`46.000.000 VNĐ`) nhưng chỉ đạt **`68/100`** điểm kỹ thuật (`< 75`, thiếu giải pháp cảnh báo 3 mức và nhân sự QA chuyên trách), nên **bị loại ở vòng kỹ thuật** và không đưa vào công thức tính $G_{\min}$.
- Trong 2 nhà thầu đạt kỹ thuật (`NT-A` và `NT-B`), **`NT-B` (BetaTech)** có giá dự thầu thấp nhất hợp lệ ($G_{\min} = 50.000.000\text{ VNĐ} \le \text{Giá gói thầu } 55.000.000\text{ VNĐ}$) và đạt **Điểm tổng hợp cao nhất (`94.60 > 93.71`)**, nên được đề nghị **trúng thầu**.
