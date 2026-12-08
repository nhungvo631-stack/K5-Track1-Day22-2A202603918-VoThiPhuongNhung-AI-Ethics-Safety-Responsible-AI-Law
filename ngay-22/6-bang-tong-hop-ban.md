# 6 · Bảng tổng hợp ngắn của cả bàn

- Bàn số: 5
- Thành viên và ngành: Chu Mai Hồng (A) — Giáo dục / AI tutor, Phạm Việt Hưng (B) — HR / tuyển dụng, Võ Thị Phương Nhung — HR / tuyển dụng.


## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng | **Cao.** Quyết định sàng lọc ảnh hưởng đến cơ hội việc làm và thu nhập. | **Opportunity loss.** iTutorGroup bị cáo buộc loại ứng viên đủ điều kiện theo ngưỡng tuổi khác nhau [1]. | **Giả thuyết — Safety system.** Vị trí cần kiểm tra là quy tắc tự động loại hồ sơ theo tuổi và giới được EEOC mô tả [1]. | Trưởng nhóm tuyển dụng và người phụ trách tuân thủ kiểm tra tiêu chí và chênh lệch kết quả giữa các nhóm. Recruiter có quyền sửa kết quả sau khi đối chiếu hồ sơ với tiêu chí công việc trước khi gửi thư từ chối. |
| Giáo dục / AI tutor | **Trung bình trong case luyện Toán.** Công cụ ảnh hưởng đến khả năng tự giải bài khi học sinh làm kiểm tra [2]. | **Giảm khả năng tự làm bài.** Trong thí nghiệm tại một trường THPT ở Thổ Nhĩ Kỳ, nhóm luyện với GPT Base có điểm kiểm tra tự làm thấp hơn 17% so với nhóm đối chứng [2]. | **Safety system.** Thử nghiệm so sánh GPT Base với GPT Tutor, phiên bản có chỉ dẫn dùng gợi ý do giáo viên thiết kế để hạn chế việc đưa lời giải [2]. | Giáo viên duyệt gợi ý theo từng bài, yêu cầu học sinh thử tự giải trước và dùng bài kiểm tra làm độc lập để đánh giá mức độ hiểu. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận từ các case hiện có | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Trong hai tình huống này, HR có mức hệ quả cao hơn vì quyết định sàng lọc có thể trực tiếp chấm dứt cơ hội ứng tuyển. Case AI tutor cho thấy ảnh hưởng đến kết quả học tập khi học sinh làm bài độc lập. | iTutorGroup sàng lọc theo tuổi (Võ Thị Phương Nhung — HR) [1] và nghiên cứu GPT Base trong lớp Toán (Giáo dục) [2]. |
| Harm nào hay lặp lại? | Hai case ghi nhận hai dạng harm: nguy cơ mất cơ hội được xét tuyển trong HR và giảm kết quả tự làm bài trong Giáo dục. | iTutorGroup (Võ Thị Phương Nhung — HR) [1] và bài kiểm tra tự làm sau khi luyện với GPT Base (Giáo dục) [2]. |
| Layer nào hay bắt đầu lỗi? | Safety system là lớp cần xem xét ở cả hai case. Nghiên cứu AI tutor có so sánh thực nghiệm giữa hai thiết kế guardrail. Với iTutorGroup, việc quy lỗi về lớp này vẫn là giả thuyết dựa trên mô tả về quy tắc loại tự động. | iTutorGroup (Võ Thị Phương Nhung — HR) [1] và so sánh GPT Base với GPT Tutor (Giáo dục) [2]. |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR cần người có quyền sửa kết quả xem xét đề xuất loại trước khi gửi thư từ chối. Với AI tutor, giáo viên cần kiểm soát cách đưa gợi ý và kiểm tra định kỳ khả năng tự giải bài. | iTutorGroup (Võ Thị Phương Nhung — HR) [1] và thử nghiệm gợi ý do giáo viên thiết kế trong GPT Tutor (Giáo dục) [2]. |

## Nguồn

- [1] [Case iTutorGroup và các nguồn EEOC](3-case-1.md).
- [2] [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://doi.org/10.1073/pnas.2422633122) · Hamsa Bastani và cộng sự · PNAS · 25/06/2025.
