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




  







         

    