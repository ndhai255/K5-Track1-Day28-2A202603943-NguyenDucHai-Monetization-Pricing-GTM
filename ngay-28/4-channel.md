# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Có hai người cần gặp: phụ huynh (người dùng) và chủ trung tâm (người trả tiền). Kênh bán là để gặp **chủ trung tâm**.

## Pain moment

Đủ 3 phần.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 8h sáng thứ Hai, khi trung tâm mở cửa sau một cuối tuần (45% tin nhắn rơi vào 18h–23h và cuối tuần) |
| Khách đang làm gì | Chủ trung tâm (hoặc trưởng tư vấn) ngồi xem bảng tuyển sinh tuần trước, thấy hàng chục tin nhắn hỏi học phí từ tối thứ Bảy, Chủ nhật vẫn "chưa trả lời", và số lịch học thử tuần qua thấp hơn chỉ tiêu |
| Đang nhìn vào app, kênh nào | Màn hình quản lý học viên và tuyển sinh của EduManager trên máy tính văn phòng, cạnh đó là Zalo OA của trung tâm |

Với phụ huynh, khoảnh khắc là 21h30, vừa đón con đi học thêm về, nhắn Zalo OA của trung tâm hỏi "học phí lớp tiếng Anh cho bé lớp 5 bao nhiêu, bao giờ khai giảng?". Đó là chỗ sản phẩm chạy; còn 8h sáng thứ Hai là chỗ sản phẩm được bán.

## Điểm nhúng

- Sản phẩm nằm ở: Một nút "Bật trợ lý tư vấn buổi tối" trong module Tuyển sinh của EduManager (app trong marketplace của EduManager): bật xong thì trợ lý kết nối vào Zalo OA và fanpage của trung tâm, lịch học thử tự đổ về lịch học thử của EduManager, và sáng hôm sau chủ trung tâm thấy ngay trên màn hình đó "đêm qua trợ lý đã trả lời X cuộc, đặt Y lịch học thử". Không dùng website riêng, vì lúc 8h sáng thứ Hai chủ trung tâm mở EduManager chứ không mở một trang web lạ.

## Tiền nuôi kênh

Chép từ tab `channel`.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 11.550.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 444,2 USD | channel, B14 |
| Ngân sách CAC | 92.719.296đ (≈ 92,7 triệu) | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,7 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 52,7% (chia 30%) | channel, B18 |

Ngân sách CAC = 11.550.000đ × 66,9% × 12 tháng = 92,7 triệu, gấp 3,7 lần 25 triệu để chốt một trung tâm bằng người đi bán.

- Kết luận vùng chết: Doanh thu 444 USD/tháng một trung tâm nằm giữa vùng chết 50–1.000 USD (channel B24 báo "Trong vùng chết"): quá đắt để chủ trung tâm tự tìm, tự mua qua quảng cáo (PLG), còn sales-led tuy qua phép tính 12 tháng (3,7 lần, hoàn vốn 3,2 tháng, channel H5) nhưng bắt tôi ứng 25 triệu tiền mặt cho mỗi trung tâm trước khi thu đồng nào (10 trung tâm = 250 triệu, channel H9) và chỉ đúng nếu trung tâm ở đủ 12 tháng, điều tôi chưa có số nào chứng minh; nên tôi cần một kênh mà chi phí có khách chỉ phát sinh khi khách trả tiền.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: EduManager có sẵn 1.200 trung tâm và nằm đúng màn hình chủ trung tâm nhìn lúc 8h sáng thứ Hai; chia 30% là 3.465.000đ/tháng mỗi trung tâm, trả sau khi trung tâm trả tiền, không ứng trước 25 triệu; nhưng chia 30% mãi mãi thì biên còn 52,7% (dưới mục tiêu 60%, ngưỡng containment nhảy lên 82,8%) và tiền chia 12 tháng 41,6 triệu đắt hơn 25 triệu sales-led, nên tôi chỉ ký khi đàm phán được 30% ba tháng đầu rồi 10%: tiền chia năm đầu 20,8 triệu (0,83 lần chi phí sales-led) và biên từ tháng 4 là 63,2% (channel H13–H15); trần chấp nhận được là 17,2% chia đều mãi (price H13).
- Tên công ty đối tác: EduManager (tên giả trong đề bài A), phần mềm quản lý trung tâm đang có 1.200 trung tâm dùng.
- Đối tác được gì ngoài hoa hồng: Lịch học thử do trợ lý đặt tự đổ vào module Tuyển sinh của EduManager, nên EduManager có thêm dữ liệu tuyển sinh buổi tối và một tính năng AI để bán gói cao hơn, đối thủ của họ không có; trung tâm dùng trợ lý thì nhập liệu tuyển sinh trong EduManager nhiều hơn, khó bỏ EduManager hơn.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất nút "trợ lý buổi tối" mà các trung tâm đang bật (trung tâm sẽ hỏi EduManager vì sao tính năng biến mất), mất luồng lịch học thử tự đổ vào phần mềm của họ, và mất khoản chia doanh thu định kỳ (10% × 11,55 triệu ≈ 1,16 triệu/tháng mỗi trung tâm sau tháng 3). Nếu câu trả lời là "họ chẳng mất gì" sau 90 ngày, đó là tín hiệu tôi phải xây kênh khác.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 5 trung tâm pilot do EduManager giới thiệu; ký điều khoản chia 30% ba tháng đầu rồi 10%; ≥ 4/5 trung tâm có containment ≥ 65% sau 4 tuần | Nguyễn Đức Hải (founder) đi gặp từng chủ trung tâm, tự cấu hình bảng học phí và lịch lớp, đọc log mỗi sáng; đầu mối partnership bên EduManager | Thu: containment thật từng trung tâm, 20 lý do chuyển người hay gặp nhất, số lịch học thử đặt ngoài giờ, tỷ lệ retry thật (đang ước 8%), câu chủ trung tâm hỏi khi quyết định |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 30 trung tâm trả tiền tới ngày 90 (2,5% của 1.200 trung tâm EduManager); tỷ lệ kích hoạt trong 7 ngày sau khi bật ≥ 70% | Founder phụ trách quan hệ EduManager; 1 người onboarding (CSM) cài đặt cho mỗi trung tâm trong 2 ngày | Cơ chế: nút bật trong module Tuyển sinh + 2 buổi webinar EduManager gửi cho trung tâm tiếng Anh + câu chuyện số của 5 trung tâm pilot. Đèn báo sớm (Day 27): containment tuần của từng trung tâm (đèn vàng dưới 62%, đỏ dưới 57,9%), số trung tâm bật nhưng chưa có hội thoại sau 7 ngày, số ca chuyển người bị phàn nàn |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở rộng khi ≥ 25 trung tâm tiếng Anh giữ được 3 tháng liền, biên lãi gộp sau chia ≥ 60%, containment trung vị ≥ 65% | Founder quyết, có số từ dashboard tháng | Chưa đủ điều kiện thì ở lại trung tâm tiếng Anh, sửa containment. Đủ điều kiện mới thử ngách kế (trung tâm toán, kỹ năng) qua chính EduManager; không mở kênh thứ hai trước khi kênh này thắng |
