# User Story 1
## PHP cơ bản


## 1 Giới thiệu PHP

PHP (Hypertext Preprocessor) là ngôn ngữ lập trình phía server, mã nguồn mở, phổ biến trong phát triển web.

Có thể nhúng trực tiếp vào HTML, dễ kết hợp với CSS/JS.

Ưu điểm:

Cú pháp gần với C/Java, dễ học.

Tích hợp mạnh mẽ với cơ sở dữ liệu (MySQL, PostgreSQL, SQLite, …).

Hỗ trợ nhiều framework: Laravel, Symfony, CodeIgniter.

=> Trong các dự án thương mại điện tử, PHP thường dùng để xử lý đăng nhập, quản lý sản phẩm, giỏ hàng và thanh toán.

## 2 Cú pháp PHP

Tệp PHP có đuôi .php.

Cấu trúc cơ bản:
```
<?php
   echo "Hello, World!";
?>
```

Quy tắc:

Mỗi câu lệnh kết thúc bằng ;.

Biến bắt đầu bằng $ (ví dụ: $name, $price).

Phân biệt chữ hoa và chữ thường.

Comment trong PHP:
```
// comment 1 dòng
# comment 1 dòng
/* comment nhiều dòng */
```
## 3 Cấu trúc điều khiển
Câu điều kiện
```
if ($age >= 18) {
    echo "Bạn đủ tuổi mua hàng.";
} else {
    echo "Bạn chưa đủ tuổi.";
}
```
Vòng lặp

for:
```
for ($i = 1; $i <= 5; $i++) {
    echo "Sản phẩm số $i <br>";
}


while:

$count = 1;
while ($count <= 3) {
    echo "Khách hàng $count <br>";
    $count++;
}


foreach:

$products = ["Áo", "Quần", "Giày"];
foreach ($products as $item) {
    echo $item . "<br>";
}
```

👉 Trong e-commerce: foreach được dùng để duyệt danh sách sản phẩm trong giỏ hàng.

## 4 Hàm

Khai báo hàm:
```
function greet($name) {
    return "Xin chào, " . $name;
}
echo greet("Nghia");
```

Tham số mặc định:
```
function discount($price, $percent = 10) {
    return $price - ($price * $percent / 100);
}
echo discount(100000); // 90,000
```

👉 Ứng dụng trong e-commerce: viết hàm calculateTotal($cart) để tính tổng tiền trong giỏ hàng.

## 5 Vai trò của PHP trong phát triển ứng dụng web

Xử lý logic phía server: đăng nhập, session, phân quyền.

Làm việc với cơ sở dữ liệu (MySQL, PostgreSQL).

Sinh HTML động hoặc trả về API JSON cho frontend.

Nền tảng của nhiều framework mạnh mẽ (Laravel, Symfony).

👉 Trong dự án e-commerce với Laravel:

PHP xử lý logic nghiệp vụ: quản lý sản phẩm, đơn hàng.

Laravel cung cấp MVC, routing, ORM, bảo mật, giúp phát triển nhanh và rõ ràng hơn.
