# User Story 2, 3: Create A Web Project By Laravel Framework

# Create My Project Web: 🏠 Nội Thất Xanh
 
    composer create-project --prefer-dist laravel/laravel Project_Web

# Run Project

    php artisan serve

# Create model
   
    php artisan make:model Product
    
app/Models/Product.php

    <?php
      
        namespace App\Models;

        use Illuminate\Database\Eloquent\Factories\HasFactory;
        use Illuminate\Database\Eloquent\Model;

        class Product extends Model
        {
            use HasFactory;

            protected $fillable = [
                'name',
                'desc',
                'img',
                'price',
                'sale_price',
                'is_sale',
            ];

            protected $casts = [
                 'is_sale' => 'boolean',
            ];

            // Helper: Giá hiển thị (ưu tiên giá khuyến mãi nếu có)
            public function getDisplayPriceAttribute()
            {
                 return $this->is_sale && $this->sale_price ? $this->sale_price : $this->price;
            }
        }

    ?>

# Create table Product

    php artisan make:migration create_products_table

# Method Up()

    <?php
      
        public function up(): void {
            Schema::create('products', function (Blueprint $table) {
                $table->id();
                $table->string('name');
                $table->text('desc')->nullable();
                $table->string('img')->nullable();
                $table->integer('price')->default(0);
                $table->integer('sale_price')->nullable();
                $table->boolean('is_sale')->default(false);
                $table->timestamps();
            });
        }

    ?>

# Method down()

    <?php
      
        public function down(): void {
            Schema::dropIfExists('products');
        }

    ?>

# Local Seeding data

Update DatabaseSeeder.php

    <?php
      
        use Illuminate\Database\Seeder;

        class DatabaseSeeder extends Seeder
        {
             public function run(): void
             {
                 $this->call([
                     ProductSeeder::class,
                     // ReviewSeeder::class, <-- xóa/comment
                     // BlogSeeder::class,   <-- xóa/comment
                 ]);
             }
        }

    ?>

to create data for Book

# Run

    php artisan key:generate
    php artisan migrate
    php artisan db:seed

