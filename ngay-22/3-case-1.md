# 3 · Case study 1 — iTutorGroup tự động sàng lọc ứng viên theo tuổi

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup, phần mềm trực tuyến tiếp nhận và sàng lọc đơn ứng tuyển gia sư [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Hồ sơ được nộp từ Hoa Kỳ để dạy tiếng Anh trực tuyến cho học sinh ở Trung Quốc. Thỏa thuận dàn xếp nêu nhóm hồ sơ bị cáo buộc loại do tuổi trong tháng 3 và tháng 4/2020 [1][2]. |
| 3. AI được dùng để làm gì | Phần mềm áp dụng quy tắc sàng lọc tự động ngay khi ứng viên nộp đơn. Theo EEOC, quy tắc dùng tuổi và giới tính để quyết định loại hồ sơ [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | EEOC cáo buộc phần mềm loại ứng viên đủ điều kiện theo ngưỡng tuổi khác nhau giữa nữ và nam. Vụ kiện kết thúc bằng thỏa thuận dàn xếp. Văn bản dàn xếp ghi nhận các bị đơn phủ nhận cáo buộc [1][2]. |
| 5. Số liệu có nguồn | Theo thông cáo EEOC, phần mềm tự động loại ứng viên nữ **từ 55 tuổi** và nam **từ 60 tuổi**, với **hơn 200** ứng viên đủ điều kiện tại Hoa Kỳ bị loại do tuổi theo cáo buộc [1]. Khoản tiền theo thỏa thuận là **365.000 USD** để phân bổ cho các ứng viên thuộc diện được chi trả [1][2]. |
| 6. Nguồn | [1] [iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit) · U.S. Equal Employment Opportunity Commission (EEOC) · 11/09/2023.<br>[2] [Consent Decree, EEOC v. iTutorGroup, Inc. et al.](https://www.williamsmullen.com/sites/default/files/files/EEOC%20%26%20iTutor_Consent%20Decree.pdf) · hồ sơ nộp tại U.S. District Court for the Eastern District of New York, bản sao do Williams Mullen lưu · 09/08/2023. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** có vụ kiện và thỏa thuận dàn xếp. Các ngưỡng và số người bị loại là số liệu EEOC công bố, còn bị đơn phủ nhận cáo buộc [1][2]. **Nhận định của tôi:** trước khi hệ thống được quyền loại hồ sơ, kiểm tra các hồ sơ có năng lực tương đương nhưng khác tuổi hoặc giới có thể phát hiện quy tắc cho kết quả bất nhất. **Chưa có bằng chứng:** phần mềm có dùng machine learning hay không, tổng số hồ sơ được xử lý và mức thu nhập từng người mất đi. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Sau khi nhận đơn ứng tuyển gia sư, phần mềm áp dụng ngưỡng tuổi theo giới và tự động loại hồ sơ theo cơ chế EEOC mô tả [1]. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên lớn tuổi, kể cả người chỉ nộp đơn và không trực tiếp sử dụng công cụ sàng lọc nội bộ. Đội tuyển dụng và các công ty thuộc iTutorGroup. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Quy tắc EEOC mô tả cho các kết quả khác nhau theo tuổi và giới, dù người bị loại thuộc nhóm ứng viên đủ điều kiện [1]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: Safety system.** Theo mô tả của EEOC, quy tắc tự động có thể chặn hồ sơ dựa trên tuổi và giới. Đây là vị trí cần kiểm tra lớp bảo vệ trước khi phát hành quyết định từ chối. Nguồn công khai không mô tả kiến trúc phần mềm [1][2]. |
| 5. Harm xảy ra là gì? | **Ứng viên:** mất cơ hội được xem xét và làm gia sư theo cáo buộc của EEOC [1]. Thiệt hại thu nhập cá nhân là nguy cơ chưa định lượng. **Đội tuyển dụng:** nguy cơ bỏ sót hồ sơ đáp ứng yêu cầu. **iTutorGroup:** hệ quả đã xác nhận là nghĩa vụ chi trả và thực hiện các biện pháp khắc phục theo thỏa thuận [1][2]. |
| 6. Harm lens | **Opportunity loss** đối với ứng viên bị loại theo cáo buộc. **Financial loss** đối với iTutorGroup qua khoản dàn xếp [1][2]. |
| 7. Severity | **Cao**, dựa trên cáo buộc rằng ứng viên đủ điều kiện bị từ chối cơ hội làm gia sư ngay ở vòng sàng lọc [1]. |
| 8. Scale | **Hơn 200 ứng viên đủ điều kiện** ở Hoa Kỳ bị loại vì tuổi theo EEOC [1]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Việc loại hồ sơ xảy ra lặp lại theo cáo buộc của EEOC [1]. Thỏa thuận nêu giai đoạn tháng 3 và tháng 4/2020 đối với nhóm hồ sơ bị cáo buộc loại do tuổi được xem xét chi trả [2, phần III]. |
| 11. Vì sao? | **Severity:** hậu quả EEOC mô tả là bị loại khỏi quy trình tuyển dụng [1]. **Scale:** dùng số ứng viên đủ điều kiện bị loại theo EEOC [1]. **Probability:** thiếu tổng số đơn đã được xử lý và số đơn theo từng nhóm tuổi, giới [1][2]. **Frequency:** hồ sơ cho biết khoảng thời gian và việc loại lặp lại; chưa có phân bố theo từng ngày hoặc tuần [1][2]. |
