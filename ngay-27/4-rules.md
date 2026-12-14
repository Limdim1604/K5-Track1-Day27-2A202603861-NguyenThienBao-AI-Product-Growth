# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L2 ⏹
- NẾU: L2 (Giữ chân tuần 4) < 21%
- TRONG: 2 đợt đăng ký theo tuần (cohort) liên tiếp
- VÀ: mỗi đợt có ≥ 100 tài khoản đã kích hoạt
- THÌ: Dừng toàn bộ chiến dịch quảng cáo trả phí kéo người dùng mới ngay sáng thứ Hai và phỏng vấn trực tiếp 10 người dùng đã kích hoạt nhưng không quay lại ở tuần 4 để sửa điểm đứt gãy trong luồng ghi biên bản
- KHÔNG THÌ: Không đổ thêm ngân sách quảng cáo hoặc tung mã giảm giá kéo thêm lượt cài mới khi sản phẩm chưa giữ được thói quen họp tuần thứ 4

## Luật 2 · O1 ⏹
- NẾU: O1 (Tỷ lệ chuyển đổi Free → Paid D30) < 2,2%
- TRONG: 2 tuần liên tiếp (đo trên đợt đăng ký đủ 30 ngày)
- VÀ: mỗi đợt có ≥ 200 tài khoản miễn phí mới
- THÌ: Cắt giảm 50% ngân sách quảng cáo nhắm tệp miễn phí ngay sáng thứ Hai và hạ giới hạn gói miễn phí từ 3 xuống 2 cuộc họp/tháng để đưa điểm nâng cấp xuất hiện sớm hơn
- KHÔNG THÌ: Không mở rộng thêm số cuộc họp miễn phí hoặc tặng thêm tháng dùng thử miễn phí để cố kéo tăng lượng đăng ký

## Luật 3 · O2
- NẾU: O2 (Chi phí AI trung bình mỗi người trả tiền quy đổi tháng) > 39.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: số tài khoản trả phí hoạt động ≥ 50 người
- THÌ: Chuyển tác vụ tóm tắt biên bản cơ bản sang mô hình LLM nhẹ hơn theo độ dài cuộc họp (model routing) và bật lọc khoảng lặng âm thanh trước khi gọi API STT ngay trong sprint tuần sau
- KHÔNG THÌ: Không tự ý hạ chất lượng mô hình đại trà khi chưa kiểm thử độ chính xác biên bản và không tăng giá gói đột ngột cho khách hàng đang trả tiền trong kỳ

## Luật 4 · O3 ⏹
- NẾU: O3 (Chi phí AI nhóm 10% dùng nặng nhất p90 quy đổi tháng) > 95.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm top 10% có ≥ 10 tài khoản trả phí
- THÌ: Đóng băng việc bán gói 99.000đ không giới hạn cho khách mới, áp dụng hạn mức sử dụng hợp lý (25 giờ ghi âm/tháng) cho gói chuẩn và tách riêng gói Pro 249.000đ/tháng cho nhóm dùng nặng
- KHÔNG THÌ: Không duy trì gói 99.000đ không giới hạn với kỳ vọng nhóm người dùng ít sẽ bù lỗ mãi cho nhóm top 10% dùng nặng

## Luật 5 · G1 ⏹
- NẾU: G1 (Tỷ lệ rời bỏ gói trả phí hàng tháng) > 8,5%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: có ≥ 100 tài khoản trả phí hoạt động đầu tháng
- THÌ: Đóng băng toàn bộ ngân sách tăng trưởng quảng cáo mới, gọi trực tiếp 15 khách hàng vừa hủy gói để xác định lý do rời bỏ chính và khắc phục xong lỗi số 1 trước khi mở lại quảng cáo
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù doanh thu bị hụt do churn và không giảm giá gói xuống dưới 99.000đ làm vỡ thêm biên lãi gộp

## Guardrail

- Khi tối ưu chi phí AI để kéo O2 xuống ≤ 29.000đ/tháng (bằng model routing hoặc lọc khoảng lặng audio), tỷ lệ giữ chân tuần 4 (L2) không được giảm quá 3 điểm phần trăm so với trung bình 4 tuần trước hoặc rơi xuống dưới 21%, và tỷ lệ người dùng bấm "tạo lại biên bản" không được vượt 15%; nếu vượt thì thay đổi tối ưu chi phí đó không tính là thắng và phải hoàn tác ngay.
