# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5). Khai thật: AI viết bản nháp của cả 5 file theo yêu cầu của tôi; tôi đọc lại, chịu trách nhiệm và quyết các điểm dưới đây.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply, chốt B2C theo ba câu hỏi | AI đề xuất, tôi đọc lại và giữ | Đối chiếu ba câu: người trả tiền = người dùng, không có trung gian; không có lý do chọn B2B2C |
| Bảng đo được / chưa đo được (Trạm 1) | AI nháp | Không có deck trong repo nên bảng dựng theo nhóm chỉ số B2C; cần đối chiếu lại slide "Bộ chỉ số" trên LMS. Giữ 2 dòng "Chưa biết cách đo" (giới thiệu, lý do huỷ) chứ không giấu |
| Chọn 8 chỉ số, phân tầng, viết `predicts` | AI nháp, tôi quyết | Kiểm mỗi chỉ số báo sớm có id đích và độ trễ; chuyển hoàn vốn CAC xuống tầng kết quả vì không báo trước được gì |
| Định nghĩa "dùng nặng" (L3) | AI | Từ chối bản đầu định nghĩa "10% dùng nhiều nhất" vì tỷ lệ đó luôn bằng 10%, đèn không bao giờ đổi màu; đổi sang mốc tuyệt đối 53.000đ/28 ngày |
| Ngưỡng TỰ TÍNH L3, O2, O3, G1, G2 | AI tính, tôi kiểm | Chạy lại từng phép bằng Python: 71.000 ÷ 1.260.000 = 5,63%; 99.000 − 420.000 ÷ 6 = 29.000; (29.000 − 21.667) ÷ 63.333 = 11,6%; 6 × 71.000 = 426.000; 420.000 ÷ 71.000 = 5,92 |
| Sửa ngưỡng xanh G2 từ 5,9 sang 5,92 tháng | AI tự phát hiện khi tính lại | Khối 1 cho 5,92 tháng, nghĩa là xanh ≤ 5,9 đã vàng ngay từ kế hoạch; sửa TRƯỚC khi commit ngưỡng |
| Benchmark NGÀNH cho G1 (đỏ) | AI tra web | Số 21,1% giữ chân năm của app AI lấy từ bài TechCrunch 10/03/2026 dẫn RevenueCat State of Subscription Apps 2026, chưa đối chiếu với file gốc RevenueCat hay deck; tự tính lại 1 − 0,211^(1/12) ≈ 12,2% |
| Ngưỡng L2 (đèn bật trước) | AI đề xuất, tôi quyết | Từ chối suy ngưỡng L2 từ giả định "50% người không dùng tuần 4 sẽ huỷ" vì con số đó bịa, không truy được nguồn; để TỰ ĐO có ngày |
| Không dùng "6,1% giữ chân tháng app AI" làm ngưỡng | AI | Loại vì số đó tính từ lượt cài, không cùng định nghĩa với người trả tiền của Keeply |
| 5 luật và vế KHÔNG THÌ | AI nháp, tôi soát | Soát từng vế THÌ bắt đầu bằng động từ, không có "xem xét"; KHÔNG THÌ chặn phản xạ B2C "đổ thêm quảng cáo" và giảm giá |
| Tô màu dashboard bằng Khối 2 | AI, tôi kiểm | Mở Khối 2 SAU commit ngưỡng 0d4b5ae; giữ cả 8 chỉ số XÁM vì Khối 2 không có số đúng định nghĩa; giữ nguyên ý định không sửa ngưỡng hay định nghĩa cho có màu |
| Phát hiện chi phí AI người dùng miễn phí | AI tính, tôi kiểm | 9.000 × 2.500 = 22.500.000đ ÷ 610 ≈ 36.885đ/người trả tiền; ghi thành lỗ hổng định nghĩa G2 ở "Chưa đo được", không đổi ngưỡng đã commit |
