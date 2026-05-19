# Bài tập 1: Nguyên tắc cơ bản của REST

## I. REST dùng danh từ số nhiều cho URL

Đúng. REST thường dùng danh từ số nhiều để biểu diễn tài nguyên, không dùng động từ.

Ví dụ đúng:
- GET /students
- POST /products

Ví dụ sai:
- GET /getStudents
- POST /createProduct

---

# II. Ví dụ API quản lý sinh viên

## Ví dụ đúng

- GET /students
- DELETE /students/1

## Ví dụ sai

- GET /getAllStudents
- POST /addStudent

---

# III. Các phương thức HTTP

| Method | Mục đích chính | Có body không? |
|---|---|---|
| GET | Lấy dữ liệu | Thường không |
| POST | Thêm dữ liệu mới | Có |
| PUT | Cập nhật toàn bộ dữ liệu | Có |
| PATCH | Cập nhật một phần dữ liệu | Có |
| DELETE | Xóa dữ liệu | Thường không |

---

# IV. Phân biệt PUT và PATCH

Sản phẩm ban đầu:

```json
{
  "id": 1,
  "name": "Bút bi",
  "price": 5000
}
```

## Dùng PUT

Request:

```http
PUT /products/1
```

Body:

```json
{
  "name": "Bút mực"
}
```

Kết quả:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": null
}
```

PUT cập nhật toàn bộ object nên trường không gửi lên có thể bị mất dữ liệu.

---

## Dùng PATCH

Request:

```http
PATCH /products/1
```

Body:

```json
{
  "name": "Bút mực"
}
```

Kết quả:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": 5000
}
```

PATCH chỉ cập nhật trường được gửi lên.

---

# V. Mã trạng thái HTTP

| Mã | Ý nghĩa | Tình huống ví dụ |
|---|---|---|
| 200 | Thành công | GET /students thành công |
| 201 | Tạo mới thành công | POST thêm sinh viên |
| 204 | Thành công nhưng không trả dữ liệu | DELETE xóa sinh viên |
| 400 | Request không hợp lệ | Thiếu dữ liệu khi POST |
| 404 | Không tìm thấy tài nguyên | Không tìm thấy student id = 10 |
| 500 | Lỗi phía server | Lỗi database hoặc server |

---

# Bài tập 2: Thiết kế REST API hệ thống mượn sách

## I. Mục tiêu

Thiết kế REST API cho hệ thống quản lý Sách (Book) và Thẻ mượn (Loan).

Thông tin Book:
- id
- title
- author
- year
- quantity

Thông tin Loan:
- id
- bookId
- borrowerName
- borrowDate
- returnDate

---

# II. Thiết kế REST API

| Chức năng | Method | URL | Query params | Status thành công | Status lỗi |
|---|---|---|---|---|---|
| Lấy danh sách sách | GET | /books | ?page=1&limit=10&author=... | 200 OK | 400 Bad Request |
| Lấy chi tiết sách | GET | /books/{id} | Không có | 200 OK | 404 Not Found |
| Thêm sách mới | POST | /books | Không có | 201 Created | 400 Bad Request |
| Cập nhật toàn bộ sách | PUT | /books/{id} | Không có | 200 OK | 404 Not Found |
| Cập nhật số lượng sách | PATCH | /books/{id}/quantity | Không có | 200 OK | 400 Bad Request |
| Xóa sách | DELETE | /books/{id} | Không có | 204 No Content | 404 Not Found |
| Lấy danh sách thẻ mượn của sách | GET | /books/{id}/loans | ?page=1&limit=5 | 200 OK | 404 Not Found |
| Tạo thẻ mượn mới | POST | /loans | Không có | 201 Created | 400 Bad Request |
| Trả sách | PATCH | /loans/{id}/return | Không có | 200 OK | 404 Not Found |

---

# III. Ví dụ API

## Lấy sách theo tác giả

```http
GET /books?author=Nguyễn Nhật Ánh
```

---

## Thêm sách mới

```http
POST /books
```

Body JSON:

```json
{
  "title": "Dế Mèn Phiêu Lưu Ký",
  "author": "Tô Hoài",
  "year": 2020,
  "quantity": 10
}
```

---

## Tạo thẻ mượn

```http
POST /loans
```

Body JSON:

```json
{
  "bookId": 1,
  "borrowerName": "Nguyễn Văn A",
  "borrowDate": "2026-05-20"
}
```

---

## Trả sách

```http
PATCH /loans/1/return
```

Body JSON:

```json
{
  "returnDate": "2026-05-25"
}
```