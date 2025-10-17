# User Story 1: Coursera review

# Nội dung (Content)

1. Giới thiệu PHP

2. Cú pháp PHP

3. Cấu trúc điều khiển

4. Hàm

5. Vai trò của PHP trong phát triển ứng dụng web

# 1. Giới thiệu PHP

   - PHP là ngôn ngữ lập trình phổ biến để phát triển backend cho ứng dụng web động

   - Được tích hợp dễ dàng với HTML, tạo API, hệ thống backend và các hệ quản trị cơ sở dữ liệu như MySQL

   - Ứng dụng trong dự án nội thất:

   - Điều khiển, kết nối và làm việc với cơ sở dữ liệu (MySQL, MongoDB) để quản lý sản phẩm nội thất, danh mục, kho hàng

   - Tạo API cho website hoặc ứng dụng quản lý nội thất

   - Xử lý logic nghiệp vụ như tính toán giá, tồn kho, đặt hàng

# 2. Cú pháp PHP

   - Mã PHP bắt đầu bằng thẻ <?php và kết thúc bằng ?>

   - Chú thích:

    // là chú thích cho một dòng

    /* … */ là chú thích cho nhiều dòng

   - Ví dụ khai báo biến ứng dụng trong dự án nội thất:

    <?php

       // Biến lưu thông tin sản phẩm

       $productName = "Ghế Sofa";

       $productPrice = 5000000; // giá bằng VND

    ?>

  - Biến nhạy cảm chữ hoa – chữ thường: $productName khác $ProductName

  - Kết thúc lệnh bằng dấu chấm phẩy ;

# 3. Cấu trúc điều khiển

   3.1 Cấu trúc điều kiện (If-Else)

   - Ví dụ ứng dụng trong dự án nội thất:

    <?php

       if($soLuong > 0) {

            echo "Sản phẩm còn hàng";

       } else {

            echo "Sản phẩm đã hết";

       }

    ?>

  - Nếu sản phẩm còn, hiển thị còn hàng

  - Nếu hết, hiển thị đã hết  
     
   3.2 Cấu trúc chọn nhiều nhánh (Switch – Case)

   - Ví dụ ứng dụng trong dự án nội thất:

    <?php

       switch($loaiSanPham) {

          case "Bàn":

             echo "Sản phẩm là bàn";

             break;

          case "Ghế":

             echo "Sản phẩm là ghế";

             break;

          default:

              echo "Loại sản phẩm khác";
        }

    ?>

  - Dùng khi có nhiều lựa chọn   

  3.3 Cấu trúc lặp (For, While)

   - Ví dụ ứng dụng trong dự án nội thất:

    <?php

       foreach($danhSachSanPham as $sp) {

           echo $sp['ten'] . " - " . $sp['gia'] . " đồng<br>";
       }

    ?>   

  - Lặp qua tất cả sản phẩm và hiển thị tên + giá

  3.4 Cấu trúc điều khiển nhảy (Break, Continue)

   - Ví dụ ứng dụng trong dự án nội thất:

    <?php

         foreach($danhSachSanPham as $sp) {

              if($sp['soLuong'] > 0) {

                   echo "Sản phẩm còn hàng: " . $sp['ten'];

                   break; // dừng khi tìm thấy sản phẩm

              }

          }

    ?>   

  - break: dừng vòng lặp sớm

  - continue: bỏ qua lần lặp hiện tại, chuyển sang lần kế tiếp

# 4. Hàm

   - Hàm là các “công cụ” hoặc “tác vụ” mà chương trình thực hiện trên dữ liệu của bạn

   - Ví dụ ứng dụng trong dự án nội thất: 

       - Hàm tính tổng giá trị sản phẩm trong kho

    <?php

       function tinhTongGia($danhSachSanPham) {

       $tong = 0;

       foreach($danhSachSanPham as $sp) {

       $tong += $sp['gia']; // cộng giá từng sản phẩm

       }

       return $tong;

       }

    ?>


   - Khi bạn gọi tinhTongGia($danhSachSanPham), hàm trả về tổng giá trị của tất cả sản phẩm trong kho

# 5. Vai trò của PHP trong phát triển ứng dụng web

   - Xử lý logic backend, quản lý dữ liệu sản phẩm, đơn hàng, khách hàng

   - Tạo API cho ứng dụng web nội thất hoặc app quản lý kho

   - Kết nối với cơ sở dữ liệu để truy xuất và lưu trữ thông tin






