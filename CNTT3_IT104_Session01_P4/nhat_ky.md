# Hậu quả
- `<img src="images/doi-tinh-nguyen.png" width="400" height="240">` (dòng 9): Không có thuộc tính alt khi không hiện ảnh thì người đọc sẽ không hiểu nội dung ảnh, chiều rộng 400 dễ bị cuộn trang
- `<td>Hội trường A2</td>` (dòng 35): Nội dung bị đẩy sang cột thứ 4 làm hỏng cấu trúc bảng
- `<p>Đội Nắng Sớm của khoa Công nghệ nhận 15 thành viên mới cho học kỳ này. Mã đợt tuyển: <b>NS-02</b>.</p>` (dòng 10): Khiến cho phần mềm hiểu nhầm sự quan trọng của mã đợi tuyển.
# Nhật ký
| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Trình kiểm không báo gì về dòng này |
| `<img src="images/doi-tinh-nguyen.png" width="400" height="240">` (dòng 9) | Sửa | Thiếu thuộc tính alt, chiều rộng khung là 400 (lớn hơn 390) | Error: An img element must have an alt attribute, except under certain conditions. For details, consult guidance on providing text alternatives for images. From line 9, column 5; to line 9, column 67 |
| `<td>Hội trường A2</td>` (dòng 35) | Loại bỏ | Ở hàng 30 đoạn mã `<td rowspan="2">Hội trường A2</td>` đã sử dụng thuộc tính `rowspan="2"` để gộp với hàng ở đoạn mã hàng 35 | Warning: A table row was 4 columns wide and exceeded the column count established by the first row (3). From line 35, column 33; to line 36, column 13 |
| `<p>Đội Nắng Sớm của khoa Công nghệ nhận 15 thành viên mới cho học kỳ này. Mã đợt tuyển: <b>NS-02</b>.</p>` (dòng 10) | Sửa | Sử dụng thẻ `<b>` thay vì `<strong>` cho mã đợi tuyển | `<b>NS-02</b>` |
| `<meta charset="UTF-8">` (dòng 4) | GIữ | Bảng mã hỗ trợ tiếng Việt | Trình kiểm không báo gì về dòng này |
| `<title>Đội tình nguyện Nắng Sớm</title>` (dòng 5) | Giữ | Tên tiêu đề phù hợp | Trình kiểm không báo gì về dòng này |