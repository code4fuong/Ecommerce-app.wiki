# User Story 5
## 1. Route (Định tuyến)

Khái niệm:
Route trong Laravel là nơi định nghĩa các URL và xác định hành động nào sẽ được thực thi khi người dùng truy cập vào URL đó.

Cấu hình: Các route được định nghĩa trong file routes/web.php (dùng cho web) hoặc routes/api.php (dùng cho API).

### Ví dụ:
```
Route::get('/hello', function () {
    return "Xin chào Laravel!";
});

// Route với tham số
Route::get('/user/{id}', function ($id) {
    return "User ID: " . $id;
});

// Route gọi tới Controller
Route::get('/products', [ProductController::class, 'index']);
```

## Route trong ứng dụng web:

 + Sẽ thiết lập đường dẫn để bộ điều khiển (Controller) lấy, hoặc xử lý hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
 + Sẽ thiết lập đường dẫn để thực hiển yêu cầu từ bộ hiển thị View (tưởng tác/ dữ liệu người dùng) để Controller nhận và gửi các dữ liệu hoặc thực hiện các logic của doanh nghiệp

## Code:
```
<?php

use App\Http\Controllers\AdminController;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\UserController;
use App\Http\Middleware\AuthAdmin;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Route;

Auth::routes();

Route::get('/', [HomeController::class, 'index'])->name('home.index');

Route::middleware(['auth'])->group(function(){
    Route::get('/acount-dashboard', [UserController::class, 'index'])->name('user.index');
});

Route::middleware(['auth',AuthAdmin::class])->group(function(){
    Route::get('/admin', [AdminController::class, 'index'])->name('admin.index');
});
```
Demo:

![alt](https://github.com/code4fuong/MyWebApp/blob/main/route.png)

# User Story 6
## Controller

- Khái niệm:
 Controller là nơi xử lý logic của ứng dụng. Nó nhận request từ Route, xử lý dữ liệu (Model) và trả về response (View hoặc JSON).

- Tạo controller:
```
php artisan make:controller ProductController
```

- Controller là một Class.
- Phương thức hoạt động trong Controller để miêu tả, xử lý các vận hành và logic đưa ra.

## Ví dụ:
```
namespace App\Http\Controllers;

use App\Models\Product;

class ProductController extends Controller
{
    public function index() {
        $products = Product::all();
        return view('products.index', compact('products'));
    }

    public function show($id) {
        $product = Product::findOrFail($id);
        return view('products.show', compact('product'));
    }
}

```

# User Story 7

## View

### Khái niệm:
 View là phần giao diện hiển thị cho người dùng, thường sử dụng Blade Template (.blade.php) trong thư mục resources/views.

### Cú pháp Blade:
```
<!-- Biến -->
<h1>{{ $product->name }}</h1>

<!-- Vòng lặp -->
@foreach($products as $product)
    <p>{{ $product->name }} - {{ $product->price }} VND</p>
@endforeach

<!-- Cấu trúc điều kiện -->
@if($product->price > 100000)
    <span>Hàng cao cấp</span>
@endif
```
### Kết hợp Layout:
 Tạo file layouts/app.blade.php để tái sử dụng giao diện.
```
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title')</title>
</head>
<body>
    <div class="container">
        @yield('content')
    </div>
</body>
</html>
```
### Ví dụ sử dụng layout:
```
@extends('layouts.app')

@section('title', 'Danh sách sản phẩm')

@section('content')
    <h1>Sản phẩm</h1>
    @foreach($products as $product)
        <p>{{ $product->name }} - {{ $product->price }} VND</p>
    @endforeach
@endsection
```


### - Như vậy, Route – Controller – View tạo thành dòng chảy MVC trong Laravel:

 + Người dùng truy cập URL → Route xác định.

 + Route gọi Controller → Controller xử lý dữ liệu từ Model.

 + Controller trả về View → View render dữ liệu cho người dùng.