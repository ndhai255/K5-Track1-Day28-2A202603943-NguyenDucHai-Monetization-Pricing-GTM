# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Người duyệt mua ở đây là chủ trung tâm; người hay hỏi các câu dưới là quản lý trung tâm và, khi đi qua EduManager, bộ phận đối tác của EduManager.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai, nên chúng tôi giới hạn chỗ nó được nói. Trợ lý chỉ trả lời học phí, ưu đãi, lịch khai giảng và lịch học thử từ bảng do trung tâm cập nhật (bảng này nằm sẵn trong mỗi lượt trả lời); câu nào không có trong bảng, câu xin giảm giá, phàn nàn hay muốn gặp người thì chuyển tư vấn viên kèm tóm tắt, không tự trả lời. Trợ lý không được hứa giảm giá hay cam kết xếp lớp. Mỗi tháng chúng tôi đọc lại 5% hội thoại (150 cuộc, 3 phút mỗi cuộc) và gửi danh sách câu trả lời sai cho trung tâm. Nếu trợ lý báo sai thông tin đang có trong bảng (ví dụ sai học phí), trung tâm áp giá đúng với phụ huynh, chúng tôi không tính tiền cuộc đó và báo cáo nguyên nhân trong 24 giờ. Trung tâm có nút tắt trợ lý ngay trong EduManager, tắt là mọi tin nhắn mới về lại tư vấn viên. Khoảng trống nói thật: hôm nay chúng tôi mới có số containment 70%, chưa đo riêng tỷ lệ trả lời sai thông tin; bộ đề đo việc này có deadline ở bảng dưới.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu của sản phẩm là tin nhắn Zalo OA và fanpage của phụ huynh: tên, số điện thoại, tuổi và trình độ của con, câu hỏi về học phí. Chúng tôi không dùng dữ liệu này để huấn luyện mô hình nào, của mình hay của nhà cung cấp: chỉ dùng nhà cung cấp mô hình có điều khoản không huấn luyện trên dữ liệu gửi qua API, và ghi tên nhà cung cấp, điều khoản đó vào phụ lục hợp đồng. Dữ liệu của mỗi trung tâm tách riêng, chỉ trung tâm đó và người QA nội bộ (đọc 5% để soát lỗi) xem được; log lưu 12 tháng rồi xoá. Xử lý theo quy định bảo vệ dữ liệu cá nhân của Việt Nam (Nghị định 13/2023/NĐ-CP, Luật Bảo vệ dữ liệu cá nhân 2025); trung tâm là bên kiểm soát dữ liệu, chúng tôi là bên xử lý theo hợp đồng. Khoảng trống: phụ lục xử lý dữ liệu chưa viết xong, có deadline ở bảng dưới.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Hội thoại gốc vẫn nằm trong Zalo OA và fanpage của chính trung tâm, vì trợ lý trả lời trên kênh của trung tâm chứ không kéo phụ huynh sang app riêng. Lịch học thử trợ lý đặt đã đổ vào EduManager theo thời gian thực, nên không mất khi chúng tôi dừng. Phần chỉ chúng tôi giữ (log, tóm tắt, bảng học phí đã cấu hình) trung tâm tải về bất kỳ lúc nào dạng CSV. Hợp đồng cam kết: báo trước 60 ngày nếu ngừng dịch vụ, mở bản xuất toàn bộ dữ liệu trong 60 ngày đó, rồi xoá và gửi xác nhận xoá trong 30 ngày.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Mới có số containment 70% (2.100/3.000 cuộc) từ eval và chạy thử của đề bài A, chưa có báo cáo viết cho khách. Làm lại theo khung eval Day 21 (bộ đề có luật chốt, nhãn ca chuyển người, tỷ lệ trả lời sai học phí): Nguyễn Đức Hải, deadline 31/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Bảng rủi ro theo khung Day 22 (báo sai học phí, hứa ưu đãi không có, lộ số điện thoại phụ huynh) + phụ lục xử lý dữ liệu và điều khoản "không tính tiền cuộc trả lời sai": Nguyễn Đức Hải, deadline 10/01/2027 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Cổng theo khung Day 23: containment tuần dưới 57,9% hoặc 2 lần báo sai học phí trong một tuần thì tự chuyển trung tâm đó về chế độ "trợ lý chỉ chào và hẹn gọi lại"; nút tắt trong EduManager. Người làm: Nguyễn Đức Hải, deadline 10/01/2027 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: chi phí 1.821đ mỗi hội thoại hoàn thành, giá 5.500đ, biên lãi gộp 66,9%, ngưỡng sống còn containment 57,9% so với 70% hiện tại; biên sau chia đối tác 52,7% (30%) hoặc 63,2% (phương án 10% từ tháng 4) |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Dựng theo khung Day 27 đã làm cho SổSạch: đèn bật trước là containment tuần từng trung tâm (vàng dưới 62%, đỏ dưới 57,9%), kèm số trung tâm bật mà không có hội thoại sau 7 ngày. Người làm: Nguyễn Đức Hải, deadline 31/01/2027 (cuối tháng pilot đầu tiên) |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản phác 4 con số ở mục dưới (cuộc tư vấn tự xử lý, giờ công tương đương, lịch học thử đặt qua trợ lý, tiền so với lương ca tối); gửi thật lần đầu sau tháng pilot |

## Báo cáo tháng gửi người giữ tiền

Gửi chủ trung tâm ngày 1 hằng tháng, hiện cùng màn hình Tuyển sinh của EduManager. Số mẫu theo một trung tâm cỡ vừa của đề bài A.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Cuộc tư vấn trợ lý tự xử lý xong, không cần người | 2.100 / 3.000 cuộc (900 cuộc đã chuyển tư vấn viên kèm tóm tắt) | Đây đúng là số cuộc họ trả tiền (2.100 × 5.500đ = 11.550.000đ), tự đối chiếu được hoá đơn |
| Giờ công tư vấn tương đương | 210 giờ (2.100 cuộc × 6 phút) | So thẳng với 2 tư vấn viên ca tối 18 triệu/tháng: biết mình đã mua lại bao nhiêu giờ người |
| Lịch học thử đặt qua trợ lý | 180 lịch học thử; ước tính 54 học viên đăng ký nếu giữ tỷ lệ 30% (khoảng 324 triệu học phí, chỉ để tham khảo, không tính tiền theo số này) | Chủ trung tâm sống bằng học viên đăng ký; đây là con số họ đem đi so với tháng trước khi có trợ lý |
| Tiền trả cho trợ lý so với lương ca tối | 11.550.000đ so với 18.000.000đ, chênh 6.450.000đ/tháng | Nói bằng túi nhân sự: khoản này rẻ hơn quỹ lương đang thay bao nhiêu |
