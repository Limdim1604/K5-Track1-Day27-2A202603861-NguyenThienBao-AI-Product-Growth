# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách hàng cá nhân tự cài app và tự thanh toán gói tháng 99.000đ qua cổng thanh toán (không qua phòng mua hàng hay hợp đồng doanh nghiệp).
- Ai dùng: Chính khách hàng cá nhân đó tự mở app hằng tuần để ghi âm cuộc họp và tạo biên bản; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối trực tiếp tới người dùng cá nhân trên app, giữ trực tiếp tài khoản, lịch sử sử dụng, thanh toán và thương hiệu trước mặt họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ từng khách hàng cá nhân tự trả 99.000đ/tháng, người mở app ghi biên bản họp hằng tuần cũng chính là người trả tiền, và không có bên trung gian nào đứng giữa Keeply với người dùng cuối.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt tuần đầu (D7 Activation) | Chưa đo được, làm được trong 2 tuần | Cần gắn event `summary_exported` kèm điều kiện cuộc họp thật ≥ 5 phút trong hệ thống analytics (PostHog/Mixpanel) để tách khỏi lượt mở app thử |
| Giữ chân tuần 4 (W4 Retention) | Chưa đo được, làm được trong 2 tuần | Cần dựng bảng cohort theo tuần từ event `summary_exported` và chờ tích lũy đủ 4 tuần dữ liệu sạch theo nhịp họp tự nhiên |
| Tỷ lệ chuyển đổi Free → Paid (D30 Conversion) | Đo được hôm nay | Đối chiếu bảng đăng ký tài khoản mới trong DB với bảng giao dịch thành công trên cổng thanh toán (Stripe / App Store / Google Play) trong 30 ngày |
| Tỷ lệ rời bỏ gói trả phí hàng tháng (Monthly Paid Churn) | Đo được hôm nay | Báo cáo gia hạn và hủy gói hằng tháng từ cổng thanh toán (Stripe / RevenueCat) |
| Thời gian hoàn vốn CAC (CAC Payback) | Đo được hôm nay | Tính từ Khối 1 (CAC quảng cáo 420.000đ, giá 99.000đ, chi phí AI trung bình 28.000đ/tháng) và cập nhật hằng tháng từ báo cáo quảng cáo + hóa đơn API |
| Tỷ số LTV / CAC | Đo được hôm nay | Tính từ lãi gộp/người trả tiền, Monthly Paid Churn (cổng thanh toán) và CAC (báo cáo chi tiêu quảng cáo chia số khách trả phí mới) |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và log gọi API nhận giọng nói (STT) + LLM gắn theo `user_id` nhóm trả phí trên backend |
| Chi phí AI nhóm 10% dùng nặng nhất (p90) | Đo được hôm nay | Khối 1 (85.000đ/tháng) và truy vấn phân vị 90% chi phí token/phút audio theo `user_id` trả phí trong log billing nội bộ |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng) và tổng chi phí API của nhóm `plan = free` chia số người dùng miễn phí hoạt động trong tháng |
| Tỷ lệ biên bản AI ảo giác / sai ý chính (Hallucination Rate) | Chưa biết cách đo | Chưa biết cách đo chính xác ở quy mô lớn mà không xâm phạm quyền riêng tư cuộc họp của khách, vì hệ thống không có bản đối chiếu chuẩn (ground truth) cho nội dung họp thật |
