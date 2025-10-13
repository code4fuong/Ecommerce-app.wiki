# User story 7: Database mode
Database model (mô hình cơ sở dữ liệu) là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu. Nói cách khác, nó là kiến trúc logic mô tả cách dữ liệu được lưu trữ, truy xuất và quản lý trong cơ sở dữ liệu.

### Các thành phần chính trong database model:
Bảng (Table) – lưu trữ dữ liệu theo hàng và cột (trong mô hình quan hệ).

Thuộc tính (Attribute) – các cột trong bảng, đại diện cho thông tin chi tiết.

Thực thể (Entity) – một đối tượng cụ thể trong code (ví dụ: sinh viên, sản phẩm...).

Quan hệ (Relationship) – mô tả mối liên kết giữa các thực thể.

## Code
```
use Illuminate\Database\Eloquent\Model;

class User extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
        'mobile',
        'password',
    ];
}
```

# User Story 8: Migration

## Miêu tả
Migration (di chuyển, chuyển đổi) là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu nâng cấp, tối ưu, hoặc thay đổi công nghệ.

## Code
```
php artisan make:migration create_users_table
```

### Code
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->string('utype')->default('USR')->comment('ADM for Admin and USR for User or Customer');
            $table->rememberToken();
            $table->timestamps();
        });

        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('users');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('sessions');
    }
};
```
# User story 9: ORM

## Miêu tả
ORM là một kỹ thuật lập trình cho phép bạn làm việc với cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, SQL Server…) bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì phải viết các câu lệnh SQL thủ công.

## Thực hiện
- Bước 1: key generate
```
php artisan key:generate
INFO  Application key set successfully.  
```

- Bước 2: migrate
```
php artisan migrate
```
- Bước 3: db:seed
```
php artisan db:seed
```
