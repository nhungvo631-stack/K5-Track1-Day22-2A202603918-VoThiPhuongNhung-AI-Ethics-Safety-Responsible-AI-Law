# 4 · Case study 2 — Công cụ xếp hạng CV thử nghiệm của Amazon

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Amazon, công cụ machine learning nội bộ để phân tích và xếp hạng CV [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Nhóm kỹ thuật đặt tại Edinburgh. Theo Reuters, dự án bắt đầu từ năm 2014; đến năm 2015, Amazon đã nhận ra công cụ chấm lệch theo giới ở các vị trí kỹ thuật [1]. |
| 3. AI được dùng để làm gì | Công cụ học các mẫu từ hồ sơ nộp trước đây, chấm điểm và đưa ra đề xuất để recruiter tìm ứng viên. Theo người am hiểu dự án được Reuters phỏng vấn, recruiter có xem đề xuất và còn dựa vào các căn cứ khác khi tuyển [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Reuters ghi nhận hệ thống trừ điểm hồ sơ có cụm từ như “women’s” và hạ điểm người tốt nghiệp một số trường nữ sinh. Nhóm đã chỉnh các tín hiệu đã phát hiện nhưng vẫn lo hệ thống tìm ra các tín hiệu gián tiếp khác. Amazon sau đó giải tán nhóm dự án [1]. |
| 5. Số liệu có nguồn | Tập CV trước đây trải dài **10 năm**, phần lớn do nam giới nộp. Reuters ghi nhận người tốt nghiệp **2 trường nữ sinh** bị hạ điểm. Thang điểm thử nghiệm chạy từ **1 đến 5 sao** [1]. |
| 6. Nguồn | [1] Jeffrey Dastin, [Amazon ditches AI recruiting tool that didn’t like women](https://globalnews.ca/news/4532172/amazon-jobs-ai-bias/) · Reuters, bản đăng lại trên Global News · 10/10/2018. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận theo điều tra Reuters:** công cụ thử nghiệm cho điểm thấp hơn với một số tín hiệu liên quan đến giới. Reuters quy thông tin này cho người am hiểu dự án [1]. **Nhận định của tôi:** nếu recruiter chỉ có thời gian xem hồ sơ đầu danh sách, vị trí xếp hạng có thể ảnh hưởng đến cơ hội được đọc hồ sơ ngay cả khi recruiter vẫn có quyền quyết định. **Chưa có bằng chứng:** có bao nhiêu ứng viên bị từ chối vì điểm của công cụ, chênh lệch tỷ lệ qua vòng lọc giữa các giới và mức ảnh hưởng đến quyết định tuyển cuối cùng. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi công cụ chuyển CV cho vị trí kỹ thuật thành điểm xếp hạng và recruiter dùng kết quả để quyết định hồ sơ nào cần xem trước [1]. |
| 2. Stakeholder bị ảnh hưởng | Người có CV chứa dấu hiệu liên quan đến nữ giới, gồm người tốt nghiệp các trường nữ sinh được Reuters đề cập. Họ có thể chịu tác động dù không dùng công cụ nội bộ. Những bên liên quan khác là recruiter và nhóm quản lý tuyển dụng tại Amazon. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Có căn cứ từ việc công cụ giảm điểm với dấu hiệu liên quan đến giới như cụm “women’s” hoặc tên trường nữ sinh [1]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: Model.** Reuters mô tả công cụ học từ lịch sử CV phần lớn do nam giới nộp và dùng tín hiệu liên quan đến giới khi chấm điểm. Chưa có kết quả kiểm định để xác định dữ liệu, cách trích đặc trưng hay tiêu chí chấm góp bao nhiêu vào lỗi [1]. |
| 5. Harm xảy ra là gì? | **Ứng viên:** một số tín hiệu liên quan đến nữ giới bị trừ điểm theo điều tra Reuters; bị bỏ qua ở vòng phỏng vấn là nguy cơ chưa được xác nhận [1]. **Recruiter:** nguy cơ ưu tiên đọc hồ sơ theo tín hiệu không phản ánh năng lực. **Amazon:** nguy cơ bỏ sót ứng viên phù hợp; dự án đã bị giải tán theo Reuters [1]. |
| 6. Harm lens | **Opportunity loss** ở khâu được ưu tiên xem xét hồ sơ. Mất cơ hội phỏng vấn là nguy cơ phát sinh nếu xếp hạng chi phối hồ sơ nào được đọc [1]. |
| 7. Severity | **Cao đối với rủi ro mất cơ hội việc làm.** Reuters mô tả công cụ hạ điểm CV cho các vị trí kỹ thuật và recruiter có xem đề xuất. Hậu quả quan sát được trong nguồn là điểm thấp hơn trong công cụ [1]. |
| 8. Scale | Nguồn xác định nhóm CV của người tốt nghiệp **2 trường nữ sinh** và CV mang một số tín hiệu liên quan đến giới [1]. Chưa rõ tổng số ứng viên bị ảnh hưởng. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | **Severity:** điểm xếp hạng có thể ảnh hưởng hồ sơ kỹ thuật nào được đọc trước [1]. **Scale:** Reuters xác định phạm vi theo dấu hiệu trên CV và loại trường nhưng thiếu số người tương ứng [1]. **Probability:** thiếu số hồ sơ bị hạ điểm và tổng hồ sơ được chấm theo nhóm. **Frequency:** thiếu nhật ký hoặc số lần hạ điểm trong từng khoảng thời gian [1]. |
