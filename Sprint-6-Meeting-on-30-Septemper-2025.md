# Sprint 6 – Security, Session/CSRF & Validation

## 1. Giới thiệu


Trong sprint này, ta sẽ học cách bảo vệ ứng dụng Laravel khỏi các nguy cơ bảo mật cơ bản như CSRF, session hijacking, và cách validate dữ liệu người dùng để đảm bảo dữ liệu nhập vào luôn hợp lệ, tránh lỗi và tấn công.


---

## 2. Mục tiêu

- Hiểu cơ chế **CSRF token** trong Laravel.
- Biết cách sử dụng **session** để quản lý đăng nhập và thông báo lỗi/thành công.
- Biết cách **validate dữ liệu** từ form, cả backend và frontend.
- Thực hành bảo vệ các form **sinh viên** và **giáo viên** bằng CSRF + validation.

--- 

## 3. Kiến thức cần có

- Kiến thức cơ bản về **routes**, **controller**, **view** trong Laravel.
- Hiểu cơ chế **Auth** trong Laravel.
- Biết cách tạo **form trong Blade**.
- Biết dùng **Request validation**.

---

## 4. Code Demo
### 4.1 CSRF & Session
- Mọi form POST/PUT/DELETE trong Laravel phải có @csrf. Nếu thiếu sẽ bị chặn (HTTP 419).
- Các route thao tác dữ liệu được đặt trong middleware auth.
- Ví dụ (students/form.blade.php)
```php
<form method="POST" action="{{ isset($rec) ? route('students.update', $rec->id) : route('students.create') }}">
    @csrf
    <label>Mã sinh viên *</label>
    <input type="text" name="student_id" value="{{ old('student_id', $rec->student_id ?? $student_id ?? '') }}" readonly>

    <label>Họ và tên *</label>
    <input type="text" name="name" value="{{ old('name', $rec->user->name ?? '') }}" required>

    <label>Ngày sinh *</label>
    <input type="date" name="dob" value="{{ old('dob', $rec->dob ?? '') }}" required>

    <label>Email *</label>
    <input type="email" name="email" value="{{ old('email', $rec->user->email ?? '') }}" required>

    <label>SĐT *</label>
    <input type="text" name="phone_number" value="{{ old('phone_number', $rec->phone_number ?? '') }}" required>

    <label>Giới tính *</label>
    <select name="gender" required>
        <option value="">-- Chọn giới tính --</option>
        <option value="Nam" {{ old('gender', $rec->gender ?? '') == 'Nam' ? 'selected' : '' }}>Nam</option>
        <option value="Nữ" {{ old('gender', $rec->gender ?? '') == 'Nữ' ? 'selected' : '' }}>Nữ</option>
    </select>

    <label>Mật khẩu {{ isset($rec) ? '' : '*' }}</label>
    <input type="password" name="password" {{ isset($rec) ? '' : 'required' }}>

    <input type="submit" value="{{ isset($rec) ? 'Cập nhật' : 'Thêm' }}">
</form>
```
Chú thích:
- @csrf tạo CSRF token để bảo vệ form.
- old() giữ dữ liệu cũ khi validation lỗi.
- readonly với student_id để tránh người dùng sửa. 


### 4.2 Routing với middleware auth
```php
Route::middleware('auth')->group(function () {
    // Sinh viên
    Route::get('/students', [StudentController::class, 'index'])->name('students');
    Route::get('/students/add', [StudentController::class, 'add'])->name('students.add');
    Route::post('/students', [StudentController::class, 'create'])->name('students.create');
    Route::get('/students/{id}/edit', [StudentController::class, 'edit'])->name('students.edit');
    Route::put('/students/{id}', [StudentController::class, 'update'])->name('students.update');
    Route::delete('/students/{id}', [StudentController::class, 'delete'])->name('students.delete');
});
```
- Các route thêm, sửa, xóa đặt trong auth để chỉ user đăng nhập mới thao tác.



### 4.3 Server-side Validation (Controller)
```php
public function create(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'dob' => 'required|date',
        'email' => 'required|email|unique:users,email',
        'phone_number' => 'required|string|max:20',
        'gender' => 'required|in:Nam,Nữ',
        'password' => 'required|string|min:6',
    ]);

    $validated['password'] = Hash::make($validated['password']);
    $validated['role'] = 'student';

    DB::transaction(function () use ($validated) {
        $profile = StudentProfile::create($validated);
        $validated['profile_id'] = $profile->id;
        MainModel::create([
            'name' => $validated['name'],
            'username' => $validated['student_id'],
            'email' => $validated['email'],
            'password' => $validated['password'],
            'role' => $validated['role'],
            'profile_id' => $profile->id,
        ]);
    });

    return redirect()->route('students')->with('success', 'Sinh viên đã được thêm thành công!');
}
```
- Dùng $request->validate() để chặn dữ liệu không hợp lệ trước khi lưu vào database.
- Nếu validate lỗi, Laravel tự redirect về form và flash lỗi.

### 4.4 Flash message
```php
@if (session()->has('error') || session()->has('errors'))
    @include('components.error-alert', ['message' => session()->get('error') ?? session()->get('errors')->first()])
@endif
@if (session()->has('success'))
    @include('components.success-alert', ['message' => session()->get('success')])
@endif
```
- Như vậy, thông báo thành công hoặc lỗi sẽ hiện ngay sau submit form.
- Bỏ @csrf → submit form sẽ bị 419.
- Thêm lại @csrf → submit OK.
- Nhập thiếu dữ liệu bắt buộc (name, email) → validation lỗi, hiển thị flash message.
- Submit hợp lệ → flash “Sinh viên đã được thêm thành công!”


GIAO DIỆN
- Khi submit thành công
<img width="1913" height="951" alt="Ảnh chụp màn hình 2025-10-18 105312" src="https://github.com/user-attachments/assets/4b6a6b2e-1157-4a57-8fe8-3bce23bf6455" />

- Khi submit thất bại
<img width="1919" height="957" alt="Ảnh chụp màn hình 2025-10-18 105346" src="https://github.com/user-attachments/assets/76556370-0ef3-4ade-896e-3ef503d5e199" />
