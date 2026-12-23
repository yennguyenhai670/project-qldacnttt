# 02. Mạng công việc, Đường găng (CPM) và Xác suất hoàn thành (PERT-CPM)

## 1. Bảng tính CPM cho 100% gói WBS Cấp 3 (Đơn vị: ngày lịch)

- **Ngày 0 (`ES = 0`):** `05/12/2026` (`2026-12-05`)
- **Tổng thời lượng dự án (`T_dự án`):** `max(EF_i) = 80 ngày` (tương ứng ngày `23/02/2027`)

| Mã WBS | `D` (ngày) | Tiền nhiệm (`Loại/Lag`) | `ES` | `EF` | `LS` | `LF` | `TF` | `FF` | Găng (`TF=0`)? |
| :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1.1.1` | 10 | `—` | 0 | 10 | 0 | 10 | **0** | 0 | **Có** |
| `1.1.2` | 6 | `1.1.1 (SS+2)` | 2 | 8 | 2 | 8 | **0** | 0 | **Có** |
| `1.1.3` | 10 | `1.1.2 (FS-3)` | 5 | 15 | 5 | 15 | **0** | 0 | **Có** |
| `1.1.4` | 6 | `1.1.3 (SS+3)` | 8 | 14 | 27 | 33 | 19 | 0 | Không |
| `1.2.1` | 12 | `1.1.3 (FS-5)` | 10 | 22 | 10 | 22 | **0** | 0 | **Có** |
| `1.2.2` | 19 | `1.2.1 (SS+2)` | 12 | 31 | 12 | 31 | **0** | 0 | **Có** |
| `1.2.3` | 10 | `1.2.1 (SS+2)` | 12 | 22 | 25 | 35 | 13 | 0 | Không |
| `1.2.4` | 6 | `1.1.4 (FS)` | 14 | 20 | 33 | 39 | 19 | 7 | Không |
| `1.3.1` | 45 | `1.2.2 (SS+3)` | 15 | 60 | 15 | 60 | **0** | 0 | **Có** |
| `1.3.2` | 30 | `1.2.3 (SS+3)` | 15 | 45 | 28 | 58 | 13 | 4 | Không |
| `1.3.3` | 16 | `1.3.1 (SS+14)`, `1.3.2 (SS+10)` | 29 | 45 | 42 | 58 | 13 | 13 | Không |
| `1.3.4` | 14 | `1.2.4 (FS)`, `1.3.1 (SS+12)` | 27 | 41 | 39 | 53 | 12 | 0 | Không |
| `1.4.1` | 10 | `1.2.1 (FS)` | 22 | 32 | 38 | 48 | 16 | 16 | Không |
| `1.4.2` | 14 | `1.3.1 (FF+2)`, `1.3.2 (FF+4)`, `1.3.3 (SS+6)`, `1.4.1 (FS)` | 48 | 62 | 48 | 62 | **0** | 0 | **Có** |
| `1.4.3` | 7 | `1.4.2 (FF+3)` | 58 | 65 | 58 | 65 | **0** | 0 | **Có** |
| `1.4.4` | 10 | `1.3.4 (FS)` | 41 | 51 | 53 | 63 | 12 | 12 | Không |
| `1.5.1` | 7 | `1.4.3 (FS-3)` | 62 | 69 | 63 | 70 | 1 | 1 | Không |
| `1.5.2` | 7 | `1.4.3 (FS-2)`, `1.4.4 (FS)` | 63 | 70 | 63 | 70 | **0** | 0 | **Có** |
| `1.5.3` | 10 | `1.5.1 (FS)`, `1.5.2 (FS)` | 70 | 80 | 70 | 80 | **0** | 0 | **Có** |

### Tự kiểm tra số học CPM (19/19 dòng)
- [x] `EF_i = ES_i + D_i` và `LS_i = LF_i - D_i` đúng ở 100% các gói công việc.
- [x] `TF_i = LS_i - ES_i = LF_i - EF_i >= 0` ở tất cả các gói.
- [x] `0 <= FF_i <= TF_i` ở mọi gói (không có gói nào `FF > TF`).
- [x] `T_dự án = max(EF_i) = 80 ngày` khớp đúng với chuỗi đường găng liên tục từ `1.1.1` đến `1.5.3`.

---

## 2. Sơ đồ mạng PDM (Mermaid) và Bảng tổng hợp Đường găng

### 2.1. Sơ đồ mạng công việc PDM (tô nổi Đường găng màu đỏ)

```mermaid
flowchart LR
    W111["1.1.1 (10d)<br/>ES:0 EF:10 | TF:0"]:::crit -->|SS+2| W112["1.1.2 (6d)<br/>ES:2 EF:8 | TF:0"]:::crit
    W112 -->|FS-3| W113["1.1.3 (10d)<br/>ES:5 EF:15 | TF:0"]:::crit
    W113 -->|SS+3| W114["1.1.4 (6d)<br/>ES:8 EF:14 | TF:19"]
    W113 -->|FS-5| W121["1.2.1 (12d)<br/>ES:10 EF:22 | TF:0"]:::crit
    W114 -->|FS| W124["1.2.4 (6d)<br/>ES:14 EF:20 | TF:19"]
    W121 -->|SS+2| W122["1.2.2 (19d)<br/>ES:12 EF:31 | TF:0"]:::crit
    W121 -->|SS+2| W123["1.2.3 (10d)<br/>ES:12 EF:22 | TF:13"]
    W121 -->|FS| W141["1.4.1 (10d)<br/>ES:22 EF:32 | TF:16"]
    W122 -->|SS+3| W131["1.3.1 (45d)<br/>ES:15 EF:60 | TF:0"]:::crit
    W123 -->|SS+3| W132["1.3.2 (30d)<br/>ES:15 EF:45 | TF:13"]
    W124 -->|FS| W134["1.3.4 (14d)<br/>ES:27 EF:41 | TF:12"]
    W131 -->|SS+14| W133["1.3.3 (16d)<br/>ES:29 EF:45 | TF:13"]
    W132 -->|SS+10| W133
    W131 -->|SS+12| W134
    W131 -->|FF+2| W142["1.4.2 (14d)<br/>ES:48 EF:62 | TF:0"]:::crit
    W132 -->|FF+4| W142
    W133 -->|SS+6| W142
    W141 -->|FS| W142
    W134 -->|FS| W144["1.4.4 (10d)<br/>ES:41 EF:51 | TF:12"]
    W142 -->|FF+3| W143["1.4.3 (7d)<br/>ES:58 EF:65 | TF:0"]:::crit
    W143 -->|FS-3| W151["1.5.1 (7d)<br/>ES:62 EF:69 | TF:1"]
    W143 -->|FS-2| W152["1.5.2 (7d)<br/>ES:63 EF:70 | TF:0"]:::crit
    W144 -->|FS| W152
    W151 -->|FS| W153["1.5.3 (10d)<br/>ES:70 EF:80 | TF:0"]:::crit
    W152 -->|FS| W153

    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

### 2.2. Bảng tổng hợp Đường găng và nhánh cận găng (Near-Critical)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | `TF` nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng 1 (`CP1`)** | `1.1.1 → 1.1.2 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.1 → 1.4.2 → 1.4.3 → 1.5.2 → 1.5.3` | **80 ngày** | `0` | Không được phép trễ dù 1 ngày; gói `1.3.1` (`45d`) là nút thắt lớn nhất. |
| **Nhánh cận găng 1** | `... → 1.4.3 → 1.5.1 → 1.5.3` | 79 ngày | `1 ngày` | Rất dễ biến thành đường găng mới nếu viết README/hướng dẫn (`1.5.1`) chậm 2 ngày. |
| **Nhánh phụ trợ dự đoán** | `... → 1.3.4 → 1.4.4 → 1.5.2 → 1.5.3` | 68 ngày | `12 ngày` | Có đệm 12 ngày, an toàn nếu giữ đúng lịch dữ liệu 12 tháng. |

---

## 3. Kết hợp PERT + CPM: Tính xác suất hoàn thành (`Z-score`)

### 3.1. Quy đổi độ lệch chuẩn thời lượng (chỉ 10 gói trên Đường găng `CP`)

Công thức: $\sigma_{D,i} = \left(\dfrac{\sigma_{E,i}}{\text{Quỹ giờ khả dụng tuần}}\right) \times 7$

| Mã WBS (thuộc `CP`) | `E` (h) | $\sigma_E$ (h) | Quỹ giờ/tuần (h/w) | `D_i` (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma^2_{D,i}$ ($\text{ngày}^2$) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `1.1.1` | 8.00 | 0.67 | 6.00 | 10 | 0.78 | 0.61 |
| `1.1.2` | 10.00 | 1.00 | 12.00 | 6 | 0.58 | 0.34 |
| `1.1.3` | 8.00 | 0.67 | 6.00 | 10 | 0.78 | 0.61 |
| `1.2.1` | 10.00 | 1.00 | 6.00 | 12 | 1.17 | 1.36 |
| `1.2.2` | 16.00 | 1.33 | 6.00 | 19 | 1.55 | 2.41 |
| `1.3.1` | 38.00 | 3.33 | 6.00 | 45 | 3.89 | 15.09 |
| `1.4.2` | 12.00 | 1.33 | 6.00 | 14 | 1.55 | 2.41 |
| `1.4.3` | 12.00 | 1.67 | 12.00 | 7 | 0.97 | 0.95 |
| `1.5.2` | 6.00 | 0.67 | 6.00 | 7 | 0.78 | 0.61 |
| `1.5.3` | 8.00 | 0.67 | 6.00 | 10 | 0.78 | 0.61 |
| **Tổng trên `CP`** | **128.00** | — | — | **`D_CP = 80`** | — | **$\sum \sigma^2_{D,i} = 25.02$** |

*(Lưu ý: Chỉ cộng phương sai của 10 gói nằm trên Đường găng `CP`, không cộng phương sai của các gói ngoài đường găng.)*

### 3.2. Tính `Z-score` và kết luận khả thi tiến độ

| Thông số thống kê | Biểu thức thay số của nhóm | Kết quả |
| :--- | :--- | :---: |
| Tổng thời lượng Đường găng (`D_CP`) | `max(EF_i)` trên chuỗi `CP` | **80.00 ngày** |
| Tổng phương sai trên Đường găng | $\sum \sigma^2_{D,i}$ ($i \in CP$) | **25.02 $\text{ngày}^2$** |
| Độ lệch chuẩn Đường găng ($\sigma_{CP}$) | $\sqrt{25.02}$ | **5.00 ngày** |
| Hạn chót mục tiêu học phần (`T_mục tiêu`) | Từ `05/12/2026` đến `04/03/2027` | **89.00 ngày** |
| Chỉ số chuẩn hóa `Z` | $Z = \dfrac{89.00 - 80.00}{5.00}$ | **`+1.80`** |
| Xác suất hoàn thành đúng hạn $P(X \le 89)$ | Tra bảng phân phối chuẩn chuẩn hóa ($Z = +1.80$) | **`96.41%`** |
| **Kết luận hành động** | `Z = +1.80 >= +1.645` (`P = 96.41% >= 95%`) | **Đạt chuẩn khuyến nghị — Giữ làm Schedule Baseline** |
