# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Từng cá nhân tự bấm thanh toán gói tháng 99.000đ trên app (qua cổng thanh toán / kho ứng dụng). Không có doanh nghiệp hay đối tác nào trả thay hay chia doanh thu.
- Ai dùng: Chính người trả tiền: cá nhân mở Keeply để ghi và đọc biên bản các cuộc họp của mình, nhịp tự nhiên là hằng tuần (theo lịch họp). Ngoài ra có người dùng gói miễn phí (3 cuộc họp/tháng) chưa trả tiền.
- Chạm người dùng cuối: Không có trung gian. Người dùng tự cài app, tự đăng ký tài khoản, nên Keeply sở hữu trực tiếp app, dữ liệu sự kiện, email/thông báo và thương hiệu trước mặt người dùng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính cá nhân người dùng (gói 99.000đ/tháng tự trả), người trả tiền và người mở app là một người, và chúng tôi chạm họ trực tiếp qua app và tài khoản của họ, không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ chỉ số B2C (theo nhóm của slide "Bộ chỉ số B2C / B2B / B2B2C": kích hoạt, giữ chân theo nhịp tự nhiên, chuyển đổi, rời bỏ, kinh tế đơn vị, chi phí AI). Vai: người vận hành Keeply, hỏi "số này nằm ở hệ thống nào". Chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt tuần đầu (tạo biên bản thật đầu tiên trong 7 ngày) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `meeting_recorded` (độ dài ghi âm) và `summary_opened` trong app, rồi đo 2 cohort tuần |
| Giữ chân tuần 4 của người trả tiền (giữ chân theo nhịp tuần) | Chưa đo được, làm được trong 2 tuần | Cùng sự kiện trên, nối với ngày thanh toán đầu từ cổng thanh toán; có số sau khi cohort đầu đủ 28 ngày |
| Chuyển đổi miễn phí → trả tiền trong 30 ngày | Chưa đo được, làm được trong 2 tuần | Nối bảng đăng ký tài khoản với cổng thanh toán theo `user_id`; cần chờ cohort đủ 30 ngày |
| CAC mỗi người trả tiền mới | Đo được hôm nay | Khối 1 (420.000đ); hằng tuần lấy chi quảng cáo từ trình quản lý quảng cáo ÷ người trả tiền mới từ cổng thanh toán |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng); hằng tuần lấy hoá đơn nhà cung cấp mô hình, gắn theo `user_id` qua log gọi API |
| Tỷ trọng người trả tiền dùng nặng | Đo được hôm nay | Khối 1 (10% dùng nặng, 85.000đ/người); hằng tuần từ log gọi API theo `user_id` |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng); log gọi API của tài khoản miễn phí |
| Tỷ lệ rời bỏ tháng của người trả tiền | Đo được hôm nay | Cổng thanh toán: số gói không gia hạn trong tháng ÷ số gói đang chạy đầu tháng |
| Hoàn vốn CAC (tháng) | Đo được hôm nay | Tính từ CAC và lãi gộp mỗi người trả tiền (Khối 1: 420.000 ÷ 71.000 ≈ 5,9 tháng) |
| LTV / CAC | Đo được hôm nay | Tính từ lãi gộp mỗi người trả tiền ÷ tỷ lệ rời bỏ tháng, chia CAC |
| Tỷ lệ người dùng nhắc tới / giới thiệu (viral, NPS) | Chưa biết cách đo | Chưa có cơ chế giới thiệu trong app, không biết người dùng mới đến từ truyền miệng hay từ quảng cáo; chưa có khảo sát |
| Lý do rời bỏ | Chưa biết cách đo | Khi huỷ qua kho ứng dụng thì Keeply không nhận được lý do; chưa có khảo sát huỷ |
