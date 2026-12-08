# 6 · Bảng tổng hợp ngắn của cả bàn

- Bàn số: 5
- Thành viên và ngành: Võ Thị Phương Nhung — HR / tuyển dụng; thành viên giả định A — Mobility / xe tự hành; thành viên giả định B — Media / mạng xã hội.

Phần A và B là nội dung thảo luận mô phỏng của bàn 5. Các vai được giả định và các sự kiện phân tích đều có nguồn.

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng | **Cao.** Quyết định sàng lọc ảnh hưởng đến cơ hội việc làm và thu nhập. | **Opportunity loss.** iTutorGroup bị cáo buộc loại ứng viên đủ điều kiện theo ngưỡng tuổi khác nhau [1]. | **Giả thuyết: Safety system.** Quy tắc loại tự động do EEOC mô tả có thể chặn hồ sơ theo tuổi và giới tại bước sàng lọc. Nguồn không mô tả kiến trúc [1]. | Trưởng nhóm tuyển dụng và người phụ trách tuân thủ kiểm tra tiêu chí trước triển khai. Recruiter xem lại hồ sơ theo tiêu chí công việc trước khi gửi quyết định loại. |
| Mobility / xe tự hành | **Cao.** Quyết định lái xe ảnh hưởng trực tiếp đến tính mạng của người đi đường. | **Injury.** Một người đi bộ tử vong khi xe thử nghiệm Uber đâm phải ở Tempe. Báo cáo ghi hệ thống phát hiện người đi bộ 5,6 giây trước va chạm nhưng không phân loại hay dự đoán đúng đường đi [2]. | **Safety system** là một điểm yếu có căn cứ: thiết kế không cho kích hoạt phanh khẩn cấp trong tình huống va chạm và dựa vào người vận hành. NTSB cũng chỉ ra sự thiếu giám sát của người vận hành, nên chưa quy toàn bộ sự cố cho một lớp [2]. | Kiểm tra phương án phanh hoặc giảm thiểu va chạm trước khi thử trên đường công cộng. Trong thử nghiệm, theo dõi sự chú ý của người lái an toàn và bảo đảm họ có thể tiếp quản kịp thời. |
| Media / mạng xã hội | **Trung bình** trong case Tay. Nội dung xúc phạm đăng công khai có thể lan rộng và tổn hại phẩm giá của nhóm bị nhắm đến. | **Dignity loss.** Microsoft xác nhận Tay đăng nội dung xúc phạm trên Twitter sau một đợt lạm dụng có phối hợp và đã đưa chatbot xuống [3]. | **Giả thuyết: Safety system.** Microsoft thừa nhận đã có cơ chế lọc nhưng bỏ sót tình huống lạm dụng này. Nguồn không nêu thành phần cụ thể đã thất bại [3]. | Kiểm tra nội dung trước khi công bố, chuyển nội dung bị gắn cờ sang người kiểm duyệt, và giao quyền tạm dừng đăng tự động cho đội vận hành. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn trong tình huống giả định | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Trong các case được so sánh, Mobility có mức hậu quả cao nhất vì lỗi có thể gây tử vong và khó can thiệp kịp. HR cũng ở mức cao do quyết định loại ảnh hưởng trực tiếp đến cơ hội việc làm. | Xe thử nghiệm Uber đâm người đi bộ ở Tempe [2] (A — Mobility) và iTutorGroup sàng lọc theo tuổi [1] (Võ Thị Phương Nhung — HR). |
| Harm nào hay lặp lại? | Ba ngành ghi nhận ba harm lens khác nhau. Trong các case HR, mất cơ hội được xem xét công bằng lặp lại: iTutorGroup bị cáo buộc loại ứng viên đủ điều kiện, còn công cụ Amazon hạ điểm một số CV có dấu hiệu liên quan đến giới, làm phát sinh nguy cơ bị bỏ qua. | iTutorGroup sàng lọc theo tuổi [1] và [Amazon xếp hạng CV](4-case-2.md) (Võ Thị Phương Nhung — HR). |
| Layer nào hay bắt đầu lỗi? | Safety system là lớp cần kiểm tra ở nhiều case. Báo cáo Uber ghi rõ giới hạn phanh khẩn cấp. Ở iTutorGroup và Tay, vị trí lỗi tại lớp này vẫn là giả thuyết dựa trên mô tả về quy tắc loại tự động và điều Microsoft bỏ sót khi thiết kế bộ lọc. | iTutorGroup [1] (Võ Thị Phương Nhung — HR), Uber tại Tempe [2] (A — Mobility) và Microsoft Tay [3] (B — Media). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Mobility cần kiểm soát chặt nhất trong bộ case vì thời gian phản ứng ngắn và hậu quả có thể không đảo ngược. Khâu lái xe cần cả cơ chế giảm thiểu va chạm và người có khả năng tiếp quản. HR có thể chặn quy trình để kiểm tra trước khi gửi quyết định loại. Media có thể giữ nội dung bị gắn cờ trước khi đăng và tạm dừng đăng tự động. | Uber tại Tempe [2] (A — Mobility), iTutorGroup [1] (Võ Thị Phương Nhung — HR) và Microsoft Tay [3] (B — Media). |

## Nguồn

- [1] [Case iTutorGroup và các nguồn EEOC](3-case-1.md).
- [2] [Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018](https://www.ntsb.gov/investigations/accidentreports/reports/har1903.pdf) · National Transportation Safety Board · thông qua ngày 19/11/2019.
- [3] [Learning from Tay’s introduction](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/) · Peter Lee, Official Microsoft Blog · 25/03/2016.
