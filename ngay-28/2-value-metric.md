# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Cao ở mức "hội thoại hoàn thành": log Zalo OA / fanpage ghi rõ cuộc nào trợ lý tự trả lời xong, cuộc nào có cờ chuyển người, đếm tự động. Thấp ở mức "học viên đăng ký": 180 lịch học thử → 30% đăng ký, nhưng phụ huynh đăng ký còn vì giáo viên, buổi học thử, giá; không chứng minh được là nhờ trợ lý. Vì vậy chỉ đếm tới hội thoại hoàn thành. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Containment 70% theo eval và chạy thử của đề bài A: 2.100/3.000 cuộc trợ lý tự xong, 900 cuộc (30%) vẫn cần tư vấn viên (giảm giá, muốn gặp người, ca khó). Chưa đủ cao để bán như "thay hẳn tư vấn viên". |

## Hai sản phẩm thật để so

Đã mở trang giá và đọc trực tiếp ngày 15/12/2026.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | AI trả lời tin nhắn hỗ trợ khách, chuyển người khi không xử lý được | Một "outcome": khách xác nhận đã xong, hoặc không hỏi thêm sau câu trả lời của Fin, hoặc Fin hoàn tất một quy trình; mỗi hội thoại tính tối đa 1 lần; ca chuyển người mặc định không tính tiền | 0,99 USD / outcome (≈ 25.700đ ở tỷ giá 26.000), bản độc lập có cam kết tối thiểu theo tháng | https://www.intercom.com/pricing · định nghĩa: https://www.intercom.com/help/en/articles/8205718-fin-ai-agent-resolutions | 15/12/2026 |
| Zendesk AI agents | AI agent trả lời yêu cầu khách trong bộ Zendesk Suite, chuyển nhân viên khi cần | Một "automated resolution": yêu cầu được AI giải quyết xong, không chuyển nhân viên | 2,00 USD / resolution trả theo mức dùng; 1,50 USD / resolution nếu cam kết trước; gói Suite Team kèm 5, Suite Professional kèm 10 resolution / nhân viên / tháng | https://www.zendesk.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Outcome hẹp, tính theo hội thoại tư vấn hoàn thành (trợ lý trả lời xong, không chuyển tư vấn viên, phụ huynh không hỏi thêm trong 24 giờ), giá 5.500đ mỗi hội thoại; 900 cuộc chuyển người không thu tiền.
2. Attribution và autonomy, bằng chứng: attribution Trung bình (cao ở mức hội thoại hoàn thành vì log đếm được cờ chuyển người, thấp ở mức học viên đăng ký nên không bán theo đăng ký), autonomy Trung bình (containment 70% theo eval và chạy thử của đề bài A), nên đếm đúng thứ đo được chắc chắn là hội thoại hoàn thành chứ không đếm lịch học thử hay học viên đăng ký.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: ma trận ở ô Trung bình × Trung bình gợi ý usage hoặc hybrid, tôi lệch một chút sang outcome hẹp vì thị trường chatbot chăm sóc khách đã quen kiểu "chỉ trả khi AI xử lý xong" (Intercom 0,99 USD, Zendesk 1,50–2,00 USD mỗi resolution), và với chủ trung tâm, "không xong thì không mất tiền" dễ nói hơn đếm lượt; tranh chấp được chặn vì định nghĩa job đo bằng log, không dựa vào việc phụ huynh có đăng ký hay không.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Rủi ro còn lại là trung tâm ít tin nhắn (hạ tầng 1,2 triệu/tháng vẫn phải trả): hợp đồng ghi cam kết tối thiểu 1.000 hội thoại hoàn thành/tháng (5,5 triệu), xem lại sau tháng 1 khi có số thật.
