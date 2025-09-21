# User Story 2
## Giới thiệu Laravel

- Laravel là một trong những framework PHP phổ biến nhất hiện nay, phát triển theo mô hình MVC (Model – View – Controller).

- Ưu điểm nổi bật:

 + Cú pháp rõ ràng, dễ đọc, dễ bảo trì.

 + Tích hợp sẵn các tính năng quan trọng: Authentication, Routing, Eloquent ORM, Migration, Middleware.

 + Hệ sinh thái phong phú: Laravel Forge, Nova, Vapor.

 + Cộng đồng lớn, tài liệu phong phú, nhiều gói mở rộng.

👉 Trong các dự án thương mại điện tử, Laravel thường được sử dụng để xây dựng hệ thống quản lý người dùng, sản phẩm, giỏ hàng và đơn hàng một cách có tổ chức.


# User Story 3
## Cài đặt môi trường phát triển Laravel
- Yêu cầu hệ thống

 + PHP >= 8.0

 + Composer để quản lý thư viện

 + Cơ sở dữ liệu: MySQL hoặc PostgreSQL

 + Web server: Apache hoặc Nginx

- Các bước cài đặt

 1.Cài Composer từ getcomposer.org

 2.Tạo project Laravel mới:
```
composer create-project laravel/laravel ecommerce
```
 3. Chạy server phát triển:
```
cd ecommerce
php artisan serve
```
 4. Cấu hình kết nối database trong file .env:
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce
DB_USERNAME=root
DB_PASSWORD=
```

# User Story 4
## Cấu trúc code Laravel
```
ecommerce/
│
├── app/                
│   ├── Http/           # Controllers, Middleware
│   └── Models/         # Các model đại diện cho bảng trong DB
│
├── bootstrap/          # Khởi động framework
├── config/             # Các file cấu hình
├── database/           # Migration, Seeder, Factory
├── public/             # index.php và tài nguyên tĩnh (ảnh, CSS, JS)
├── resources/          
│   ├── views/          # Blade templates
│   └── js, css         # File frontend chưa build
├── routes/             # web.php, api.php định nghĩa route
├── storage/            # Log, cache, file upload
├── tests/              # Unit test
└── vendor/             # Thư viện cài bằng Composer
```