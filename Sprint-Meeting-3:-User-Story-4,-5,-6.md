# User Story 4: Controller

### Tất cả đoạn code dưới đây là ứng dụng vào bài 

# Model View Controller

### Controller

    php artisan make:Controller ProductController

Display all products

    <?php
      
        namespace App\Http\Controllers;

        use Illuminate\Http\Request;
        use App\Models\Product;
        class ProductController extends Controller
        {
            // Trang chủ: hiển thị sản phẩm & sale
            public function index()
            {
                 $products = Product::orderBy('created_at','desc')->get();
                 $saleProducts = Product::where('is_sale', true)->orderBy('updated_at','desc')->get();
                 return view('welcome', compact('products','saleProducts'));
            }
        }

    ?>

# User Story 5: View

# View

    php artisan make:View Product

Simple html

    <?php
      
        <thead>
                <tr>
                  <th>Product</th>
                </tr>
      
        </thead>
        <tbody>
        
        
        </tbody>

    ?>

# User Story 6: Route

# Route

    <?php
      
        Route::get('product', [ProductController::class, 'index']);

        Route::get('/testController', 'App\Http\Controllers\webN09@test');

    ?>


