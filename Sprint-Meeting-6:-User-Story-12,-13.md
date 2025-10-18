# User Story 12: Authentication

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

  - Route: 

        <?php

          Route::middleware('auth:admin')->group(function () {
              Route::get('/dashboard', [AdminDashboardController::class, 'index'])->name('admin.dashboard');
          });

        ?>

# User Story 13: Blade Template

# Blade Template

### Định nghĩa:

  - Blade là template engine (bộ tạo mẫu giao diện) được tích hợp sẵn trong Laravel

### Dùng để:

  - Tạo giao diện HTML một cách tái sử dụng, gọn gàng và linh hoạt

  - Dễ dàng chèn dữ liệu từ Controller hoặc Model vào trang web

  - Hỗ trợ cấu trúc kế thừa (layout inheritance) – giúp tránh lặp code

  - Có cú pháp đơn giản (@if, @foreach, @extends, @section, v.v)

Tất cả các file giao diện trong Blade có đuôi:

    *.blade.php

### Cấu trúc Blade trong dự án “Nội Thất Xanh”

### Ví dụ cấu trúc thư mục:

    resources/views/
    ├── layouts/
    │   ├── app.blade.php          # Giao diện tổng thể (header, footer)
    │   └── admin.blade.php        # Giao diện dành riêng cho admin
    ├── home.blade.php             # Trang chủ
    ├── products/
    │   ├── index.blade.php        # Danh sách sản phẩm nội thất
    │   ├── show.blade.php         # Chi tiết sản phẩm
    │   └── create.blade.php       # Form thêm sản phẩm (Admin)
    ├── cart/
    │   └── index.blade.php        # Giỏ hàng
    ├── checkout/
    │   └── index.blade.php        # Thanh toán
    └── profile/
        └── edit.blade.php         # Trang cá nhân

### Ví dụ minh họa

resources/views/layouts/app.blade.php

Giao diện tổng thể (layout cha):

    <?php

         <!DOCTYPE html>
         <html lang="vi">
         <head>
              <meta charset="utf-8">
              <meta name="viewport" content="width=device-width, initial-scale=1">
              <title>@yield('title', config('app.name','Nội Thất Xanh'))</title>

              <!-- CSRF token -->
              <meta name="csrf-token" content="{{ csrf_token() }}">

              <!-- Tailwind CSS / Vite -->
              @if (file_exists(public_path('build')))
                  <link rel="stylesheet" href="{{ asset('build/assets/app.css') }}">
                  <script type="module" src="{{ asset('build/assets/app.js') }}" defer></script>
              @else
                  <script src="https://cdn.tailwindcss.com"></script>
              @endif

              <!-- FontAwesome -->
              <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">

              <!-- Custom style -->
              <style>
                  @keyframes fadeIn { from {opacity:0; transform:translateY(20px);} to {opacity:1; transform:translateY(0);} }
                  .animate-fadeIn { animation: fadeIn 0.45s ease forwards; }
              </style>
          </head>
          <body class="bg-green-50 font-sans text-gray-800">

              <!-- Header -->
              <header class="bg-white shadow-md fixed w-full z-50">
                  <div class="container mx-auto flex justify-between items-center py-4 px-6">
                       <a href="{{ route('home') }}" class="text-2xl font-bold text-green-700">Nội Thất Xanh</a>
                       <nav class="space-x-6 flex items-center">
                            <a href="{{ route('home') }}" class="text-green-700 hover:text-green-900 transition">Trang chủ</a>
                            <a href="#map" class="text-green-700 hover:text-green-900 transition">Bản đồ</a>
                            <a href="#products" class="text-green-700 hover:text-green-900 transition">Sản phẩm</a>
                            <a href="#contact" class="text-green-700 hover:text-green-900 transition">Liên hệ</a>
                            @auth
                                <a href="{{ route('orders.history') }}" class="text-green-700 hover:text-green-900 transition">Lịch sử đơn hàng</a>
                                <div class="flex items-center space-x-3 ml-4">
                                     @if(auth()->user()->avatar)
                                         <img src="{{ asset('storage/' . auth()->user()->avatar) }}" class="w-8 h-8 rounded-full">
                                     @endif
                                     <span class="text-green-900 font-semibold">Xin chào, {{ auth()->user()->name }}</span>
                                     <form method="POST" action="{{ route('logout') }}" class="inline ml-2">
                                         @csrf
                                         <button type="submit" class="text-green-700 hover:text-green-900 transition">Đăng xuất</button>
                                     </form>
                                </div>
                            @else
                                <button onclick="openAuthModal('login')" class="text-green-700 hover:text-green-900 transition ml-4">Đăng nhập</button>
                                <button onclick="openAuthModal('register')" class="text-green-700 hover:text-green-900 transition ml-2">Đăng ký</button>
                            @endauth
                        </nav>
                    </div>
                 </header>

                 <!-- Main content -->
                 <main class="mt-20 min-h-[70vh] container mx-auto px-6">
                     @yield('content')
                 </main>

                 <!-- Footer -->
                 <footer class="bg-green-700 text-white py-8 mt-10">
                     <div class="container mx-auto px-6 flex flex-col md:flex-row justify-between items-center">
                          <p>© {{ date('Y') }} Nội Thất Xanh. All rights reserved.</p>
                          <div class="flex space-x-4 mt-4 md:mt-0">
                               <a href="#" class="hover:text-green-300 transition">Facebook</a>
                               <a href="#" class="hover:text-green-300 transition">Instagram</a>
                               <a href="#" class="hover:text-green-300 transition">TikTok</a>
                          </div>
                      </div>
                  </footer>

                  @stack('scripts')
               </body>
               </html>

    ?>


resources/views/products/index.blade.php

Giao diện danh sách sản phẩm (kế thừa layout cha):

    <?php

         @extends('layouts.app')

         @section('title', 'Danh sách sản phẩm')

         @section('content')
         <div class="container">
              <h2>Danh sách sản phẩm nội thất</h2>

              <div class="grid grid-cols-3 gap-4">
                   @foreach($products as $product)
                       <div class="card">
                            <img src="{{ asset('storage/'.$product->image) }}" alt="{{ $product->name }}">
                            <h3>{{ $product->name }}</h3>
                            <p>{{ number_format($product->price) }} VND</p>
                            <a href="{{ route('products.show', $product->id) }}" class="btn">Xem chi tiết</a>
                        </div>
                   @endforeach
               </div>
           </div>
           @endsection

    ?>

resources/views/products/show.blade.php

Chi tiết sản phẩm:

    <?php

         @extends('layouts.app')

         @section('title', $product->name)

         @section('content')
         <div class="product-detail">
              <img src="{{ asset('storage/'.$product->image) }}" alt="{{ $product->name }}">
              <h2>{{ $product->name }}</h2>
              <p>Giá: {{ number_format($product->price) }} VND</p>
              <p>Mô tả: {{ $product->description }}</p>

              <form action="{{ route('cart.add', $product->id) }}" method="POST">
                  @csrf
                  <button type="submit">Thêm vào giỏ hàng</button>
              </form>
           </div>
           @endsection

    ?>






