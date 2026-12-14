# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Bài A · Keeply. Số đầu vào lấy từ **Khối 1** của đề: giá 99.000đ/tháng · chi phí AI trung bình 28.000đ/người trả tiền/tháng · 10% người trả tiền dùng nặng nhất tốn 85.000đ/người/tháng · chi phí AI mỗi người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Khối 1 không có số nào suy ra được tỷ lệ kích hoạt và deck không có benchmark cho đúng định nghĩa "biên bản thật được mở trong 7 ngày", nên đo 2 cohort tuần rồi lấy làm mốc thay vì bịa. |
| L2 | Giữ chân tuần 4 của người trả tiền | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 19/01/2027 | Muốn nối L2 với ngưỡng rời bỏ G1 cần biết bao nhiêu % người không dùng ở tuần 4 sẽ huỷ, số này chỉ có sau khi đo; 2 cohort tuần thanh toán 15/12 và 22/12 đủ 28 ngày vào 19/01/2027. |
| L3 | Tỷ trọng người trả tiền dùng nặng | ≤ 10% | 10–11,6% | > 11,6% | TỰ TÍNH: xem phép tính L3 | Trên 11,6% người dùng nặng thì chi phí AI trung bình vượt 29.000đ và hoàn vốn CAC vượt 6 tháng; 10% là mức Khối 1 đang giả định, nên mọi mức trên đó là đang ăn vào phần đệm. |
| O1 | Chuyển đổi miễn phí → trả tiền trong 30 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 21/01/2027 | Không biết chi phí quảng cáo cho mỗi lượt đăng ký nên chưa suy ngược được chuyển đổi tối thiểu từ CAC; đo 2 cohort tuần (đủ 30 ngày vào 21/01/2027) rồi lấy làm mốc. |
| O2 | CAC mỗi người trả tiền mới | ≤ 420.000đ | 420.001–426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O2 | Với lãi gộp 71.000đ/người/tháng, CAC trên 426.000đ là hoàn vốn quá 6 tháng; xanh là đúng mức Khối 1 đang đạt. |
| O3 | Chi phí AI trung bình mỗi người trả tiền | ≤ 28.000đ | 28.001–29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O3 | Với CAC 420.000đ, muốn hoàn vốn ≤ 6 tháng thì lãi gộp phải ≥ 70.000đ, tức chi phí AI ≤ 29.000đ; chỉ còn 1.000đ đệm so với hôm nay. |
| G1 | Tỷ lệ rời bỏ tháng của người trả tiền | ≤ 5,6% | 5,6–12,2% | > 12,2% | TỰ TÍNH: xem phép tính G1 (xanh) · NGÀNH: RevenueCat State of Subscription Apps 2026, giữ chân năm của app AI 21,1% (TechCrunch đưa tin 10/03/2026) · kiểm tra 14/12/2026 (đỏ) | Xanh là mức tối đa để LTV/CAC ≥ 3; đỏ là khi Keeply rời bỏ nhanh hơn cả trung vị app AI (21,1% còn lại sau 12 tháng ≈ 12,2%/tháng), mức mà kinh tế đơn vị không thể cứu bằng tối ưu CAC. |
| G2 | Hoàn vốn CAC (tháng) | ≤ 5,92 tháng | 5,92–6,0 tháng | > 6,0 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu cứng của công ty trong Khối 1 và Khối 1 hôm nay chỉ đạt 5,92 tháng, nên vượt 6,0 là trượt mục tiêu, không có vùng "gần đạt". |

## Phép tính TỰ TÍNH

### L3

- Nhóm dùng nặng (10%) tốn 85.000đ; trung bình chung 28.000đ (Khối 1).
- Chi phí trung bình nhóm nhẹ = (28.000 − 0,1 × 85.000) ÷ 0,9 = 19.500 ÷ 0,9 ≈ 21.667đ.
- Chi phí trung bình theo tỷ trọng nặng s = 21.667 + s × (85.000 − 21.667) = 21.667 + s × 63.333.
- Trần chi phí AI để hoàn vốn ≤ 6 tháng là 29.000đ (xem O3): 21.667 + s × 63.333 ≤ 29.000 → s ≤ 7.333 ÷ 63.333 ≈ 0,116 = 11,6%.
- Mốc "dùng nặng" trong định nghĩa: (21.667 + 85.000) ÷ 2 ≈ 53.333 → làm tròn xuống 53.000đ/28 ngày, nằm giữa hai nhóm để tách đúng nhóm nặng của Khối 1.
- Giả định cần kiểm khi có số: nhóm nặng vẫn trung bình ≈ 85.000đ; nếu nhóm nặng tốn hơn thì trần 11,6% phải hạ xuống.

### O2

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ.
- Hoàn vốn ≤ 6 tháng → CAC ≤ 6 × 71.000 = 426.000đ.
- Hôm nay CAC = 420.000đ → hoàn vốn = 420.000 ÷ 71.000 ≈ 5,92 tháng, chỉ còn 6.000đ đệm.

### O3

- Hoàn vốn ≤ 6 tháng với CAC 420.000đ → lãi gộp mỗi người trả tiền ≥ 420.000 ÷ 6 = 70.000đ/tháng.
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ/người trả tiền/tháng.
- Hôm nay 28.000đ → đệm = 29.000 − 28.000 = 1.000đ (≈ 3,6% chi phí hiện tại).

### G1

- LTV/CAC ≥ 3 → LTV ≥ 3 × 420.000 = 1.260.000đ.
- LTV = lãi gộp tháng ÷ tỷ lệ rời bỏ tháng = 71.000 ÷ c.
- 71.000 ÷ c ≥ 1.260.000 → c ≤ 71.000 ÷ 1.260.000 ≈ 0,0563 = 5,6%/tháng (khách phải ở lại ≥ 1.260.000 ÷ 71.000 ≈ 17,7 tháng).
- Mức đỏ (NGÀNH): còn 21,1% sau 12 tháng → rời bỏ tháng = 1 − 0,211^(1/12) ≈ 1 − 0,878 = 0,122 = 12,2%.
- LTV tính trên lãi gộp (đã trừ chi phí AI), không tính trên doanh thu.

### G2

- Hoàn vốn = CAC ÷ (giá − chi phí AI mỗi người trả tiền) = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → xanh ≤ 5,92 tháng là "đang đúng kế hoạch Khối 1".
- Mục tiêu công ty: ≤ 6,0 tháng → đỏ khi > 6,0.
- Vàng 5,92–6,0 tháng tương ứng CAC lên tới 426.000đ hoặc chi phí AI lên tới 29.000đ (xem O2, O3).
