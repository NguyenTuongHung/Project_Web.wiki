# User Story 9: Eloquent ORM

# Eloquent ORM (Dự án Nội Thất)

### Định nghĩa:

  - Eloquent ORM là một Object-Relational Mapper (ORM) được sử dụng trong framework Laravel (PHP)

  - Nó cho phép tương tác với cơ sở dữ liệu bằng cách sử dụng các lớp (class) mô hình (Model) và phương thức (method) PHP, thay vì phải viết các truy vấn SQL thuần túy

### Dùng để:

  - Đại diện cho mỗi bảng trong database là một Model

  - Cung cấp cú pháp rõ ràng để thao tác CRUD (Create, Read, Update, Delete)

### Ví dụ: Model User đại diện cho bảng users

    <?php

        use App\Models\User;

        $users = User::all();


        $user = new User();
        $user->name = "Admin";
        $user->email = "hello@example.com";
        $user->save();

        $user = User::find(1);

    ?>

# User Story 10: Middleware

# Middleware

### Định nghĩa: 

  - Là một “lớp lọc” mà mọi yêu cầu (request) đi qua trước khi đến controller và phản hồi (response) quay lại cho client

### Dùng để:

  - Kiểm tra xác thực (authentication)

  - Kiểm tra phân quyền (authorization)

  - Ghi log hoạt động

  - Xử lý CORS, bảo mật, chuyển hướng

  - Thêm, chỉnh sửa dữ liệu trong request hoặc response

### Ví dụ:

app/Http/Middleware/AdminMiddleware.php

    <?php

         public function handle(Request $request, Closure $next)
         {
              if (Auth::check() && Auth::user()->role === 'admin') {
                  return $next($request);
              }

              abort(403, 'Không có quyền truy cập');
         }

    ?>

# User Story 11: Authentication

# Authentication

### Định nghĩa:

  - Authentication (Xác thực) là quá trình xác minh danh tính của người dùng khi họ truy cập hệ thống hoặc ứng dụng

  - Nói cách khác: hệ thống muốn chắc chắn rằng người đăng nhập thật sự là người họ nói (ví dụ: đúng tài khoản và mật khẩu)

### Dùng để: 

  - Bảo mật thông tin người dùng

     - Chỉ những người được phép mới truy cập dữ liệu nhạy cảm (ví dụ: thông tin đơn hàng, khách hàng).

  - Phân quyền truy cập

     - Kết hợp với Authorization để phân quyền: ai là admin, ai là nhân viên, ai là khách hàng.

  - Ngăn chặn truy cập trái phép

     - Tránh các hacker hoặc người dùng không xác thực thao tác trên hệ thống.

  - Theo dõi hoạt động người dùng

     - Khi biết chắc danh tính, hệ thống có thể ghi lại lịch sử hành động (ví dụ: ai thêm sản phẩm, sửa thông tin, xóa hóa đơn…)

### Ví dụ:

  - Admin: thêm/sửa/xóa sản phẩm nội thất, quản lý đơn hàng, xem báo cáo

  - Customer: xem sản phẩm, đặt hàng, xem lịch sử đơn hàng của mình

     <?php

          Route::middleware('auth:admin')->group(function () {
              Route::get('/dashboard', [AdminDashboardController::class, 'index'])->name('admin.dashboard');
          });

    ?>


  







         

    