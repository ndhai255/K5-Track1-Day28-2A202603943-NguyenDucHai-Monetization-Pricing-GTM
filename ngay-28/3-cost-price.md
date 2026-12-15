# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price` (in bằng `python3 scripts/tom_tat.py`). Một khách = một trung tâm cỡ vừa, một tháng. Đơn vị tính tiền = một hội thoại tư vấn hoàn thành.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ / hội thoại hoàn thành | cost, B40 |
| Giá sàn (3 ×) | 5.462đ / hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ / hội thoại hoàn thành (theo nhân công: 12.600.000đ một tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% containment | price, B34 |
| Eval hiện tại | 70,0% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp một tháng (cost B32–B37): API 2.012.400đ (tính trên 3.000 cuộc **thử**, vì cuộc chuyển người vẫn tốn tiền mô hình) · retry 8% = 160.992đ · hạ tầng 1.200.000đ · HITL (QA đọc lại 5% × 3 phút) 450.000đ. Chia cho 2.100 cuộc hoàn thành thay vì 3.000 cuộc thử làm chi phí mỗi job tăng từ 1.274đ lên 1.821đ: chia nhầm thì thấp hơn thực tế 30% (cost B41).

Phép tính token có cache (cost B20, kiểm tay ở cost H7): ghi cache 4.000 × 1,25 + đọc cache 7 lượt × 4.000 × 0,10 + token mới 8 × 1.000 × 1,00 + đầu ra 8 × 250 × 5,00 = 25.800 USD / 1 triệu token = 0,0258 USD/cuộc, nhân tỷ giá 26.000 = 671đ.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm vẫn xử lý 900 ca chuyển người (giảm giá, muốn gặp người, ca khó) vì đó là phần "Vẫn để người" ở Trạm 1 và tôi bán theo hội thoại hoàn thành chứ không bán dịch vụ trọn gói, nên chỉ QA nội bộ 450.000đ nằm trong chi phí của tôi; nếu nhận cả ca chuyển (biến thể B, thêm 5.400.000đ/tháng) thì chi phí mỗi job thành 4.392đ, gấp 2,4 lần, và giá sàn 13.176đ vượt trần 6.000đ (cost H4–H6).

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công trần là 9,0–12,6 triệu/tháng (50–70% của 18 triệu lương 2 tư vấn viên), theo giá trị là 32,4–81,0 triệu/tháng (10–25% của 324 triệu học phí từ 180 lịch học thử × 30% × 6 triệu), chênh hơn 6 lần; tôi chọn nhân công vì chủ trung tâm tự kiểm được ngay bằng bảng lương, còn 324 triệu học phí họ không công nhận là nhờ chatbot (attribution thấp, Trạm 2), nên trần là 12,6 triệu/tháng = 6.000đ mỗi hội thoại hoàn thành và giá 5.500đ nằm trong hành lang 5.462–6.000đ.

Hành lang giá hẹp (sàn 5.462đ, trần 6.000đ, chỉ rộng 538đ): giá bán 5.500đ cho doanh thu 11.550.000đ/tháng, rẻ hơn 18 triệu lương ca tối 36%, biên lãi gộp 66,9% (trong khoảng 60–85%, không có dấu hiệu bỏ sót chi phí vì đã đủ 4 lớp).

## Ngưỡng sống còn

- Một câu: Ở biến thể A chi phí tháng cố định 3.823.392đ theo 3.000 cuộc thử còn doanh thu = 5.500đ × 3.000 × containment, nên biên ≥ 60% khi containment ≥ 3.823.392 ÷ (40% × 5.500 × 3.000) = 57,9%; eval hiện tại 70,0% nên dư 12,1 điểm, đủ an toàn nhưng không thừa: containment tụt về 60% thì biên còn 61,4%, về 50% thì còn 53,7% (price G5–I9), khi đó tôi tăng containment (thêm câu hỏi hay gặp vào bảng cache) trước khi tăng giá, vì giá đã sát trần 6.000đ.

Biến làm gãy mô hình không chỉ có containment: nếu chia 30% doanh thu cho đối tác (Trạm 4), ngưỡng containment để giữ 60% nhảy lên 82,8% (price H11). Đây là lý do Trạm 4 phải đàm phán tỷ lệ chia.
