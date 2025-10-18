# Sprint 5: Middleware, Authentication & Blade Template

## 1. Giới thiệu
Trong Sprint 5, nhóm tập trung vào việc **bảo vệ ứng dụng bằng Middleware**, **xác thực người dùng với Authentication** và **hiển thị dữ liệu động bằng Blade Template**.  

Mục tiêu là giúp ứng dụng **an toàn, phân quyền người dùng rõ ràng** và **giao diện linh hoạt, dễ bảo trì**.

---

## 2. Mục tiêu
- Tạo Middleware để phân quyền người dùng (student, admin). Người dùng không đăng nhập không thể truy cập vào các trang quản lý và chỉ truy cập được các chức năng phù hợp với vai trò.
- Thực hiện Authentication: đăng nhập, đăng xuất, bảo vệ route.  
- Sử dụng Blade Template để hiển thị dữ liệu động và tái sử dụng layout.  
- Kết nối Route → Controller → View có bảo vệ quyền truy cập.  

---

## 3. Kiến thức cần có

### 3.1 Authentication
- Laravel hỗ trợ Auth để quản lý người dùng.

- Kiểm tra đăng nhập:
```php
if(auth()->check()) {
    // Người dùng đã đăng nhập
}
```
- Lấy thông tin người dùng
```php
$user = auth()->user();
```
- Đăng xuất
```php
Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
```

### 3.2 Middleware
- Middleware dùng để lọc route theo điều kiện:

```php
Route::middleware('auth')->group(function () {
    // Route chỉ cho người đã đăng nhập
});
```
- Middleware có thể kiểm tra role:
```php
if(auth()->user()->role !== 'teacher') {
    abort(403);
}
```
### 3.3 Blade Template
- @extends('layout.base') để kế thừa layout chính
- @section('page_title') định nghĩa tiêu đề trang
- @yield('slot') hiển thị nội dung view con
- Hiển thị dữ liệu từ controller:
```php
@foreach($students as $student)
    <p>{{ $student->user->name }}</p>
@endforeach
```
## CODE
### 4.1 Controller – LoginController
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class LoginController extends Controller
{
    public function authenticate(Request $request)
    {
        $credentials = $request->validate([
            'username' => ['required'],
            'password' => ['required'],
        ]);

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();
            return redirect()->route('index');
        }

        return back()->withError('Tài khoản không tồn tại hoặc mật khẩu không đúng')->withInput();
    }

    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('login');
    }
}
```
### 4.2 Route – web.php
```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\LoginController;

Route::middleware('guest')->group(function () {
    Route::get('/login', fn() => view('auth.login'))->name('login');
    Route::post('/login', [LoginController::class,'authenticate'])->name('login.post');
});

Route::middleware('auth')->group(function () {
    Route::get('/', fn() => redirect()->route('students'))->name('index');
    Route::get('/logout', [LoginController::class,'logout'])->name('logout');
    
    // Các route khác (sinh viên, lớp, bảng điểm...) sẽ thêm vào đây
});
```
### 4.3 Blade Layout – layout.base
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>Quản lý sinh viên</title>
</head>
<body>
    <header>
        @if(auth()->check())
            Xin chào {{ auth()->user()->name }} | <a href="{{ route('logout') }}">Đăng xuất</a>
        @else
            <a href="{{ route('login') }}">Đăng nhập</a>
        @endif
    </header>

    <nav>
        @if(auth()->check())
            @if(auth()->user()->role == 'teacher')
                <a href="{{ route('students') }}">Danh sách sinh viên</a>
                <a href="{{ route('scores.add') }}">Thêm điểm</a>
            @endif
            @if(auth()->user()->role == 'student')
                <a href="{{ route('scores.student', ['id' => auth()->user()->profile->id]) }}">Bảng điểm cá nhân</a>
            @endif
        @endif
    </nav>

    <main>
        <h1>@yield('page_title')</h1>
        @yield('slot')
    </main>
</body>
</html>
```
### 4.4 Blade View – Login Form
```php
@extends('layout.base')
@section('page_title', 'Đăng nhập')
@section('slot')
<form method="POST" action="{{ route('login.post') }}">
    @csrf
    <label>Username:</label>
    <input type="text" name="username" required>
    <label>Password:</label>
    <input type="password" name="password" required>
    <button type="submit">Đăng nhập</button>
</form>
@if(session()->has('error'))
    <p style="color:red">{{ session('error') }}</p>
@endif
@stop
```

GIAO DIỆN

- Trang Đăng Nhập:

<img width="1919" height="956" alt="Ảnh chụp màn hình 2025-10-18 013255" src="https://github.com/user-attachments/assets/a0c71722-3cca-4f8e-9f4f-a7569c625ace" />


- Trang Danh Sách Sinh Viên sau khi đăng nhập thành công:

<img width="1917" height="950" alt="Ảnh chụp màn hình 2025-10-18 020015" src="https://github.com/user-attachments/assets/fede1340-c6cb-421b-93a7-c2001c25193c" />

