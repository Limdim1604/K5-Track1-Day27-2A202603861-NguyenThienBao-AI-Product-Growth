# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Nguồn kinh tế đơn vị (Bài A · Keeply · Khối 1): Giá gói tháng `99.000đ` · Chi phí AI trung bình/người trả tiền `28.000đ/tháng` · Chi phí AI top 10% dùng nặng `85.000đ/tháng` · Chi phí AI mỗi người miễn phí `2.500đ/tháng` · CAC quảng cáo `420.000đ` · Mục tiêu `LTV/CAC ≥ 3`, `hoàn vốn CAC ≤ 6 tháng`.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu (D7 Activation) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có dữ liệu lịch sử cho hành vi xuất ≥ 2 biên bản thật ≥ 5 phút trong 7 ngày và chưa có benchmark ngành khớp định nghĩa này nên đo 2 chu kỳ đầu làm mốc chuẩn thay vì đoán |
| L2 | Giữ chân tuần 4 (W4 Retention) | ≥ 31% | 21% – < 31% | < 21% | NGÀNH: RevenueCat State of Subscription Apps (Productivity monthly retention 28,2%; AI app Year-1 median 21,1%, top quartile 30,7%) · kiểm tra 14/12/2026 | Dưới 21% rơi xuống dưới trung vị nhóm app AI đang chịu churn cao của RevenueCat nên cảnh báo mất thói quen họp hằng tuần, còn ≥ 31% tiệm cận top quartile app AI (30,7%) |
| O1 | Tỷ lệ chuyển đổi Free → Paid (D30 Conversion) | ≥ 5% | 2,2% – < 5% | < 2,2% | NGÀNH: RevenueCat State of Subscription Apps (Freemium D35 median 2,1%–2,2%) · kiểm tra 14/12/2026; TỰ TÍNH: xem phép tính O1 | Dưới 2,2% vừa thua trung vị Freemium của RevenueCat vừa đẩy chi phí AI nuôi nhóm miễn phí phân bổ vượt 22.000đ/người trả tiền khiến hoàn vốn CAC kéo dài trên 8,6 tháng |
| O2 | Chi phí AI trung bình mỗi người trả tiền (quy đổi tháng) | ≤ 29.000đ/tháng | 29.001đ – 39.000đ/tháng | > 39.000đ/tháng | TỰ TÍNH: xem phép tính O2 | Vượt 29.000đ/tháng thì lãi gộp tụt xuống dưới 70.000đ khiến hoàn vốn CAC 420.000đ vượt mục tiêu 6 tháng, còn vượt 39.000đ/tháng làm hoàn vốn giãn quá 7 tháng |
| O3 | Chi phí AI nhóm 10% dùng nặng nhất (p90 quy đổi tháng) | ≤ 69.000đ/tháng | 69.001đ – 95.000đ/tháng | > 95.000đ/tháng | TỰ TÍNH: xem phép tính O3 | Vượt 95.000đ/tháng thì nhóm 10% dùng nặng gần chạm giá gói 99.000đ (lãi gộp < 4.000đ/tháng) và kéo chi phí AI trung bình vượt trần 29.000đ, còn ≤ 69.000đ giữ biên lãi gộp tối thiểu 30% |
| G1 | Tỷ lệ rời bỏ gói trả phí hàng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng | 5,7% – 8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính G1 | Với lãi gộp 71.000đ/tháng và CAC 420.000đ từ Khối 1, churn phải ≤ 5,6%/tháng mới đạt LTV/CAC ≥ 3, còn vượt 8,5%/tháng đẩy LTV/CAC xuống dưới 2 |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | 6,1 – 7,5 tháng | > 7,5 tháng | TỰ TÍNH: xem phép tính G2 | Khối 1 đặt mục tiêu hoàn vốn CAC ≤ 6 tháng (hiện tại sát nút 5,9 tháng), nên vượt 7,5 tháng sẽ kẹt dòng tiền quảng cáo quá nửa vòng đời khách hàng |

## Phép tính TỰ TÍNH

### O1

- Khối 1: giá gói `99.000đ`, chi phí AI trung bình người trả tiền `28.000đ`, chi phí AI mỗi người miễn phí `2.500đ/tháng`, CAC `420.000đ`.
- Lãi gộp trực tiếp mỗi người trả tiền/tháng = `99.000 − 28.000 = 71.000đ`.
- Ở mức trung vị Freemium `2,2%` (RevenueCat): số người miễn phí trên 1 người trả tiền = `(1 − 0,022) ÷ 0,022 ≈ 44,45 người`.
- Giả sử chỉ 20% lượng người miễn phí tích lũy hoạt động trong tháng (`44,45 × 20% ≈ 8,89 người`), chi phí AI nuôi nhóm miễn phí phân bổ cho 1 người trả tiền = `8,89 × 2.500 ≈ 22.227đ/tháng`.
- Lãi gộp ròng sau trừ chi phí AI miễn phí = `71.000 − 22.227 = 48.773đ/tháng` → hoàn vốn CAC = `420.000 ÷ 48.773 ≈ 8,61 tháng` (phá vỡ mục tiêu `≤ 6 tháng`).
- Ở mức Xanh `5%`: số người miễn phí/người trả tiền = `(1 − 0,05) ÷ 0,05 = 19 người`; với 20% hoạt động (`3,8 người`), chi phí AI miễn phí phân bổ giảm còn `3,8 × 2.500 = 9.500đ/tháng`, có thể kiểm soát được bằng tối ưu chi phí AI và CAC.

### O2

- Khối 1: giá gói tháng = `99.000đ`, CAC = `420.000đ`, mục tiêu hoàn vốn CAC `≤ 6 tháng`.
- Lãi gộp tối thiểu mỗi người trả tiền/tháng để hoàn vốn trong 6 tháng = `420.000 ÷ 6 = 70.000đ/tháng`.
- Suy ra chi phí AI trung bình tối đa (mức Xanh) = `99.000 − 70.000 = 29.000đ/tháng` (mức hiện tại ở Khối 1 là `28.000đ`, chỉ còn biên đệm `1.000đ`).
- Ở mức Đỏ `> 39.000đ/tháng`: lãi gộp giảm còn `< 99.000 − 39.000 = 60.000đ/tháng` → thời gian hoàn vốn = `420.000 ÷ 60.000 = 7,0 tháng` (vượt mục tiêu 6 tháng hơn 1 tháng).

### O3

- Khối 1: giá gói tháng = `99.000đ`, top 10% người trả tiền dùng nặng đang tốn `85.000đ/tháng`, CAC = `420.000đ`.
- Lãi gộp hiện tại của nhóm 10% dùng nặng = `99.000 − 85.000 = 14.000đ/tháng` → thời gian hoàn vốn riêng nhóm này = `420.000 ÷ 14.000 = 30,0 tháng` (gấp 5 lần mục tiêu 6 tháng).
- Nếu p90 vượt `95.000đ/tháng` (Đỏ): lãi gộp nhóm dùng nặng tụt xuống `< 99.000 − 95.000 = 4.000đ/tháng` (tiệm cận lỗ trực tiếp ở `99.000đ`), đồng thời kéo chi phí AI trung bình tăng thêm ít nhất `10% × (95.000 − 85.000) = 1.000đ` lên `29.000đ/tháng` — chạm ngay trần đỏ/vàng của `O2`.
- Mức Xanh `≤ 69.000đ/tháng`: giữ biên lãi gộp tối thiểu `30%` cho nhóm dùng nặng (`(99.000 − 69.000) ÷ 99.000 = 30.000 ÷ 99.000 ≈ 30,3%`), tương đương kéo chi phí AI trung bình giảm được `10% × (85.000 − 69.000) = 1.600đ/người trả tiền`.

### G1

- Khối 1: giá gói `99.000đ`, chi phí AI trung bình `28.000đ/tháng`, CAC `420.000đ`, mục tiêu `LTV/CAC ≥ 3`.
- Lãi gộp mỗi người trả tiền/tháng = `99.000 − 28.000 = 71.000đ/tháng` (không tính LTV trên doanh thu 99.000đ vì phải trừ chi phí AI).
- LTV tối thiểu để đạt `LTV/CAC ≥ 3` = `3 × 420.000 = 1.260.000đ`.
- Số tháng ở lại trung bình tối thiểu = `1.260.000 ÷ 71.000 ≈ 17,75 tháng`.
- Suy ra Monthly Paid Churn tối đa (mức Xanh) = `71.000 ÷ 1.260.000 ≈ 5,63%` → chọn `≤ 5,6%/tháng`.
- Mức Đỏ (`LTV/CAC < 2`, tức `LTV < 2 × 420.000 = 840.000đ`): Monthly Paid Churn `> 71.000 ÷ 840.000 ≈ 8,45%` → chọn `> 8,5%/tháng`.

### G2

- Khối 1: CAC = `420.000đ`, giá gói = `99.000đ`, chi phí AI trung bình = `28.000đ/tháng`, mục tiêu công ty `hoàn vốn CAC ≤ 6 tháng`.
- Thời gian hoàn vốn hiện tại theo Khối 1 = `420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng` (sát mốc Xanh `≤ 6,0 tháng`).
- Mức Đỏ `> 7,5 tháng`: với churn trung bình ~6,5%–8% (vòng đời 12,5–15,4 tháng), hoàn vốn vượt `7,5 tháng` đồng nghĩa `LTV/CAC` rơi xuống `15 ÷ 7,5 = 2,0` hoặc thấp hơn, khóa chặt dòng tiền quảng cáo.
