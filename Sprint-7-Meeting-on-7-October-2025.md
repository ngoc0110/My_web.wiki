# Sprint 7 — RESTful API & API Controller

## Mục tiêu
1. Tạo API để thao tác dữ liệu **Student** (CRUD) theo chuẩn RESTful.  
2. Tách biệt **API Controller** với Controller web.  
3. Cho phép test **POST/GET/PUT/DELETE** qua **Postman**.  
4. Dùng **JSON request/response** cho API.

---

## 1. Tạo API Controller

Chạy lệnh artisan:

```bash
php artisan make:controller API/StudentApiController --api
```
## 2. Routes API
- Trong routes/api.php:
```php
use App\Http\Controllers\API\StudentApiController;

Route::middleware('auth:sanctum')->group(function () {
    Route::get('/students', [StudentApiController::class, 'index']);          // Danh sách sinh viên
    Route::get('/students/{id}', [StudentApiController::class, 'show']);      // Chi tiết sinh viên
    Route::post('/students', [StudentApiController::class, 'store']);         // Tạo mới
    Route::put('/students/{id}', [StudentApiController::class, 'update']);    // Cập nhật
    Route::delete('/students/{id}', [StudentApiController::class, 'destroy']); // Xóa
});
```
## 3. StudentApiController
```php
<?php

namespace App\Http\Controllers\API;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\User;
use App\Models\StudentProfile;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\DB;

class StudentApiController extends Controller
{
    public function index()
    {
        $students = StudentProfile::with('user')->get();
        return response()->json($students);
    }

    public function show($id)
    {
        $student = StudentProfile::with('user')->find($id);
        if (!$student) return response()->json(['error' => 'Student not found'], 404);
        return response()->json($student);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'dob' => 'required|date',
            'email' => 'required|email|unique:users,email',
            'phone_number' => 'required|string|max:15',
            'password' => 'required|string|min:6',
        ]);

        try {
            DB::transaction(function () use ($validated, &$student) {
                $profile = StudentProfile::create([
                    'name' => $validated['name'],
                    'dob' => $validated['dob'],
                    'email' => $validated['email'],
                    'phone_number' => $validated['phone_number'],
                    'student_id' => 'S' . date('y') . '0' . (StudentProfile::max('id') + 1)
                ]);
                $student = User::create([
                    'name' => $validated['name'],
                    'username' => $profile->student_id,
                    'email' => $validated['email'],
                    'password' => Hash::make($validated['password']),
                    'role' => 'student',
                    'profile_id' => $profile->id,
                ]);
            });

            return response()->json([
                'success' => true,
                'message' => 'Student created successfully',
                'student' => $student
            ], 201);
        } catch (\Exception $e) {
            return response()->json(['error' => $e->getMessage()], 500);
        }
    }

    public function update(Request $request, $id)
    {
        $student = User::with('profile')->find($id);
        if (!$student) return response()->json(['error' => 'Student not found'], 404);

        $validated = $request->validate([
            'name' => 'sometimes|string|max:255',
            'dob' => 'sometimes|date',
            'email' => 'sometimes|email|unique:users,email,' . $id,
            'phone_number' => 'sometimes|string|max:15',
            'password' => 'nullable|string|min:6',
        ]);

        try {
            DB::transaction(function () use ($validated, $student) {
                if (!empty($validated['password'])) $validated['password'] = Hash::make($validated['password']);
                else unset($validated['password']);

                $student->update($validated);
                $student->profile->update($validated);
            });

            return response()->json(['success' => true, 'message' => 'Student updated successfully']);
        } catch (\Exception $e) {
            return response()->json(['error' => $e->getMessage()], 500);
        }
    }

    public function destroy($id)
    {
        $student = User::with('profile')->find($id);
        if (!$student) return response()->json(['error' => 'Student not found'], 404);

        try {
            DB::transaction(function () use ($student) {
                $student->profile->delete();
                $student->delete();
            });
            return response()->json(['success' => true, 'message' => 'Student deleted successfully']);
        } catch (\Exception $e) {
            return response()->json(['error' => $e->getMessage()], 500);
        }
    }
}
```
## 4. DEMO
**GET danh sách sinh viên**

<img width="1918" height="1011" alt="Ảnh chụp màn hình 2025-10-18 110842" src="https://github.com/user-attachments/assets/39e30dd5-e636-4193-9ec7-6658b27d2f67" />



**PUT danh sách sinh viên**

<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/eb1671a5-022d-42b6-b35f-9d0619651f2f" />

**POST danh sách sinh viên**


<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/eb1671a5-022d-42b6-b35f-9d0619651f2f" />

**DELETE danh sách sinh viên**


<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/eb1671a5-022d-42b6-b35f-9d0619651f2f" />




