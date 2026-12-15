# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh. Mọi số là tình huống giả định của đề bài A.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh: tự dựng kịch bản, kết nối Zalo OA và fanpage, trả lời tin nhắn 24/7. | Phần mềm (khoản "công cụ marketing / phần mềm" vài trăm nghìn đến vài triệu một tháng) | Quản lý marketing, thường phải xin thêm chủ trung tâm vì đây là khoản mới | Chatbot kịch bản giá rẻ (Fchat, Bizfly Chat), gói Zalo OA trả phí, ChatGPT 20 USD: toàn thứ rẻ hơn nhiều so với 11,55 triệu/tháng |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử trên Zalo OA và fanpage; ca khó chuyển lại tư vấn viên của trung tâm. | Nhân sự (quỹ lương ca tối và cuối tuần của bộ phận tư vấn tuyển sinh) | Chủ trung tâm / giám đốc trung tâm (người ký bảng lương), có ý kiến của trưởng bộ phận tư vấn tuyển sinh | 2 tư vấn viên ca tối, 9.000.000đ/người/tháng = 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B rơi vào túi nhân sự, nơi chủ trung tâm đang chi sẵn 18 triệu/tháng cho 2 tư vấn viên ca tối, nên giá 11,55 triệu/tháng được so với 18 triệu lương (rẻ hơn 36%) chứ không bị so với chatbot vài trăm nghìn ở túi phần mềm; người gật đầu là chủ trung tâm, người duy nhất thấy cả bảng lương lẫn số học viên đăng ký, và với họ đây là đổi một khoản chi đã có chứ không phải mở thêm khoản mới.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn trên Zalo OA và fanpage ngoài giờ hành chính (18h–23h và cuối tuần): học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử. 45% trong 3.000 cuộc/tháng rơi vào khung này. |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần của trung tâm; ngoài ca của họ (sau 23h, ngày lễ) thì không ai trả lời, tin nhắn chờ tới sáng. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng lương (2 × 9.000.000đ). Khách mất: mỗi tháng trung tâm tạo 180 lịch học thử, 30% đăng ký, học phí 6.000.000đ, tức mỗi lịch học thử đáng khoảng 1,8 triệu học phí; trả lời chậm qua đêm là phụ huynh nhắn sang trung tâm khác. |
| 4. Ai duyệt khoản đó | Chủ trung tâm / giám đốc trung tâm (ký quỹ lương bộ phận tư vấn tuyển sinh); trưởng bộ phận tư vấn đề xuất và chịu chỉ tiêu lịch học thử. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi học phí, ưu đãi đang chạy | Sản phẩm nhận | Bảng học phí nằm trong phần cache của prompt; trung tâm cập nhật bảng, trợ lý không tự đặt giá |
| Trả lời lịch khai giảng, lịch lớp, địa chỉ cơ sở | Sản phẩm nhận | Đọc từ lịch lớp trung tâm cập nhật |
| Hướng dẫn và gửi bài kiểm tra trình độ đầu vào | Sản phẩm nhận | Gửi link bài kiểm tra, không tự chấm hay xếp lớp |
| Đặt lịch học thử | Sản phẩm nhận | Chỉ đặt vào khung giờ trống trung tâm đã mở |
| Thương lượng giảm học phí, xin ngoại lệ | Vẫn để người | Trợ lý không có quyền hứa giảm giá |
| Phụ huynh muốn gặp người, phàn nàn, hoàn tiền | Vẫn để người | Chuyển tư vấn viên trung tâm kèm tóm tắt cuộc hội thoại (thuộc 30% ca chuyển) |
| Tư vấn lộ trình cho học viên có nhu cầu đặc biệt (IELTS gấp, trẻ khó học) | Vẫn để người | Ca khó, chuyển người |
| Gọi điện chăm sóc lại sau buổi học thử, chốt đăng ký | Vẫn để người | Việc ban ngày của tư vấn viên, ngoài phạm vi sản phẩm |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn hoàn thành, tức trợ lý trả lời xong mà không chuyển tư vấn viên, và sau câu trả lời cuối phụ huynh không nhắn hỏi thêm trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: một cuộc hội thoại tư vấn là đúng đơn vị việc tư vấn viên đang làm; chủ trung tâm đọc được "trợ lý đã tự xử lý 2.100 cuộc thay cho người" trong báo cáo. Một cuộc gồm 8 lượt gọi mô hình, nhưng khách không trả tiền theo lượt. |
| Đếm tự động được không? Đếm bằng gì? | Được: log hội thoại trên Zalo OA và fanpage có cờ "chuyển người" (handoff) và thời điểm tin nhắn cuối; job = hội thoại không có cờ chuyển người và không có tin nhắn mới của cùng phụ huynh trong 24 giờ. Không cần ai chấm tay. |
| Viết thành câu chặt được không? | Được, kiểu Intercom: "sau câu trả lời cuối của trợ lý, cuộc hội thoại không được chuyển tư vấn viên và phụ huynh không hỏi thêm trong 24 giờ". Đây cũng là mẫu số của Trạm 3 (cost B6 = 3.000 cuộc thử, B8 = 2.100 cuộc hoàn thành). |
