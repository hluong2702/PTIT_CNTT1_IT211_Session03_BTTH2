# Bài tập 2: HTTP Request / Response và các thành phần
## 1. Các thành phần của HTTP Request
### Cấu trúc HTTP Request gồm:
* **Method**
  Ví dụ: `GET`, `POST`, `PUT`, `DELETE`
  → Xác định hành động client muốn thực hiện với server.
* **URL (Request URL)**
  Ví dụ:
  ```http
  /api/sanpham
  ```
  → Địa chỉ tài nguyên mà client muốn truy cập.
* **Headers**
  Chứa thông tin bổ sung cho request.
### Ví dụ các header thường gặp:

| Header        | Ý nghĩa                                  |
| ------------- | ---------------------------------------- |
| Host          | Tên domain hoặc địa chỉ server           |
| Content-Type  | Kiểu dữ liệu gửi lên (JSON, XML,...)     |
| Authorization | Thông tin xác thực người dùng            |
| User-Agent    | Thông tin trình duyệt/client gửi request |
| Accept        | Kiểu dữ liệu client muốn nhận            |

* **Body**
  Chứa dữ liệu gửi lên server (thường dùng với POST, PUT).
Ví dụ:
```json
{
  "name": "Laptop",
  "price": 1500
}
```
---

## 2. Các thành phần của HTTP Response
### HTTP Response gồm:
* **Status Line**
  Ví dụ:
  ```http
  HTTP/1.1 201 Created
  ```
Bao gồm:
* Phiên bản HTTP
* Mã trạng thái
* Thông điệp trạng thái
* **Headers**
  Chứa thông tin phản hồi từ server.

Ví dụ:

| Header         | Ý nghĩa             |
| -------------- | ------------------- |
| Content-Type   | Kiểu dữ liệu trả về |
| Content-Length | Độ dài dữ liệu      |
| Date           | Thời gian phản hồi  |
| Server         | Thông tin server    |

* **Body**
  Chứa dữ liệu server trả về.
Ví dụ:

```json
{
  "message": "Created successfully"
}
```
---

### Mã trạng thái `201 Created`
* Thuộc nhóm: **2xx (Success)**
* Ý nghĩa:
  Request đã được xử lý thành công và tài nguyên mới đã được tạo trên server.
---
## 3. Nếu sản phẩm không tồn tại
Request:
```http
GET /api/sanpham/999
```
Nếu sản phẩm không tồn tại, server thường trả về:
```http
404 Not Found
```
### Giải thích:
* `404` thuộc nhóm **4xx (Client Error)**.
* Nghĩa là client yêu cầu tài nguyên không tồn tại trên server.
---
## 4. Mã trạng thái khi server gặp lỗi xử lý
Mã trạng thái thường dùng là:
```http
500 Internal Server Error
```
### Giải thích:

* Thuộc nhóm **5xx (Server Error)**.
* Xảy ra khi server gặp lỗi xử lý không xác định hoặc lỗi chương trình phía server.
