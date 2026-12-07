
- **A 09:00 07/12** (`T2,T4,T6`): Kiểm tra giờ bình thường trong ngày để bắt lỗi quên điều kiện chưa xong (`T5` hạn 07/12 nhưng đã xong) hoặc lỗi chỉ lấy hôm nay / chỉ lấy ngày mai.
- **B 05:00 07/12** (`T2,T4,T6`): Chọn thời điểm sáng sớm trước 07:00 giờ địa phương (khi giờ UTC vẫn là 22:00 ngày 06/12) để bắt lỗi lấy ngày theo giờ UTC.
- **C 10:00 31/12** (`T7`): Chọn ngày cuối tháng và cuối năm 31/12 để bắt lỗi tính ngày mai bằng cách cộng 1 thẳng vào ngày (`2026-12-32`) thay vì sang `2027-01-01`.
- **D 10:00 05/12** (`T1`): Kiểm tra trường hợp hôm nay không có việc nào, chỉ có việc vào ngày mai (`T1`), đồng thời loại việc đã xong cùng ngày (`T3`) và việc cách hai ngày (`T2`).
- **E 10:00 10/12** (`''`): Kiểm tra trường hợp không có việc nào sắp đến hạn (trả về chuỗi rỗng `''`), đảm bảo không lấy nhầm việc quá hạn (`T1`), việc còn xa (`T7`) hay việc không có hạn (`T8`, `due: null`).

