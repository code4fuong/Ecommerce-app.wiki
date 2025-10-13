# CRUD

## 1. Kiến trúc tổng quan:

```
app/
 ├─ Http/
 │  ├─ Controllers/
 │  │   └─ AdminController.php   # Hàm brands(), add_brand(), brand_store(), brand_edit(), brand_update(), (gợi ý thêm destroy)
 │  └─ Middleware/
 │      └─ AuthAdmin.php         # Chặn truy cập admin nếu utype != ADM
 ├─ Models/
 │  └─ Brand.php                 # Model Brand
database/
 └─ migrations/
     ├─ 0001_01_01_000000_create_users_table.php
     └─ 2025_10_11_180528_add_image_to_brands_table.php  # thêm cột image cho brands
resources/
 └─ views/
    └─ admin/
        ├─ brands.blade.php     # danh sách brand
        ├─ brand-add.blade.php  # form tạo
        └─ brand_edit.blade.php # form sửa
routes/
 └─ web.php                     # Route resource-like cho Brand trong nhóm middleware admin
```

## 2. Route & Middleware
```
// routes/web.php
use App\Http\Controllers\AdminController;
use App\Http\Middleware\AuthAdmin;

Route::middleware(['auth', AuthAdmin::class])->group(function () {
    Route::get('/admin', [AdminController::class, 'index'])->name('admin.index');

    // BRAND CRUD
    Route::get('/admin/brands', [AdminController::class, 'brands'])->name('admin.brands');
    Route::get('/admin/brand/add', [AdminController::class, 'add_brand'])->name('admin.brand.add');
    Route::post('/admin/brand/store', [AdminController::class, 'brand_store'])->name('admin.brand.store');
    Route::get('/admin/brand/edit/{id}', [AdminController::class, 'brand_edit'])->name('admin.brand.edit');
    Route::put('/admin/brand/update', [AdminController::class, 'brand_update'])->name('admin.brand.update');

    // (Khuyến nghị) Thêm xoá:
    Route::delete('/admin/brand/{id}', [AdminController::class, 'brand_destroy'])->name('admin.brand.destroy');
});
```
## 3. Model & Migration

### Model
```
// app/Models/Brand.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Brand extends Model
{
    protected $fillable = ['name', 'slug', 'image']; // gợi ý: khai báo fillable
}
```
### Migration
```
Schema::create('brands', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('slug')->unique();
    $table->string('image')->nullable();
    $table->timestamps();
});
```
Chạy: php artisan migrate

## 4. Controller (Business Logic)

```
// app/Http/Controllers/AdminController.php
namespace App\Http\Controllers;

use App\Models\Brand;
use Carbon\Carbon;
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Illuminate\Support\Facades\File;
use Intervention\Image\Laravel\Facades\Image;

class AdminController extends Controller
{
    // READ (list)
    public function brands()
    {
        $brands = Brand::latest()->paginate(10); // gợi ý: phân trang
        return view('admin.brands', compact('brands'));
    }

    // CREATE - form
    public function add_brand()
    {
        return view('admin.brand-add');
    }

    // CREATE - store
    public function brand_store(Request $request)
    {
        $request->validate([
            'name'  => 'required|string|max:255',
            // Không yêu cầu slug từ form vì sẽ tự sinh từ name
            'image' => 'nullable|mimes:png,jpg,jpeg|max:2048',
        ]);

        $brand = new Brand();
        $brand->name = $request->name;
        $brand->slug = Str::slug($request->name);

        // xử lý ảnh (nếu có)
        if ($request->hasFile('image')) {
            $fileName = Carbon::now()->timestamp . '.' . $request->file('image')->extension();
            $this->generateBrandThumbnail($request->file('image'), $fileName);
            $brand->image = $fileName;
        }

        $brand->save();
        return redirect()->route('admin.brands')->with('status', 'Brand created successfully!');
    }

    // UPDATE - form
    public function brand_edit($id)
    {
        $brand = Brand::findOrFail($id);
        return view('admin.brand_edit', compact('brand'));
    }

    // UPDATE - save
    public function brand_update(Request $request)
    {
        $request->validate([
            'id'    => 'required|exists:brands,id',
            'name'  => 'required|string|max:255',
            'image' => 'nullable|mimes:png,jpg,jpeg|max:2048',
        ]);

        $brand = Brand::findOrFail($request->id);
        $brand->name = $request->name;
        $brand->slug = Str::slug($request->name);

        if ($request->hasFile('image')) {
            // xoá ảnh cũ (nếu có)
            if ($brand->image && File::exists(public_path('uploads/brands/'.$brand->image))) {
                File::delete(public_path('uploads/brands/'.$brand->image));
            }

            $fileName = Carbon::now()->timestamp . '.' . $request->file('image')->extension();
            $this->generateBrandThumbnail($request->file('image'), $fileName);
            $brand->image = $fileName;
        }

        $brand->save();
        return redirect()->route('admin.brands')->with('status', 'Brand has been updated successfully!');
    }

    // DELETE (khuyến nghị thêm)
    public function brand_destroy($id)
    {
        $brand = Brand::findOrFail($id);

        if ($brand->image && File::exists(public_path('uploads/brands/'.$brand->image))) {
            File::delete(public_path('uploads/brands/'.$brand->image));
        }

        $brand->delete();
        return redirect()->route('admin.brands')->with('status', 'Brand deleted!');
    }

    // Xử lý thumbnail bằng Intervention Image
    private function generateBrandThumbnail($image, $imageName)
    {
        $destinationPath = public_path('uploads/brands');
        if (!File::exists($destinationPath)) {
            File::makeDirectory($destinationPath, 0755, true);
        }

        // API Intervention Image v3 (đúng với package bạn đang dùng)
        $img = Image::read($image->path());
        // Cắt/bao phủ khung vuông, sau đó resize lưu ra file
        $img->cover(124, 124, 'top');
        $img->resize(124, 124)->save($destinationPath . '/' . $imageName);
    }
}
```
## Demo:
![alt](https://github.com/code4fuong/MyWebApp/blob/main/Screenshot%202025-10-13%20183925.png)



