# Review Sprint 4

# User Story 10: Middleware

### khái niệm:
- Middleware là lớp trung gian nằm giữa request của client và response của ứng dụng Laravel.
- Nó giúp lọc, kiểm tra, hoặc sửa đổi dữ liệu request/response trước khi tiếp tục đến Controller hoặc sau khi Controller xử lý xong.

- Ví dụ: kiểm tra người dùng đã đăng nhập chưa, có quyền truy cập route đó không, hoặc ghi log request.

### Cách hoạt động:
Luồng hoạt động của Middleware trong Laravel:
```
Request → Middleware → Controller → Response → Middleware (ngược lại)
```
- Middleware có thể:

 + Chặn request (return redirect hoặc abort)

 + Cho phép đi tiếp (return $next($request))

 + Sửa đổi dữ liệu trước/hoặc sau khi xử lý

### Cấu trúc và cú pháp:

### Tạo Middleware:
```
php artisan make:middleware CheckAge
```
### Mẫu code:
```
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Session;
use Symfony\Component\HttpFoundation\Response;

class AuthAdmin
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if(Auth::check())
        {
            if(Auth::user()->utype==='ADM')
            {
                return $next($request);
            }
            else{
                Session::flush();
                return redirect()->route('login');
            }
        }
        else{
            return redirect()->route('login');
        }
    }
}


```
### Đăng ký Middleware

 + Global (toàn cục): trong app/Http/Kernel.php, phần $middleware

 + Route middleware: trong $routeMiddleware
### Gắn Middleware vào route:

```
Route::middleware(['auth', AuthAdmin::class])->group(function () {
    Route::get('/admin', [AdminController::class, 'index'])->name('admin.index');
    Route::get('/admin/brands', [AdminController::class, 'brands'])->name('admin.brands');
    Route::get('/admin/brand/add', [AdminController::class, 'add_brand'])->name('admin.brand.add');
    Route::post('/admin/brand/store', [AdminController::class, 'brand_store'])->name('admin.brand.store');
    Route::get('/admin/brand/edit/{id}', [AdminController::class, 'brand_edit'])->name('admin.brand.edit');
    Route::put('/admin/brand/update', [AdminController::class, 'brand_update'])->name('admin.brand.update');
});

```

 ### Ví dụ thực tế

 + auth middleware: kiểm tra người dùng đã đăng nhập

 + verified middleware: kiểm tra email đã xác thực

 + throttle middleware: giới hạn số request (chống spam)

- Ghi chú & Kinh nghiệm

 + Có thể xếp nhiều middleware trên một route.

 + Middleware nên chỉ xử lý logic ngắn, nhẹ, không nên làm nhiệm vụ của Controller.

 + Có thể tạo "terminable middleware" để xử lý sau khi response gửi đi (ví dụ ghi log).

# User Story 11: Authentication
## Khái niệm

Authentication là quá trình xác minh danh tính người dùng trước khi cho phép họ truy cập các phần bảo mật của hệ thống.

Laravel cung cấp sẵn bộ xác thực mạnh mẽ qua:

 + Laravel Breeze / Jetstream / Fortify

 + Auth Facade và middleware auth

### Cách hoạt động

Luồng đăng nhập trong Laravel:
```
User → Form login → Auth::attempt() → Session lưu user → Route có middleware('auth')
```

### Các phần quan trọng
1. Đăng ký (Register)

Tạo tài khoản và lưu thông tin (name, email, password được mã hóa bằng bcrypt):
```
User::create([
    'name' => $request->name,
    'email' => $request->email,
    'password' => bcrypt($request->password),
]);
```

2. Đăng nhập (Login)

Xác thực người dùng:
```
if (Auth::attempt(['email' => $request->email, 'password' => $request->password])) {
    return redirect()->intended('dashboard');
} else {
    return back()->with('error', 'Thông tin không chính xác');
}
```
3. Middleware auth
```
Route::get('/profile', function () {
    // chỉ user đăng nhập mới vào được
})->middleware('auth');
```
4. Đăng xuất (Logout)
```
Auth::logout();
return redirect('/');
```
### Cấu trúc mặc định khi cài laravel/ui hoặc breeze

- routes/web.php chứa các route /login, /register, /logout

- app/Models/User.php chứa thông tin model User

- resources/views/auth chứa các file blade form đăng nhập/đăng ký

- Middleware auth và guest tự động kiểm soát quyền truy cập
### Ví dụ thực tế

Form login (resources/views/auth/login.blade.php):
```
<form method="POST" action="{{ route('login') }}">
    @csrf
    <input type="email" name="email" placeholder="Email">
    <input type="password" name="password" placeholder="Mật khẩu">
    <button type="submit">Đăng nhập</button>
</form>
```

Controller:
```
public function login(Request $request) {
    if(Auth::attempt($request->only('email', 'password'))) {
        return redirect()->route('dashboard');
    }
    return back()->withErrors(['email' => 'Sai thông tin đăng nhập']);
}
```
### Ghi chú:

 + Dùng bcrypt để mã hóa mật khẩu (hoặc Hash::make()).

 + Dùng middleware guest để chặn người đã đăng nhập vào trang login.

 + Có thể mở rộng authentication bằng token (sanctum / passport) cho API.

# User Story 12: Blade Template
###Cấu trúc cơ bản

Các file Blade có phần mở rộng .blade.php, nằm trong thư mục resources/views
```
resources/views/layouts/app.blade.php
resources/views/dashboard.blade.php
```
### Cú pháp chính
1. In dữ liệu
```
{{ $variable }}          {{-- escaped --}}
{!! $htmlContent !!}     {{-- không escape --}}
```
2. Cấu trúc điều khiển
```
@if($user)
  Xin chào, {{ $user->name }}
@else
  Chưa đăng nhập
@endif

@for($i=0; $i<5; $i++)
  {{ $i }}
@endfor
```

3. Kế thừa layout

Layout mẹ (layouts/app.blade.php):
```
<html>
  <body>
    <header>@include('partials.navbar')</header>
    <main>@yield('content')</main>
  </body>
</html>
```
Trang con:
```
@extends('layouts.app')

@section('content')
  <h1>Trang Dashboard</h1>
@endsection
```
### Components
Dùng khi có nhiều UI trùng lặp (ví dụ: thẻ card, alert, button):

Tạo component:
```
php artisan make:component Alert
```

resources/views/components/alert.blade.php
```
<div class="alert alert-{{ $type }}">
    {{ $slot }}
</div>
```
Sử dụng:
```
<x-alert type="success">Đăng nhập thành công!</x-alert>
```

### Ghi chú & Kinh nghiệm

Có thể truyền biến từ controller:
```
return view('dashboard', ['user' => Auth::user()]);
```
Dùng @csrf trong form để bảo vệ khỏi CSRF attack.

Có thể include view nhỏ:
```
@include('partials.footer')
```
Dùng @vite(['resources/css/app.css', 'resources/js/app.js']) để nạp asset khi dùng Vite.




