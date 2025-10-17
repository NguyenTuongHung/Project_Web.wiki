# User Story 7: Database mode

# Database

### Định nghĩa:

  - Trong Laravel, Database là nơi lưu trữ dữ liệu của ứng dụng quản lý nội thất. Laravel hỗ trợ nhiều hệ quản trị CSDL: MySQL, PostgreSQL, SQLite, SQL Server…

  - Laravel cung cấp API đơn giản để kết nối và truy vấn dữ liệu thông qua Query Builder hoặc Eloquent ORM

### Dùng để:

  - Lưu thông tin khách hàng, sản phẩm nội thất, danh mục, đơn hàng…

  - Truy xuất, cập nhật, xóa dữ liệu một cách có tổ chức

### Ví Dụ: File cấu hình kết nối CSDL:config/database.php (code lấy ra từ my project: 🏠 Nội Thất Xanh)

    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=laravel
    DB_USERNAME=root
    DB_PASSWORD=

# User Story 8: Migration

# Migration

### Định nghĩa:

  - Migration là “version control” cho cơ sở dữ liệu trong Laravel

  - Nó cho phép định nghĩa cấu trúc bảng (schema) bằng PHP code thay vì viết SQL thủ công

### Dùng để:

  - Tạo, sửa đổi, xóa bảng hoặc cột dễ dàng

  - Giúp đồng bộ database giữa nhiều môi trường (dev, test, production)

### Ví dụ: Tạo migration cho bảng users (code lấy ra từ my project: 🏠 Nội Thất Xanh)

    php artisan make:migration create_users_table

File migration (database/migrations/..._create_users_table.php):

    <?php
    
        public function up(): void
        {
            Schema::create('users', function (Blueprint $table) {
                $table->id();
                $table->string('name');
                $table->string('email')->unique();
                $table->timestamp('email_verified_at')->nullable();
                $table->string('password');
                $table->rememberToken();
                $table->timestamps();
            });

         }

         public function down(): void
         {
             Schema::dropIfExists('users');
             Schema::dropIfExists('password_reset_tokens');
             Schema::dropIfExists('sessions');
          }

    ?>

### Chạy migration

    php artisan migrate
        


  
