# User Story 2, 3: Create A Web Project By Laravel Framework

# Create My Project Web: 🏠 Nội Thất Xanh
 
    composer create-project --prefer-dist laravel/laravel greenFurniture

# Run Project

    php artisan serve

# Create model
   
    php artisan make:model Product
    
app/Models/Product.php

    <?php
      
        namespace App\Models;

        use Illuminate\Database\Eloquent\Model;
        use Illuminate\Database\Eloquent\Factories\HasFactory;
        use Illuminate\Notifications\Notifiable;

        class Product extends Model
        {
             use HasFactory, Notifiable;

             protected $fillable = [
                'productName',
                'productCode',
                'productBrand',
                'price',
                'category',
            ];
        }

    ?>

# Create table Product

    php artisan make:migration create_products_table

# Method Up()

    <?php
      
        public function up(): void
        {
            Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('productName');
            $table->string('productCode');
            $table->string('productBrand');
            $table->decimal('price', 10, 2);
            $table->string('category');
            });
        }

    ?>

# Method down()

    <?php
      
        public function down(): void
        {
            Schema::dropIfExists('products');
        }

    ?>

# Local Seeding data

Update DatabaseSeeder.php

Mở file database/seeders/DatabaseSeeder.php và thêm:

    <?php
      
        use Illuminate\Database\Seeder;

        class DatabaseSeeder extends Seeder
        {
             public function run(): void
             {
                 Product::create([
                     'productName' => 'Sofa Da Cao Cấp',
                     'productCode' => 'SD001',
                     'productBrand' => 'GreenFurniture',
                     'price' => 12000000,
                     'category' => 'Sofa',
                 ]);

                 Product::create([
                     'productName' => 'Bàn Ăn Gỗ Tự Nhiên',
                     'productCode' => 'BA002',
                     'productBrand' => 'EcoHome',
                     'price' => 8000000,
                     'category' => 'Bàn Ăn',
                 ]);
             }
        }

    ?>

to create data for Book

# Run

    php artisan key:generate
    php artisan migrate
    php artisan db:seed

