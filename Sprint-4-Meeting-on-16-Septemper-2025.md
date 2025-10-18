# Sprint 4: Tích hợp Cơ sở dữ liệu & Eloquent CRUD

## 1. Giới thiệu
Trong Sprint 4, nhóm tập trung vào việc **tích hợp cơ sở dữ liệu MySQL** với ứng dụng Laravel và **thực hiện các thao tác CRUD (Create – Read – Update – Delete)** bằng **Eloquent ORM**.  

Mục tiêu là giúp ứng dụng quản lý dữ liệu sinh viên một cách **dễ dàng, chính xác và bảo trì tốt**.

---

## 2. Mục tiêu
- Cấu hình kết nối cơ sở dữ liệu MySQL với Laravel.  
- Tạo bảng cơ sở dữ liệu bằng **Migration**.  
- Thực hiện các thao tác CRUD bằng **Eloquent ORM**.  
- Kết nối **Route – Controller – View** để quản lý dữ liệu trên giao diện người dùng.  

---

## 3. Kiến thức cần có

### 3.1 Cơ sở dữ liệu MySQL
- Kiểu dữ liệu cơ bản: `INT`, `VARCHAR`, `TEXT`, `DATE`, `BOOLEAN`  
- Khóa chính (`Primary Key`), khóa ngoại (`Foreign Key`)  
- Tạo, sửa, xóa bảng

### 3.2 Laravel Migration
- Migration giúp quản lý cơ sở dữ liệu theo code  
- Tạo migration:
```bash
php artisan make:migration create_students_table --create=students
```
- migration:
```bash
php artisan migrate
```

- Rollback migration:
```bash
php artisan migrate:rollback
```
### 3.3 Eloquent ORM
- Model đại diện cho bảng trong cơ sở dữ liệu
- Tạo model:
```bash
php artisan make:model Student
```
- Cấu hình model:
```bash
protected $fillable = ['name', 'age'];
```
- CRUD với Eloquent

1. Create
```bash
Student::create(['name' => 'Nguyen Van ', 'age' => 20]);
```

2. Read
```bash
$students = Student::all();
$student = Student::find(1);
```

3. Update
```bash
$student = Student::find(1);
$student->update(['age' => 21]);
```

4. Delete
```bash
$student = Student::find(1);
$student->delete();
```

### 3.4 Route – Controller – View (MVC)
- **Route:** định nghĩa đường dẫn URL
```bash
Route::resource('students', StudentController::class);
```
- **Controller:** xử lý logic CRUD và trả dữ liệu cho view
```bash
public function index() {
    $students = Student::all();
    return view('students.index', compact('students'));
}
```
- **View (Blade):** hiển thị dữ liệu trên giao diện
```bash
@foreach($students as $student)
    <p>{{ $student->name }} - {{ $student->age }}</p>
@endforeach
```


## 4. CODE
### 4.1  Migration – tạo bảng student_profiles
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateStudentProfilesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('student_profiles', function (Blueprint $table) {
            $table->id();
            $table->dateTime('dob');
            $table->string('student_id')->unique();
            $table->string('phone_number');
            $table->enum('gender',['Nam', 'Nữ']);
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('student_profiles');
    }
}
```
### 4.2 Model - scores (Eloquent, quan hệ 1–N)
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Score extends Model
{
    use HasFactory;

    protected $fillable = [
        'student_profile_id',
        'class_id',
        'tp1',
        'tp2',
        'qt',
        'ck',
        'tk',
    ];

    public function classroom() {
        return $this->belongsTo(Classroom::class, 'class_id');
    }

    public function student() {
        return $this->belongsTo(StudentProfile::class, 'student_profile_id');
    }
    
    public $table = "scores";
}
```
Chú thích
- Một student_profile có thể có nhiều scores → quan hệ 1–N.
- Một score thuộc về một student_profile và một classroom.
- fillable giúp bảo vệ mass assignment.
- public $table = "scores"; chỉ rõ bảng liên kết trong DB

### 4.3 Routes - Quản lý điểm (Scores)
```php
Route::middleware('auth')->group(function () {
    Route::get('/scores/create', [ScoreController::class,'add'])->name('scores.add');
    Route::post('/scores/create', [ScoreController::class,'create'])->name('scores.create');
    Route::get('/scores/update/{id}', [ScoreController::class,'edit'])->name('scores.edit');
    Route::post('/scores/update/{id}', [ScoreController::class,'update'])->name('scores.update');
    Route::get('/scores/delete/{id}', [ScoreController::class,'delete'])->name('scores.delete');
    Route::get('/scores/subject/{id}', [ScoreController::class,'bySubject'])->name('scores.subject');
    Route::get('/scores/student/{id}', [ScoreController::class,'byStudent'])->name('scores.student');
    Route::get('/scores/student/{student_id}/class/{class_id}', [ScoreController::class,'thisSubjectStudent'])->name('scores.thisSubjectStudent');
});
```

### 4.4 Controller - Stores
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Score as MainModel;
use App\Models\Subject;
use App\Models\User;
use App\Models\RequestEditScore;
use App\Models\Classroom;
use App\Models\StudentProfile;
use Illuminate\Support\Facades\DB;

class ScoreController extends Controller
{
    public function viewSubjects()
    {
        $data['classes'] = Classroom::all();
        $data['rows'] = Subject::all();
        $data['students'] = StudentProfile::with('user')->get();
        return view('scores.subject.list', $data);
    }

    public function bySubject($id)
    {
        $data['rows'] = MainModel::where('subject_id', $id)->get();
        $data['rec'] = Subject::findOrFail($id);
        return view('scores.subject.index', $data);
    }

    public function viewStudents()
    {
        $data['rows'] = StudentProfile::with('user')->get();
        return view('scores.student.list')->with($data);
    }

    public function byStudent($id)
    {
        $data['rows'] = MainModel::where('student_profile_id', $id)->get();
        $data['rec'] = StudentProfile::findOrFail($id);
        return view('scores.student.index', $data);
    }

    public function thisSubjectStudent($student_id, $class_id)
    {
        $rec = StudentProfile::findOrFail($student_id);
        $rows = MainModel::with('classroom.subject')->where('student_profile_id', $student_id)->get();

        return view('scores.student.index', compact ('rec','rows'));
    }

    public function viewSemesters()
    {
        if(auth()->user()->role == 'student') {
            $user = auth()->user();
            $semesters = [];
            $scores = MainModel::where('student_profile_id', $user->profile->id)->get();
            foreach($scores as $score) {
                if(!in_array($score->subject->semester, $semesters))
                    $semesters[] = $score->subject->semester;
            }
            sort($semesters);
            foreach($semesters as $index => $semester) {
                $semesters[$index] = ['semester' => $semester];
            }
            $data['rows'] = $semesters;
        } else
            $data['rows'] = Subject::select('semester')->distinct()->orderBy('semester', 'DESC')->get();
        return view('scores.semester.list', $data);
    }

    public function bySemester(Request $request, $semester)
    {
        $classID = Subject::where('semester', $semester)->pluck('id');
        $rows = MainModel::with('classroom.subject', 'student')->whereIn('class_id', $classID)->get();

        return view('scores.semester.index', [
            'rec' => $semester,
            'rows' => $rows
        ]);
    }

    public function viewClassrooms()
    {
        $data['rows'] = Classroom::all();
        return view('scores.classroom.list', $data);
    }

    public function byClassroom(Request $request, $id)
    {
        $data['rec'] = Classroom::findOrFail($id);
        $data['rows'] = MainModel::all();
        $data['rows_filtered'] = [];
        foreach ($data['rows'] as $row) {
            if ($row->classroom->id == $id) {
                array_push($data['rows_filtered'], $row);
            }
        }
        $data['rows'] = $data['rows_filtered'];
        return view('scores.classroom.index', $data);
    }

    public function add()
    {
        $data['classes'] = Classroom::all();
        $data['students'] = StudentProfile::with('user')->get();
        return view('scores.form')->with($data);
    }

    public function create(Request $request)
    {
        try {
            $params = $request->all();
            DB::transaction(function () use ($params) {
                MainModel::create([
                    'student_profile_id' => $params['student_profile_id'],
                    'class_id' => $params['class_id'],
                    'tp1' => $params['tp1'],
                    'tp2' => $params['tp2'],
                    'qt' => $params['qt'],
                    'ck' => $params['ck'],
                    'tk' => ($params['tp1']+$params['tp2'])*10/100 + $params['qt']*40/100 + $params['ck']*0.5,
                ]);
            });
            return redirect()->route('scores.students')->withSuccess("Đã thêm");
        } catch (\Exception $e) {
            return redirect()->back()->withError($e->getMessage())->withInput();
        }
    }

    public function edit($id)
    {
        $data['classes'] = Classroom::all();
        $data['students'] = User::where('role', 'student')->get();
        $data['rec'] = MainModel::findOrFail($id);
        return view('scores.form')->with($data);
    }

    public function update(Request $request, $id)
    {
        try {
            $rec = MainModel::findOrFail($id);
            $params = $request->all();
            DB::transaction(function () use ($params, $rec) {
                $rec->update($params);
            });
            return redirect()->route('scores.students')->withSuccess("Đã cập nhật");
        } catch (\Exception $e) {
            return redirect()->back()->withError($e->getMessage())->withInput();
        }
    }

    public function delete($id)
    {
        try {
            $rec = MainModel::findOrFail($id);
            $rec->delete();
            return redirect()->back()->withSuccess("Đã xóa");
        } catch (\Exception $e) {
            return redirect()->back()->withError($e->getMessage());
        }
    }
}
```
4.5 View (Blade)

```php
@extends('layout.base')
@section('page_title', isset($rec) ? 'Cập nhật điểm cho sinh viên: ' .$rec->student->user->name : 'Thêm điểm')
@section('slot')
    <form id="form" class="text-start" method="POST" action="{{isset($rec) ? route('scores.update', ['id' => $rec->id]) : route('scores.create')}}">
    {{ csrf_field() }}
    <div class="container">
        <div class="row">
            <div class="col-md-4">
                <label class="form-label mt-3">Điểm thành phần 1 *</label>
                <div class="input-group input-group-outline">
                    <input type="number" step="0.01" name="tp1" class="form-control" required value="{{$rec->tp1 ?? old('tp1') ?? ''}}">
                </div>
            </div>
            <div class="col-md-4">
                <label class="form-label mt-3">Điểm thành phần 2</label>
                <div class="input-group input-group-outline">
                    <input type="number" step="0.01" name="tp2" class="form-control" value="{{$rec->tp2 ?? old('tp2') ?? ''}}">
                </div>
            </div>
            <div class="col-md-4">
                <label class="form-label mt-3">Điểm quá trình</label>
                <div class="input-group input-group-outline">
                    <input type="number" step="0.01" name="qt" class="form-control" value="{{$rec->qt ?? old('qt') ?? ''}}">
                </div>
            </div>
        </div>
        <div class="row">
            <div class="col-md-6">
                <label class="form-label mt-3">Điểm cuối kì</label>
                <div class="input-group input-group-outline">
                    <input type="number" step="0.01" name="ck" class="form-control" value="{{$rec->ck ?? old('ck') ?? ''}}">
                </div>
            </div>
        </div>
        @if (!isset($rec))
        <div class="row">
            <div class="col-md-6">
                <label class="form-label mt-3">Chọn sinh viên *</label>
                <div class="overflow-auto" style="max-height: 50vh;">
                    @foreach($students as $row)
                    <div class="form-check">
                        <input class="form-check-input" type="radio" name="student_profile_id" id="{{$row->id}}"
                            value="{{$row->id}}" {{ ($rec->student_profile_id ?? old('student_profile_id')) == $row->id ? 'checked' : '' }}>
                        <label class="custom-control-label" for="{{$row->id}}">{{$row->user->name}}</label>
                    </div>
                    @endforeach
                </div>
            </div>
            <div class="col-md-6">
                <label class="form-label mt-3">Chọn lớp *</label>
                <div class="overflow-auto" style="max-height: 50vh;">
                    @foreach($classes as $row)
                    <div class="form-check">
                        <input class="form-check-input" type="radio" name="class_id" id="{{$row->id}}"
                            value="{{$row->id}}" {{ ($rec->class_id ?? old('class_id')) == $row->id ? 'checked' : '' }}>
                        <label class="custom-control-label" for="{{$row->id}}">{{$row->name}}</label>
                    </div>
                    @endforeach
                </div>
            </div>
        </div>
        @endif
    </div>

    <input type="submit" class="btn bg-gradient-info my-4 mb-2" value="{{ isset($rec) ? 'Cập nhật' : 'Thêm'}}">
</form>
@stop
```

GIAO DIỆN - Thêm điểm

<img width="1917" height="951" alt="Ảnh chụp màn hình 2025-10-18 101643" src="https://github.com/user-attachments/assets/d76781ad-7f1e-42cf-ad70-11af77e1b97f" />


