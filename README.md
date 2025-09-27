Dự án minh họa cách xác thực người dùng (**Authentication**) bằng **Passport.js (Local Strategy)** và **session** trong Node.js + MongoDB.
## ⚙️ Yêu cầu hệ thống
- Node.js >= 14
- MongoDB đã cài đặt và chạy ở `mongodb://127.0.0.1:27017`
- Công cụ test API: [Postman](https://www.postman.com/)
---
Cài đặt & Chạy ứng dụng

Cài dependencies
```bash
cd src/local_passport_auth_service
npm install

Khởi chạy server
node app.js

Khi chạy thành công sẽ thấy:
MongoDB connected
Server running on http://localhost:3000

Đăng ký (Register)
Method: POST
URL: http://localhost:3000/auth/register
Body → raw → JSON:
{
  "username": "admin",
  "password": "12345"
}

Đăng nhập (Login)
Method: POST
URL: http://localhost:3000/auth/login
Body → raw → JSON:
{
  "username": "admin",
  "password": "12345"
}

Server trả về thông báo đăng nhập thành công
Tab Cookies trong Postman xuất hiện connect.sid (session ID)

Lấy thông tin Profile
Method: GET
URL: http://localhost:3000/auth/profile
Không cần gửi body.
Postman tự động gửi kèm cookie từ lần login.
Nếu đã login → trả về thông tin user

Đăng xuất (Logout)
Method: GET
URL: http://localhost:3000/auth/logout
Kết quả:
Cookie connect.sid bị xoá trong Postman