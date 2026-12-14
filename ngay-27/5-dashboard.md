# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân (Bài A)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 của người trả tiền · hiện chưa có số cho người trả tiền (W4 của mọi người đăng ký: Đợt 1 37%, Đợt 2 34%, Đợt 3 20%) · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu | Chưa có theo định nghĩa 7 ngày + mở biên bản; Khối 2 chỉ có "ghi xong ngày đầu" 4.080 ÷ 12.000 = 34% (cận dưới) | chưa có mốc | TỰ ĐO, mốc 29/12/2026 | O1 | XÁM |
| BÁO SỚM | L2 | Giữ chân tuần 4 của người trả tiền | Chưa có cho người trả tiền; W4 mọi người đăng ký 37% / 34% / 20%, Đợt 3 = 20 ÷ 37 ≈ 54% Đợt 1 | chưa có mốc | TỰ ĐO, mốc 19/01/2027 | G1 | XÁM |
| BÁO SỚM | L3 | Tỷ trọng người trả tiền dùng nặng | Khối 2 không có chi phí AI theo người | ≤ 10% / 10–11,6% / > 11,6% | TỰ TÍNH | O3 | XÁM |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền 30 ngày | Khối 2: 610 ÷ 12.000 ≈ 5,1% (không rõ cửa sổ 30 ngày) | chưa có mốc | TỰ ĐO, mốc 21/01/2027 | G2 | XÁM |
| VẬN HÀNH | O2 | CAC mỗi người trả tiền mới | Khối 2 không có chi quảng cáo | ≤ 420.000đ / 420.001–426.000đ / > 426.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI mỗi người trả tiền | Khối 2 không có hoá đơn AI | ≤ 28.000đ / 28.001–29.000đ / > 29.000đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Rời bỏ tháng người trả tiền | Chưa có kỳ gia hạn nào đóng sổ | ≤ 5,6% / 5,6–12,2% / > 12,2% | TỰ TÍNH + NGÀNH | | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC (tháng) | Cần O2 và O3 thực tế | ≤ 5,92 / 5,92–6,0 / > 6,0 tháng | TỰ TÍNH | | XÁM |

Ghi chú đọc số (không đổi ngưỡng đã commit): Khối 2 có 9.000 người miễn phí × 2.500đ = 22.500.000đ chi phí AI/tháng ÷ 610 người trả tiền ≈ 36.900đ mỗi người trả tiền, lớn hơn cả O3 (28.000đ). Định nghĩa G2 đã commit **không đếm** chi phí này; nếu đếm, hoàn vốn ≈ 420.000 ÷ (99.000 − 28.000 − 36.900) ≈ 12,3 tháng. Đây là lỗ hổng định nghĩa, ghi ở "Chưa đo được" để sửa ở chu kỳ sau, không sửa ngưỡng để lấy màu.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L3 > 11,6% TRONG 2 lần đo tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ dừng gói không giới hạn, áp trần 20 giờ ghi âm/tháng và mở gói "Keeply Nặng" KHÔNG THÌ: không tăng giá cho mọi người, không đổi mô hình rẻ cho tất cả khi chưa đo chất lượng.
2. ⏹ NẾU O3 > 29.000đ TRONG 2 lần đo tuần liên tiếp THÌ đóng băng tính năng AI mới tăng lượt gọi mô hình, chuyển cấu hình rẻ cho họp > 90 phút KHÔNG THÌ: không đổ thêm quảng cáo để pha loãng chi phí trung bình.
3. ⏹ NẾU O2 > 426.000đ TRONG 2 tuần liên tiếp VÀ ≥ 50 người trả tiền mới/tuần THÌ cắt các nhóm quảng cáo có CAC > 426.000đ, giữ ngân sách tổng KHÔNG THÌ: không tăng ngân sách "để CAC giảm", không giảm giá tháng đầu.
4. NẾU G1 > 5,6% TRONG 2 tháng liên tiếp VÀ ≥ 200 gói đầu tháng THÌ gọi phỏng vấn 15 người vừa huỷ, gắn khảo sát huỷ, chia lý do theo L2 KHÔNG THÌ: không tăng quảng cáo để bù người rời đi, không phát mã giảm giá giữ chân đại trà.
5. ⏹ NẾU G2 > 6,0 tháng TRONG 2 tháng đóng sổ liên tiếp THÌ đóng băng ngân sách quảng cáo ở mức hiện tại, chạy Luật 2 hoặc 3 theo chỉ số đỏ KHÔNG THÌ: không giảm giá 99.000đ, không tăng quảng cáo "để đạt quy mô".

- GUARDRAIL: Khi đẩy L1 / L2 bằng tính năng AI mới hay nới quota miễn phí, O3 không vượt 29.000đ và chi phí AI mỗi người miễn phí không vượt 2.500đ/tháng; khi chạy Luật 1–2 để cắt chi phí, G1 không vượt 5,6%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4, nhưng hôm nay chưa đủ điều kiện vì G1 chưa có kỳ gia hạn nào đóng sổ (XÁM). Đây là luật dự kiến chạy trước tiên vì Đợt 3 (sau chiến dịch quảng cáo lớn) chỉ còn 20% ghi biên bản ở W4, so với 37% của Đợt 1 (≈ 54%), và W6 vẫn rơi tiếp tới 13%. Người trả tiền đến từ đợt này có nguy cơ đẩy G1 vượt 5,6% ở kỳ gia hạn tháng 01 và 02/2027. Luật 1, 2, 3, 5 cần số chi phí AI và chi quảng cáo mà Khối 2 không có.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

Ngày 0 = 15/12/2026.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (14/01/2027) | L1 · Kích hoạt tuần đầu | Có mốc L1 từ ≥ 2 cohort tuần, mỗi cohort ≥ 1.000 tài khoản mới, đúng định nghĩa đã commit | File `cohort_L1_2026-12.csv` xuất từ bảng sự kiện `meeting_recorded` / `summary_opened`, kèm 1 trang ghi mốc | FIX: gắn lại 2 sự kiện trong 1 tuần và đo lại; chỉ FIX một lần |
| Ngày 60 (13/02/2027) | O3 · Chi phí AI mỗi người trả tiền | ≤ 29.000đ/tháng cho tháng 15/01–13/02/2027 | Hoá đơn nhà cung cấp mô hình tháng 01/2027 + log gọi API theo `user_id` ÷ số gói đang chạy từ cổng thanh toán | PIVOT: chuyển gói 99.000đ sang giá theo lượng dùng (gói gồm 10 giờ ghi âm, vượt tính thêm theo giờ) |
| Ngày 90 (15/03/2027) | G1 · Rời bỏ tháng người trả tiền | ≤ 5,6% ở tháng 02/2027 | Báo cáo gia hạn / huỷ tháng 02/2027 xuất từ cổng thanh toán | PIVOT: dừng thu người dùng bằng quảng cáo trả phí, chỉ giữ kênh có W4 ≥ mức Đợt 1; nếu G1 > 12,2% thì áp KILL CRITERIA |

- KILL CRITERIA: Nếu đến 15/03/2027 tỷ lệ rời bỏ tháng người trả tiền (G1) vẫn > 12,2% trong 2 tháng liên tiếp (01 và 02/2027), dừng toàn bộ chi quảng cáo và đóng gói trả phí Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt tuần đầu | Gắn sự kiện `meeting_recorded` (độ dài ghi âm) và `summary_opened`; đo 2 cohort tuần đăng ký | 29/12/2026 |
| L2 · Giữ chân tuần 4 của người trả tiền | Nối sự kiện ghi biên bản với ngày thanh toán đầu từ cổng thanh toán; Khối 2 chỉ có đường giữ chân của mọi người đăng ký, không tách người trả tiền | 19/01/2027 |
| L3 · Tỷ trọng người trả tiền dùng nặng | Gắn chi phí từng lượt gọi mô hình theo `user_id` trong log API | 28/12/2026 (sau 2 lần đo tuần) |
| O1 · Chuyển đổi miễn phí → trả tiền 30 ngày | Nối bảng đăng ký với cổng thanh toán theo `user_id`; con số 5,1% của Khối 2 không rõ cửa sổ thời gian | 21/01/2027 |
| O2 · CAC mỗi người trả tiền mới | Xuất chi quảng cáo theo tuần và theo nhóm quảng cáo từ trình quản lý quảng cáo | 28/12/2026 |
| O3 · Chi phí AI mỗi người trả tiền | Hoá đơn nhà cung cấp mô hình tách theo tài khoản trả tiền / miễn phí | 28/12/2026 |
| G1 · Rời bỏ tháng người trả tiền | Chờ kỳ gia hạn đầu tiên đóng sổ trên cổng thanh toán | 31/01/2027 |
| G2 · Hoàn vốn CAC | Cần O2 và O3 của cả tháng; chu kỳ sau thêm chi phí AI miễn phí mỗi người trả tiền vào định nghĩa (Khối 2 cho thấy ≈ 36.900đ) | 31/01/2027 |
