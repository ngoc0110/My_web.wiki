# Module 3: Laravel – Route, Controller và View 

## 2.1 Route (Định tuyến)

**Route** trong Laravel dùng để định nghĩa các **đường dẫn URL** mà người dùng có thể truy cập, và ánh xạ chúng đến **Controller** hoặc **View** tương ứng để xử lý.
```php
<?php

use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\DB;
use App\Http\Controllers\StudentSubjectController;
use App\Http\Controllers\StudentController;
use App\Http\Controllers\SubjectController;
use App\Http\Controllers\TeacherController;
use App\Http\Controllers\ClassroomController;
use App\Http\Controllers\ScoreController;
use App\Http\Controllers\LoginController;

// Routes cho người dùng đã đăng nhập
Route::middleware('auth')->namespace('App\Http\Controllers')->group(function () {
    Route::get('/', function () {
        if(auth()->user()->role == 'teacher')
            return redirect()->route('students');
        else 
             return redirect()->route('scores.student', ['id' => auth()->user()->profile->id]);
    })->name('index');

    Route::get('/students', [StudentController::class,'index'])->name('students');
    Route::get('/students/create', [StudentController::class,'add'])->name('students.add');
    Route::post('/students/create', [StudentController::class,'create'])->name('students.create');
    Route::get('/students/update/{id}', [StudentController::class,'edit'])->name('students.edit');
    Route::post('/students/update/{id}', [StudentController::class,'update'])->name('students.update');
    Route::get('/students/delete/{id}', [StudentController::class, 'delete'])->name('students.delete');
    Route::get('/student/subjects/register', [StudentSubjectController::class, 'register'])->name('student.subjects');
    Route::get('/student/subjects', [StudentSubjectController::class, 'index'])->name('student.subjects');
    Route::post('/student/subjects', [StudentSubjectController::class, 'store'])->name('student.subjects.store');
    Route::get('/students/{id}/classes', [StudentController::class, 'showClassroom'])->name('students.show-classroom');

    Route::get('/teachers', [TeacherController::class, 'index'])->name('teachers');
    Route::get('/teachers/create', [TeacherController::class, 'add'])->name('teachers.add');
    Route::post('/teachers/create', [TeacherController::class, 'create'])->name('teachers.create'); 
    Route::get('/teachers/update/{id}', [TeacherController::class, 'edit'])->name('teachers.edit');
    Route::post('/teachers/update/{id}', [TeacherController::class, 'update'])->name('teachers.update');
    Route::get('/teachers/delete/{id}', [TeacherController::class, 'delete'])->name('teachers.delete');
    Route::get('/teachers/{teacher_id}', [TeacherController::class, 'showInfo'])->name('teachers.show-info');

    Route::get('/classes', [ClassroomController::class,'index'])->name('classes');
    Route::get('/classes/create', [ClassroomController::class,'add'])->name('classes.add');
    Route::post('/classes/create', [ClassroomController::class,'create'])->name('classes.create');
    Route::get('/classes/update/{id}', [ClassroomController::class,'edit'])->name('classes.edit');
    Route::post('/classes/update/{id}', [ClassroomController::class,'update'])->name('classes.update');
    Route::get('/classes/delete/{id}', [ClassroomController::class,'delete'])->name('classes.delete');
    Route::get('/classes/{id}', [ClassroomController::class,'view'])->name('classes.view');

    Route::get('/subjects', [SubjectController::class,'index'])->name('subjects');
    Route::get('/subjects/create', [SubjectController::class,'add'])->name('subjects.add');
    Route::post('/subjects/create', [SubjectController::class,'create'])->name('subjects.create');
    Route::get('/subjects/update/{id}', [SubjectController::class,'edit'])->name('subjects.edit');
    Route::post('/subjects/update/{id}', [SubjectController::class,'update'])->name('subjects.update');
    Route::get('/subjects/delete/{id}', [SubjectController::class,'delete'])->name('subjects.delete');
    Route::get('/subjects/{id}/show', [SubjectController::class,'showSubject'])->name('subjects.show-subject');

    Route::get('/scores/create', [ScoreController::class,'add'])->name('scores.add');
    Route::post('/scores/create', [ScoreController::class,'create'])->name('scores.create');
    Route::get('/scores/update/{id}', [ScoreController::class,'edit'])->name('scores.edit');
    Route::post('/scores/update/{id}', [ScoreController::class,'update'])->name('scores.update');
    Route::get('/scores/delete/{id}', [ScoreController::class,'delete'])->name('scores.delete');
    Route::get('/scores/subjects', [ScoreController::class,'viewSubjects'])->name('scores.subjects');
    Route::get('/scores/subject/{id}', [ScoreController::class,'bySubject'])->name('scores.subject');
    Route::get('/scores/students', [ScoreController::class,'viewStudents'])->name('scores.students');
    Route::get('/scores/student/{id}', [ScoreController::class,'byStudent'])->name('scores.student');
    Route::get('/scores/student/{student_id}/class/{class_id}', [ScoreController::class,'thisSubjectStudent'])->name('scores.thisSubjectStudent');
    Route::get('/scores/semesters', [ScoreController::class,'viewSemesters'])->name('scores.semesters');
    Route::get('/scores/semester/{id}', [ScoreController::class,'bySemester'])->name('scores.semester');
    Route::get('/scores/classrooms', [ScoreController::class,'viewClassrooms'])->name('scores.classrooms');
    Route::get('/scores/classroom/{id}', [ScoreController::class,'byClassroom'])->name('scores.classroom');

    Route::get('/logout', [LoginController::class,'logout'])->name('logout');
});

// Routes cho người dùng chưa đăng nhập
Route::middleware('guest')->namespace('App\Http\Controllers')->group(function () {
    Route::get('/login', function () {
        return view('login');
    })->name('login');

    Route::post('/login', [LoginController::class,'authenticate'])->name('login.post');
});

// Route test database (tạm)
Route::get('/test-db', function () {
    return DB::connection()->getDatabaseName();
});

```

Giải thích
- Sử dụng middleware auth để bảo vệ các route chỉ dành cho người đăng nhập.
- Sử dụng middleware guest để hiển thị trang đăng nhập khi chưa đăng nhập.
- Các route được chia theo chức năng: Sinh viên, Giảng viên, Môn học, Lớp học, Điểm.
- Laravel tự động gọi đến các Controller tương ứng, ví dụ StudentController@index, ScoreController@add...

---

## 2.2 Controller (Bộ điều khiển)
**Controller** chịu trách nhiệm xử lý nghiệp vụ và truyền dữ liệu đến View.


Ví dụ: app/Http/Controllers/StudentController.php
 
Controller StudentController sẽ lấy danh sách sinh viên từ database và gửi sang View.

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use App\Models\User as MainModel;
use App\Models\StudentProfile;
use App\Models\Classroom;
use Illuminate\Support\Facades\DB;

class StudentController extends Controller
{
    public function index()
    {
        $data['rows'] = StudentProfile::with('user')->get();
        return view('students.index')->with($data);
    }

    private function generateStudentId(): string
    {
        $year = date('y');
        $studentID = 'S' . $year . '0';
        $latest = MainModel::where('role', 'student')->orderByDesc('profile_id')->value('profile_id');
        $nextIndex = $latest + 1;
        return $studentID . $nextIndex;
    }


    public function add()
    {
        $data['classes'] = Classroom::all();
        $data['student_id'] = $this->generateStudentId();
        return view('students.form')->with($data);
    }

    public function create(Request $request){
        try {
            $params = $request->all();
            $params['password'] = Hash::make($params['password']);
            $params['student_id'] = $this->generateStudentId();
            $params['role'] = 'student';
            DB::transaction(function () use ($params) {
                $profile = StudentProfile::create([
                    'name'         => $params['name'],
                    'dob'          => $params['dob'],
                    'email'        => $params['email'],
                    'phone_number' => $params['phone_number'],
                    'student_id'   => $params['student_id'],
                ]);
                $params['profile_id'] = $profile->id;
                MainModel::create([
                    'name'       => $params['name'],
                    'username'   => $params['student_id'],
                    'email'      => $params['email'],
                    'password'   => $params['password'],
                    'role'       => $params['role'],
                    'profile_id' => $profile->id,
                ]);
            });
            return redirect()->route('students')->withSuccess("Đã thêm");
        } catch (\Exception $e) {
            return redirect()->back()->withError($e->getMessage())->withInput();
        }
    }

    public function edit($id)
    {
        $data['classes'] = Classroom::all();
        $data['rec'] = StudentProfile::with('user')->findOrFail($id);
        return view('students.form')->with($data);
    }

    public function update(Request $request, $id)
    {
        try {
            $rec = MainModel::findOrFail($id);
            $params = $request->all();
            if(strlen($params['password']))
                $params['password'] = Hash::make($params['password']);
            else
                unset($params['password']);
            $params['username'] = $params['student_id'];
            $params['role'] = 'student';
            DB::transaction(function () use ($params, $rec) {
                $rec->profile->update($params);
                $rec->update($params);
            });
            return redirect()->route('students')->withSuccess("Đã cập nhật");
        } catch (\Exception $e) {
            return redirect()->back()->withError($e->getMessage())->withInput();
        }
    }

    public function delete($id) {
        try {
            $rec = MainModel::findOrFail($id);
            $rec->profile->delete();
            $rec->delete();
            return redirect()->back()->withSuccess("Đã xóa");
        } catch (\Exception $e) {
            return redirect()->back()->withError($e->getMessage());
        }
    }

    public function showClassroom($id)
    {
        $student = StudentProfile::with('user', 'classrooms')->findOrFail($id);
        $classes = $student->classrooms;
            
        // SELECT classrooms.*
        // FROM classrooms
        // JOIN classroom_student
        // ON classroom_student.classroom_id = classrooms.id
        // WHERE classroom_student.student_profile_id = 5;

        return view('students.student_class', compact('student', 'classes'));
    }

}
```

---
## 2.3 View & Blade Templating System
**View** trong Laravel là tầng chịu trách nhiệm hiển thị giao diện người dùng và trình bày dữ liệu từ Controller. Laravel sử dụng Blade Templating Engine, giúp viết HTML gọn gàng, dễ bảo trì, và có thể tái sử dụng.


Ví dụ: resources/views/students/index.blade.php, Blade được sử dụng để:
- Kế thừa layout: @extends('layout.base')
- Đặt tiêu đề trang: @section('page_title', 'Điểm của sinh viên: '.$rec->user->name)
- Hiển thị nội dung động: bảng điểm sinh viên với vòng lặp @forelse($rows as $row)
- Điều kiện hiển thị: Sửa/Xóa chỉ xuất hiện với người dùng là giáo viên (@if(in_array(auth()->user()->role, ['teacher'])))
- Thông báo trạng thái: hiển thị “Không có dữ liệu” khi bảng rỗng

Nhờ Blade, chúng ta có thể tách layout, tái sử dụng partials, bảo vệ form bằng @csrf, và kết hợp logic hiển thị một cách rõ ràng, trực quan, đồng thời giữ HTML gọn gàng và dễ mở rộng.



```php
@extends('layout.base')
@section('page_title', 'Điểm của sinh viên: '.$rec->user->name)
@section('slot')
<div class="card">
    <div class="card-body px-0 pb-2">
        <div class="table-responsive p-0">
            <table class="table align-items-center mb-0">
                <thead>
                    <tr>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Mã môn</th>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Tên môn</th>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Điểm thành phần 1</th>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Điểm thành phần 2</th>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Điểm quá trình</th>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Điểm cuối kì</th>
                        <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">Tổng kết</th>
                        <th class="text-secondary opacity-7"></th>
                    </tr>
                </thead>
                <tbody>
                    @forelse($rows as $row)
                    <tr>
                        <td class="text-xs">{{$row->classroom->subject->code}}</td>
                        <td class="text-xs">{{$row->classroom->subject->name}}</td>
                        <td class="text-xs">{{$row->tp1}}</td>
                        <td class="text-xs">{{$row->tp2}}</td>
                        <td class="text-xs">{{$row->qt}}</td>
                        <td class="text-xs">{{$row->ck}}</td>
                        <td class="text-xs">{{$row->tk}}</td>
                        <td class="align-middle">
                            @if(in_array(auth()->user()->role, ['teacher']))
                            <a class="text-secondary font-weight-bold text-xs"
                                href="{{route('scores.edit', ['id' => $row->id])}}">Sửa</a> | 
                            <a class="text-secondary font-weight-bold text-xs"
                                href="{{route('scores.delete', ['id' => $row->id])}}">Xóa</a>
                            @endif
                        </td>
                    </tr>
                    @empty
                    <tr><td class="align-middle text-secondary font-weight-bold text-xs">Không có dữ liệu</td></tr>
                    @endforelse
                </tbody>
            </table>
        </div>
    </div>
</div>
@stop
```

GIAO DIỆN: 
<img width="1917" height="950" alt="Ảnh chụp màn hình 2025-10-18 020015" src="https://github.com/user-attachments/assets/e42e9a8c-eba7-4925-93c3-352358b0c96b" />


--- 

## 2.4 Database & Migration

**Database** là nơi lưu trữ dữ liệu của ứng dụng. Trong Laravel, quản lý cơ sở dữ liệu được thực hiện qua **Migration**, cho phép **tạo, chỉnh sửa và chia sẻ cấu trúc bảng** một cách an toàn và có thể version control.

- **Migration** là file PHP mô tả các thay đổi bảng: tạo mới, sửa cột, thêm index…
- Chạy lệnh `php artisan migrate` để áp dụng thay đổi lên database.
- Cho phép **đồng bộ cấu trúc database** giữa các môi trường phát triển, thử nghiệm và production.
- Kết hợp với **Seeder** để tạo dữ liệu mẫu tự động.

Ví dụ:


---

## 2.5 Eloquent ORM

**Eloquent ORM** là công cụ của Laravel để **làm việc với database bằng model**, giúp thao tác dữ liệu **như thao tác đối tượng PHP** thay vì viết SQL trực tiếp.

- Mỗi bảng tương ứng với **một Model**, ví dụ `Student` cho bảng `students`.
- Hỗ trợ các tính năng:
  - **CRUD**: create, read, update, delete
  - **Quan hệ giữa bảng**: `hasOne`, `hasMany`, `belongsTo`, `belongsToMany`
  - **Query Builder** tích hợp sẵn, dễ lọc và sắp xếp dữ liệu
- Kết hợp Blade, Eloquent giúp **hiển thị dữ liệu động trong view** nhanh chóng và an toàn.

---

## 2.6 Middleware & Authentication

**Middleware** là lớp trung gian xử lý **request trước khi vào Controller** hoặc **response trước khi trả về client**, giúp kiểm soát **quyền truy cập và bảo mật ứng dụng**.

- Ví dụ:
  - `auth` middleware: chỉ cho phép người dùng đã đăng nhập truy cập trang
  - `guest` middleware: chỉ cho phép người chưa đăng nhập
  - Middleware tuỳ chỉnh để kiểm tra vai trò, logging, hoặc lọc dữ liệu

**Authentication** là cơ chế **xác thực người dùng**, đảm bảo chỉ những người hợp lệ mới truy cập các chức năng riêng tư.

- Laravel hỗ trợ sẵn **login, register, logout, password reset**
- Kết hợp với middleware `auth` để bảo vệ các route nhạy cảm
- Sử dụng **guards và providers** để quản lý nhiều loại người dùng (teacher, student…)


