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

# User Story 11: CRUD

### Yêu cầu:

  - Hiểu về Giao thức truyền siêu văn bản (HTTP)

      - Yêu cầu (Request): Khách hàng gửi yêu cầu tới máy chủ để nhận hoặc gửi dữ liệu

      - Phản hồi (Response): Máy chủ trả về phản hồi (bao gồm mã trạng thái và dữ liệu)

      - Giới thiệu: CRUD là các thao tác cơ bản trong quản lý dữ liệu:

          CREATE: Thêm sản phẩm

          READ: Xem thông tin sản phẩm

           UPDATE: Cập nhật sản phẩm

           DELETE: Xóa sản phẩm

  - Kiến trúc Client-Server:
      - Client (trình duyệt) gửi yêu cầu đến Server, Server xử lý và trả kết quả

# Hình minh họa kiến trúc Client-Server

![IMG_0008](https://github.com/user-attachments/assets/6feb459f-bf0e-4f9e-846b-0ca7a1c4eeb3)


# 1. Get Request

  - Khách hàng gửi yêu cầu để nhận dữ liệu

### Ví dụ: Xem chi tiết sản phẩm nội thất (READ)

Controller

    <?php

          public function show($id)
          {
               $product = Product::findOrFail($id);
               return view('products.show', compact('product'));
          }

    ?>

Route

    <?php

          Route::get('/{id}', [ProductController::class, 'show'])->name('show');

    ?>

### Ví dụ GET Request để sửa sản phẩm (Edit)

Controller

    <?php

          public function edit($id)
          {
               $product = Product::findOrFail($id);
               return view('products.edit', compact('product'));
          }

    ?>

Route

    <?php

          Route::get('/{id}/edit', [ProductController::class, 'edit'])->name('edit');

    ?>

# 2. POST Request

  - Khách hàng gửi yêu cầu để gửi dữ liệu lên Server

### Ví dụ POST Request: Thêm sản phẩm nội thất

Controller

    <?php

          public function store(Request $request)
          {
                $request->validate([
                    'name' => 'required|string|max:255',
                    'description' => 'nullable|string',
                    'price' => 'required|numeric|min:0',
                    'stock' => 'required|integer|min:0',
                    'image' => 'nullable|image|mimes:jpeg,png,jpg,gif|max:2048'
                 ]);

                 $data = $request->only(['name', 'description', 'price', 'stock']);

                 // Xử lý upload hình ảnh
                 if ($request->hasFile('image')) {
                     $image = $request->file('image');
                     $imageName = time() . '_' . $image->getClientOriginalName();
                     $image->move(public_path('images/products'), $imageName);
                     $data['image'] = $imageName;
                  } 

             Product::create($data);
             return redirect()->route('products.index')->with('success', 'Thêm sản phẩm nội thất thành công!');
          }

    ?>

Route

    <?php

          Route::post('/', [ProductController::class, 'store'])->name('store');

    ?>

### Phản hồi (Response)

  - Máy chủ gửi phản hồi về Client:

       - Mã trạng thái HTTP (200: thành công, 404: không tìm thấy, 500: lỗi máy chủ…)

       - Dữ liệu (sản phẩm nội thất, thông báo thành công/thất bại…)

### Ví dụ phản hồi thành công khi thêm sản phẩm nội thất:

    <?php

          {
             "status": "success",
             "message": "Thêm sản phẩm nội thất thành công!",
             "data": {
                  "id": 12,
                  "name": "Bàn trà gỗ sồi",
                  "price": 2500000,
                  "stock": 10,
                  "image": "1697654321_ban-tra.jpg"
              }
          }

    ?>
             