1.
Đúng. REST quy ước dùng danh từ số nhiều cho URL vì bản thân method HTTP đã thể hiện hành động rồi, không cần thêm động từ vào nữa.

Ví dụ đúng: GET /students, POST /students
Ví dụ sai: GET /getStudents, POST /createStudent


Ví dụ đúng:

GET /students - lấy danh sách sinh viên
POST /students - thêm sinh viên mới

Ví dụ sai:
GET /getListStudent - có động từ "get" trong URL
POST /addNewStudent - có động từ "add" trong URL

2. 
GET dùng để lấy dữ liệu từ server, không có body.
POST dùng để tạo mới tài nguyên, có body.
PUT dùng để cập nhật toàn bộ tài nguyên, có body.
PATCH dùng để cập nhật một phần tài nguyên, có body.
DELETE dùng để xóa tài nguyên, thường không có body.


3. 
Nếu dùng PUT /products/1 với body { "name": "Bút mực" } thì kết quả sẽ là 
{ "id": 1, "name": "Bút mực", "price": null }, 
vì PUT thay thế toàn bộ object nên trường price không được truyền vào sẽ bị mất.

Nếu dùng PATCH /products/1 với cùng body đó thì kết quả là 
{ "id": 1, "name": "Bút mực", "price": 5000 }, 
vì PATCH chỉ cập nhật đúng trường được truyền vào, những trường còn lại giữ nguyên.

4.
200 OK - thành công và có trả dữ liệu về, ví dụ GET /students trả về danh sách sinh viên.

201 Created - tạo mới thành công, ví dụ POST /students thêm sinh viên mới xong.
204 No Content - thành công nhưng không có gì trả về, ví dụ DELETE /students/1 xóa xong thì cần trả gì đâu.
400 Bad Request - request bị sai, ví dụ gửi form thiếu trường bắt buộc hoặc sai định dạng.
404 Not Found - không tìm thấy tài nguyên, ví dụ GET /students/999 mà sinh viên đó không tồn tại.
500 Internal Server Error - lỗi ở phía server, ví dụ server bị crash hoặc lỗi kết nối database.