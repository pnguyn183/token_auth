Token Auth
Giới thiệu

Dự án này minh họa cơ chế xác thực bằng JWT (JSON Web Token) trong NodeJS.
Người dùng có thể đăng ký, đăng nhập để nhận token, dùng token để truy cập tài nguyên bảo vệ (profile), và kiểm tra cơ chế hết hạn token.

Cách chạy

Cài dependency:

npm install


Chạy project:

node app.js

Hướng dẫn test

Register → tạo user mới.

Login → đăng nhập, server trả về JWT token.

Token Require → gọi API profile mà không có token → bị từ chối.

Profile With Token → gửi token trong header Authorization → truy cập thành công.

Token Unexpired → token còn hạn → profile trả về kết quả đúng.

Token Expired → sửa expiresIn: '30s', login để lấy token mới, chờ hết hạn → gọi lại API → server báo lỗi hết hạn.

## 📸 Kết quả test

### 1. Register
![Register](img/register.png)

### 2. Login
![Login](img/login.png)

### 3. Token Require (chưa gửi token)
![Token Require](img/tokenrequire.png)

### 4. Profile With Token
![Profile With Token](img/profilewithtoken.png)

### 5. Sửa hạn Token (routes/auth.js)
![Token Fixed](img/token30secs.png)

### 6. Token Unexpired (còn hạn)
![Unexpired Token](img/unexpiredtoken.png)

### 7. Token Expired (hết hạn)
![Expired Token](img/expiredtoken.png)
