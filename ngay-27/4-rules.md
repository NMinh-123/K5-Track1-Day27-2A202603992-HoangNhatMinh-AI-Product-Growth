# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Bài A · Keeply (B2C). Phản xạ sai hay gặp của B2C khi đèn đỏ là **đổ thêm quảng cáo** (hoặc giảm giá để kéo người mới che số xấu). Các vế KHÔNG THÌ dưới đây chặn đúng phản xạ đó ở từng chỉ số.

## Luật 1 · L3 ⏹
- NẾU: L3 (tỷ trọng người trả tiền dùng nặng, chi phí AI 28 ngày ≥ 53.000đ) > 11,6%
- TRONG: 2 lần đo tuần liên tiếp
- VÀ: có ≥ 300 người trả tiền đang có gói (dưới mức này 1–2 người nặng đã đổi tỷ lệ vài điểm %)
- THÌ: Dừng cho gói 99.000đ ghi không giới hạn: áp trần 20 giờ ghi âm/tháng từ kỳ gia hạn kế tiếp, gửi email báo trước cho đúng nhóm dùng nặng, và mở gói "Keeply Nặng" giá riêng cho người cần vượt trần.
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho toàn bộ người trả tiền (phạt 90% người dùng nhẹ đang có lãi) và không đổi mô hình rẻ hơn cho tất cả mọi người khi chưa đo chất lượng biên bản.

## Luật 2 · O3 ⏹
- NẾU: O3 (chi phí AI trung bình mỗi người trả tiền, 28 ngày) > 29.000đ
- TRONG: 2 lần đo tuần liên tiếp
- THÌ: Đóng băng mọi phát hành tính năng AI mới làm tăng số lượt gọi mô hình (tóm tắt lại, hỏi đáp trên biên bản …) cho tới khi O3 về ≤ 28.000đ; trong tuần đó chuyển bước nhận giọng nói của cuộc họp > 90 phút sang cấu hình rẻ hơn và so 20 biên bản trước/sau.
- KHÔNG THÌ: Không đổ thêm quảng cáo để "pha loãng" chi phí AI trung bình bằng người dùng mới (người mới vẫn trả cùng chi phí AI, chỉ làm số đẹp tạm thời).

## Luật 3 · O2 ⏹
- NẾU: O2 (CAC mỗi người trả tiền mới) > 426.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 50 người trả tiền mới (dưới mức này CAC tuần nhiễu theo vài người)
- THÌ: Cắt ngay các nhóm quảng cáo có CAC riêng > 426.000đ trong 2 tuần đó, giữ ngân sách tổng ở mức tuần trước, chuyển phần cắt sang nhóm quảng cáo có CAC ≤ 420.000đ.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo với lý do "chạy lớn thì CAC sẽ giảm" và không giảm giá gói tháng đầu để kéo chuyển đổi (giảm giá kéo dài hoàn vốn thêm).

## Luật 4 · G1
- NẾU: G1 (tỷ lệ rời bỏ tháng người trả tiền) > 5,6%
- TRONG: 2 tháng liên tiếp
- VÀ: mỗi tháng có ≥ 200 gói đang chạy đầu tháng
- THÌ: Gọi điện / nhắn phỏng vấn 15 người vừa huỷ trong tháng đó trong tuần kế tiếp, gắn khảo sát 1 câu lý do huỷ vào luồng huỷ trong app, và chia lý do theo L2 (có dùng ở tuần 4 hay không).
- KHÔNG THÌ: Không tăng chi quảng cáo để bù số người rời đi bằng người mới và không phát mã giảm giá giữ chân cho mọi người huỷ trước khi biết lý do.

## Luật 5 · G2 ⏹
- NẾU: G2 (hoàn vốn CAC) > 6,0 tháng
- TRONG: 1 tháng đóng sổ và tháng kế tiếp vẫn > 6,0 tháng
- THÌ: Đóng băng ngân sách quảng cáo trả phí ở mức tháng hiện tại (dừng mọi khoản tăng đã lên kế hoạch) cho tới khi G2 về ≤ 6,0 tháng; giao Growth chạy Luật 3 và Kỹ sư AI chạy Luật 2 theo chỉ số nào đang đỏ.
- KHÔNG THÌ: Không giảm giá gói 99.000đ để kéo thêm người trả tiền và không tăng ngân sách quảng cáo "để đạt quy mô" khi mỗi người mới đang lỗ quá 6 tháng.

## Guardrail

- Khi đẩy L2 (giữ chân tuần 4) hoặc L1 (kích hoạt) bằng tính năng AI mới hay nới quota miễn phí, O3 (chi phí AI mỗi người trả tiền) không được vượt 29.000đ và chi phí AI mỗi người dùng miễn phí không được vượt 2.500đ/tháng (Khối 1); vượt thì thay đổi đó không tính là thắng.
- Khi chạy Luật 1 hoặc Luật 2 để kéo chi phí AI xuống, G1 (rời bỏ tháng) không được vượt 5,6%; vượt thì hoàn lại thay đổi về trần / mô hình.
