# 6 · Bảng tổng hợp ngắn của cả bàn

**Hình thức:** Làm cá nhân theo phương án trong rubric. Phân tích dựa trên hai case của ngành HR / tuyển dụng.

- Bàn số: Không áp dụng (làm cá nhân).
- Thành viên và ngành: Võ Thị Phương Nhung — HR / tuyển dụng.

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng | **Cao**. Vòng sàng lọc quyết định quyền tiếp tục cạnh tranh cho vị trí, ảnh hưởng đến cơ hội việc làm và thu nhập. | **Opportunity loss.** iTutorGroup bị cáo buộc loại hồ sơ đủ điều kiện. Amazon cho điểm thấp hơn với một số dấu hiệu liên quan đến giới, làm tăng nguy cơ hồ sơ bị bỏ qua. | **Giả thuyết:** Safety system ở iTutorGroup vì quy tắc loại tự động. Model ở Amazon vì công cụ học từ CV lịch sử có phần lớn người nộp là nam. | Trưởng nhóm tuyển dụng và người phụ trách tuân thủ kiểm tra tiêu chí trước triển khai hoặc khi thay đổi. Recruiter đối chiếu đề xuất loại với tiêu chí công việc trước khi gửi thư từ chối. Trưởng nhóm có quyền dừng công cụ và cho xét lại hồ sơ. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận cá nhân | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Chỉ có dữ liệu ngành HR nên chưa thể xếp hạng giữa các ngành. Trong hai case, việc tự động loại hồ sơ ở iTutorGroup, theo cáo buộc, trực tiếp chặn cơ hội việc làm. Với Amazon, nguồn xác nhận công cụ hạ điểm và recruiter có xem đề xuất. Ảnh hưởng đến quyết định tuyển cuối cùng chưa được xác định. | [iTutorGroup tự động sàng lọc theo tuổi](3-case-1.md) và [Amazon xếp hạng CV](4-case-2.md) (Võ Thị Phương Nhung — HR). |
| Harm nào hay lặp lại? | Mất cơ hội được xem xét công bằng xuất hiện ở cả hai case. Theo EEOC, ứng viên iTutorGroup bị loại ở vòng lọc. Ở Amazon, việc bị hạ hạng đã được ghi nhận và mất lượt phỏng vấn là nguy cơ. | [iTutorGroup tự động sàng lọc theo tuổi](3-case-1.md) và [Amazon xếp hạng CV](4-case-2.md) (Võ Thị Phương Nhung — HR). |
| Layer nào hay bắt đầu lỗi? | Chưa xác định được lớp lặp lại. Hai giả thuyết chỉ ra hai vị trí cần kiểm tra: Safety system ở bước phát hành quyết định loại tại iTutorGroup, Model ở bước chấm điểm tại Amazon. | [iTutorGroup tự động sàng lọc theo tuổi](3-case-1.md) và [Amazon xếp hạng CV](4-case-2.md) (Võ Thị Phương Nhung — HR). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Trong HR, cần kiểm tra chặt nhất ngay trước khi hệ thống gửi quyết định từ chối như cơ chế bị cáo buộc ở iTutorGroup. Với công cụ xếp hạng như Amazon, cần kiểm tra cả hồ sơ dưới ngưỡng chú ý để phát hiện thiên lệch có thể bị che khuất khi chỉ xem đầu danh sách. Dữ liệu hiện có chỉ đủ để so sánh các khâu trong tuyển dụng. | [iTutorGroup tự động sàng lọc theo tuổi](3-case-1.md) và [Amazon xếp hạng CV](4-case-2.md) (Võ Thị Phương Nhung — HR). |
