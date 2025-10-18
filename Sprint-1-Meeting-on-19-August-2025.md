# 🧩 Module 1: PHP Cơ Bản

## 1.1 Giới thiệu PHP
**PHP (Hypertext Preprocessor)** là một ngôn ngữ lập trình **mã nguồn mở** được sử dụng phổ biến trong **phát triển web**.  
- Chạy **phía server (Server-side)**, kết hợp với HTML để tạo ra **trang web động**.  
- Hỗ trợ nhiều **cơ sở dữ liệu** như MySQL, PostgreSQL, SQLite,...  
- Được sử dụng rộng rãi trong các hệ thống như **WordPress**, **Laravel**, **Drupal**, v.v.  

**Ưu điểm:**
- Dễ học, dễ hiểu  
- Miễn phí và cộng đồng lớn  
- Hỗ trợ tốt cho việc xây dựng ứng dụng web nhanh chóng  

---

## 1.2 Cú pháp PHP
Mã PHP được đặt trong cặp thẻ:

```php
<?php
    echo "Xin chào PHP!";
?>
```


Ghi chú:
- Tất cả các câu lệnh PHP kết thúc bằng dấu chấm phẩy (;)
- Có thể nhúng PHP vào HTML để xử lý logic phía máy chủ

Ví dụ:
```php
<html>
<body>
    <h1>
        <?php echo "Chào mừng bạn đến với khóa học PHP!"; ?>
    </h1>
</body>
</html>
```
---


## 1.3 Cấu trúc điều khiển
PHP hỗ trợ đầy đủ các cấu trúc điều khiển:

- **Cấu trúc rẽ nhánh**
```php
if ($age >= 18) {
    echo "Đủ tuổi.";
} else {
    echo "Chưa đủ tuổi.";
}
```
- **Cấu trúc lặp**
```php
for ($i = 1; $i <= 5; $i++) {
    echo "Số: $i <br>";
}
```
- **Cấu trúc switch**
```php
switch ($day) {
    case "Monday":
        echo "Hôm nay là thứ Hai";
        break;
    default:
        echo "Ngày khác";
}
```
---


## 1.4 Hàm
Hàm trong PHP giúp tái sử dụng mã và tổ chức chương trình logic hơn.
- **Khai báo hàm**
```php
function sayHello($name) {
    return "Xin chào, " . $name . "!";
}

echo sayHello("Ngà");
```

Có thể truyền tham số, giá trị mặc định hoặc trả về kết quả từ hàm.


---

## 1.5 Vai trò của PHP trong phát triển ứng dụng web
PHP đóng vai trò xử lý phía server trong mô hình Client-Server:
- Tiếp nhận yêu cầu (Request) từ người dùng thông qua trình duyệt
- Xử lý dữ liệu (tương tác với cơ sở dữ liệu, logic nghiệp vụ, tính toán, v.v.)
- Trả về kết quả (Response) cho người dùng dưới dạng trang HTML, JSON hoặc API

PHP thường được dùng để:
- Xây dựng website động (blog, forum, thương mại điện tử)
- Tạo RESTful API
- Phát triển hệ thống quản lý (CMS, CRM, ERP)

