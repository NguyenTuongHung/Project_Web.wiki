# User Story 4: Controller

# Model View Controller

### Controller

    php artisan make:controller ProductController

app/Http/Controllers/ProductController.php:

    <?php
      
        namespace App\Http\Controllers;

        use Illuminate\Http\Request;
        use App\Models\Product;
        class ProductController extends Controller
        {
            public function index(){
                $products = Product::all();
                return view('product', compact('products'));
            }
        }

    ?>

# User Story 5: View

# View

    php artisan make:view product

resources/views/product.blade.php


    <?php
      
        <!DOCTYPE html>
        <html lang="en">
        <head>
             <meta charset="UTF-8">
             <title>Danh sách sản phẩm Nội Thất Xanh</title>
             <!-- Link Bootstrap CSS -->
             <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
             <style>
                 body {
                     background-color: #e6f2e6; /* nền xanh nhạt */
                 }
                 h1 {
                     color: #2e7d32; /* xanh lá đậm */
                 }
                 thead {
                     background-color: #2e7d32; /* xanh lá đậm header */
                     color: white;
                 }
                 tbody tr:hover {
                     background-color: #a5d6a7; /* hover xanh lá nhạt */
                 }
                 table {
                     box-shadow: 0 0 10px rgba(0,0,0,0.1);
                 }
             </style>
          </head>
          <body>
          <div class="container my-5">
               <h1 class="text-center mb-4">Danh sách sản phẩm Nội Thất Xanh</h1>

               <div class="table-responsive">
                   <table class="table table-bordered align-middle text-center">
                       <thead>
                           <tr>
                               <th>Tên sản phẩm</th>
                               <th>Mã sản phẩm</th>
                               <th>Thương hiệu</th>
                               <th>Giá</th>
                               <th>Danh mục</th>
                           </tr>
                       </thead>
                      <tbody>
                           @foreach ($products as $product)
                           <tr>
                               <td>{{ $product->productName }}</td>
                               <td>{{ $product->productCode }}</td>
                               <td>{{ $product->productBrand }}</td>
                               <td>{{ number_format($product->price, 0, ',', '.') }} VND</td>
                               <td>{{ $product->category }}</td>
                           </tr>
                           @endforeach
                     </tbody>
                  </table>
               </div>
          </div>

          <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
          </body>
          </html>

    ?>

# User Story 6: Route

# Route

routes/web.php:

    <?php
      
          use App\Http\Controllers\ProductController;

          Route::get('product', [ProductController::class, 'index']);

    ?>

Sau bước này, khi truy cập http://localhost:8000/product, bạn sẽ thấy danh sách sản phẩm nội thất đã seed

# Output


<img src="{{ $product->image }}" alt="{{ $product->productName }}" class="img-fluid rounded" style="width: 200px; height: 200px; object-fit: cover;">




