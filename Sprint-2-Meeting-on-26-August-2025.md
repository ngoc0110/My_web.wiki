# Module 1 – Sprint 2: Laravel Cơ Bản

## 1.6 Giới thiệu Laravel
**Laravel** là một **PHP Framework mã nguồn mở** mạnh mẽ, được sử dụng rộng rãi trong phát triển ứng dụng web hiện đại.  
Nó cung cấp một bộ công cụ và cấu trúc giúp lập trình viên **xây dựng ứng dụng nhanh hơn, bảo mật hơn, dễ bảo trì hơn**.

**Đặc điểm nổi bật:**
- Cấu trúc MVC (Model – View – Controller) rõ ràng  
- Hỗ trợ **Routing, Middleware, Authentication, Validation, Migration, Eloquent ORM**  
- Cộng đồng lớn, thư viện phong phú  
- Tích hợp sẵn **Blade Template Engine** để tạo giao diện linh hoạt  

**Ví dụ:** Laravel là nền tảng được dùng trong các hệ thống quản lý, blog, thương mại điện tử, API server, v.v.

---

## 1.7 Cài đặt môi trường phát triển Laravel

### Yêu cầu hệ thống
- **PHP ≥ 8.1**  
- **Composer** (trình quản lý gói PHP)  
- **MySQL hoặc MariaDB**  
- **Node.js & NPM** (để chạy frontend và compile assets)  

### Các bước cài đặt

1. Cài đặt Laravel thông qua Composer
```bash
composer create-project laravel/laravel student_management
```
2. Di chuyển vào thư mục dự án
```bash
cd student_management
```

3. Khởi động server
```bash
php artisan serve
```
 Truy cập website tại địa chỉ:  http://127.0.0.1:8000

Khi cài đặt thành công, bạn sẽ thấy giao diện mặc định của Laravel:
```bash
Laravel v10.x
Welcome to Laravel
```

---

## 1.8 Cấu trúc code Laravel
Sau khi cài đặt, dự án Laravel có cấu trúc thư mục như sau:
```bash
student_management/
│
├── app/                # Chứa code logic chính (Model, Controller)
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   └── Models/
│
├── bootstrap/          # Khởi tạo framework
├── config/             # Cấu hình hệ thống
├── database/           # Migration, Seeder
├── public/             # File public (CSS, JS, images)
├── resources/          # View (Blade), CSS, JS
│   ├── views/
│   └── js/
├── routes/             # Định nghĩa route (web.php, api.php)
├── storage/            # Cache, logs, upload
├── tests/              # Unit test
└── .env                # File cấu hình môi trường

```

GIAO DIỆN

<img width="1919" height="956" alt="Ảnh chụp màn hình 2025-10-18 013255" src="https://github.com/user-attachments/assets/edf890e3-c86a-40c5-bab2-c539f62beea4" />


