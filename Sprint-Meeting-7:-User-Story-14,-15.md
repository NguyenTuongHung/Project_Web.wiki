# User Story 14: Phát triển RESTful API trong Laravel

### Miêu tả:

  - RESTful API là kiểu thiết kế API tuân theo nguyên tắc REST (Representational State Transfer), sử dụng HTTP làm giao thức giao tiếp giữa client và server

  - Mỗi URL đại diện cho một resource (tài nguyên) và hỗ trợ các phương thức HTTP phổ biến như:

       - GET – Lấy dữ liệu

       - POST – Tạo mới dữ liệu

       - PUT/PATCH – Cập nhật dữ liệu

       - DELETE – Xóa dữ liệu

  - Laravel hỗ trợ phát triển RESTful API mạnh mẽ thông qua Route Resource, Controller, và Response JSON, giúp hệ thống NoiThatXanh dễ dàng mở rộng và tích hợp với frontend (React, Vue, v.v)

### Ví dụ:

routes/api.php

     <?php

          use App\Http\Controllers\Api\ProductController;

          Route::apiResource('products', ProductController::class);

     ?>

app/Http/Controllers/Api/ProductController.php

     <?php

           namespace App\Http\Controllers\Api;

           use App\Http\Controllers\Controller;
           use App\Models\Product;
           use Illuminate\Http\Request;

           class ProductController extends Controller
           {
                  // Lấy danh sách sản phẩm
                 public function index()
                 {
                     return response()->json(Product::all(), 200);
                 }

                 // Lấy chi tiết sản phẩm
                 public function show($id)
                 {
                     $product = Product::find($id);
                     if (!$product) {
                          return response()->json(['message' => 'Sản phẩm không tồn tại'], 404);
                     }
                     return response()->json($product, 200);
                 }

                 // Tạo sản phẩm mới
                 public function store(Request $request)
                 {
                      $validated = $request->validate([
                      'name'  => 'required|string|max:255',
                      'price' => 'required|numeric|min:0',
                      ]);

                      $product = Product::create($validated);
                      return response()->json($product, 201);
                 }

                 // Cập nhật sản phẩm
                 public function update(Request $request, $id)
                 {
                        $product = Product::findOrFail($id);
                        $product->update($request->all());
                        return response()->json(['message' => 'Cập nhật thành công', 'data' => $product]);
                 }

                 // Xóa sản phẩm
                 public function destroy($id)
                 {
                        Product::destroy($id);
                        return response()->json(['message' => 'Đã xóa sản phẩm'], 204);
                 }
           }

      ?>


# User Story 15: API Controller

### Miêu tả:

  - API Controller là loại controller chuyên dùng để xử lý các yêu cầu từ client (frontend hoặc mobile app)

  - Nó có nhiệm vụ:

       - Nhận request từ người dùng thông qua endpoint

       - Gọi đến Model hoặc Service để xử lý logic nghiệp vụ

       - Trả về response dạng JSON phù hợp với kết quả (thành công / lỗi)

### Ví dụ:

app/Http/Controllers/Api/OrderController.php

    <?php

          namespace App\Http\Controllers\Api;

          use App\Http\Controllers\Controller;
          use App\Models\Order;
          use Illuminate\Http\Request;

          class OrderController extends Controller
          {
                // Lấy danh sách đơn hàng
                public function index()
                {
                    $orders = Order::with('customer', 'items.product')->get();
                    return response()->json($orders, 200);
                }

                // Tạo đơn hàng mới
                public function store(Request $request)
                {
                     $validated = $request->validate([
                     'customer_id' => 'required|exists:customers,id',
                     'total'       => 'required|numeric|min:0',
                     'payment_method' => 'required|string'
                     ]);

                     $order = Order::create($validated);
                     return response()->json([
                     'message' => 'Đơn hàng được tạo thành công',
                     'order' => $order
                     ], 201);
                 }

                 // Hiển thị chi tiết đơn hàng
                 public function show($id)
                 {
                      $order = Order::with('items.product')->find($id);
                      if (!$order) {
                          return response()->json(['message' => 'Đơn hàng không tồn tại'], 404);
                      }
                      return response()->json($order);
                  }

                  // Cập nhật trạng thái đơn hàng
                  public function update(Request $request, $id)
                  {
                       $order = Order::findOrFail($id);
                       $order->update(['status' => $request->status]);
                       return response()->json(['message' => 'Cập nhật trạng thái đơn hàng thành công']);
                  }

                  // Xóa đơn hàng
                  public function destroy($id)
                  {
                       Order::destroy($id);
                       return response()->json(['message' => 'Đơn hàng đã được xóa']);
                  }
           }


       ?>






