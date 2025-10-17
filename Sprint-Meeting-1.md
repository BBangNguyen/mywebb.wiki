# Sprint Meeting 1 - Module 1: Giới thiệu PHP

**Dự án:** Laravel Shopping Cart  
**Ngày:** 18/10/2025  
**Sprint:** Sprint 1  

---

## 📋 Nội dung

1. Giới thiệu PHP
2. Cú pháp PHP
3. Cấu trúc điều khiển
4. Hàm
5. Vai trò của PHP trong phát triển web

---

## 1.1 Giới thiệu PHP

**PHP** (Hypertext Preprocessor) là ngôn ngữ lập trình chạy trên server để tạo website động.

### Đặc điểm:
- Miễn phí, mã nguồn mở
- Chạy trên server, trả về HTML cho browser
- Kết nối dễ dàng với MySQL
- Framework phổ biến: Laravel, Symfony

### Ví dụ:
```php
<?php
echo "Hello, World!";
?>
```

---

## 1.2 Cú pháp PHP

### Biến
```php
<?php
$name = "Bằng";              // String
$age = 21;                    // Integer
$price = 17990000;            // Float
$isActive = true;             // Boolean
$products = ["A", "B", "C"];  // Array
?>
```

### Kiểu dữ liệu
```php
<?php
// Array đơn giản
$items = ["MacBook", "iPhone", "iPad"];

// Array kết hợp (key-value)
$product = [
    'name' => 'MacBook Pro',
    'price' => 17990000
];
?>
```

### Toán tử
```php
<?php
// Số học
echo 10 + 5;   // 15
echo 10 - 5;   // 5
echo 10 * 5;   // 50
echo 10 / 5;   // 2

// So sánh
$x == $y;      // Bằng giá trị
$x === $y;     // Bằng giá trị và kiểu
$x > $y;       // Lớn hơn

// Logic
$a && $b;      // AND
$a || $b;      // OR
!$a;           // NOT
?>
```

---

## 1.3 Cấu trúc điều khiển

### If-Else
```php
<?php
$price = 17990000;

if ($price > 20000000) {
    echo "Đắt";
} elseif ($price > 10000000) {
    echo "Trung bình";
} else {
    echo "Rẻ";
}
?>
```

### Switch
```php
<?php
$status = "active";

switch ($status) {
    case "active":
        echo "Hoạt động";
        break;
    case "inactive":
        echo "Tạm ngưng";
        break;
    default:
        echo "Không xác định";
}
?>
```

### Vòng lặp For
```php
<?php
for ($i = 1; $i <= 5; $i++) {
    echo "Số $i<br>";
}
?>
```

### Vòng lặp Foreach (quan trọng!)
```php
<?php
$products = ["MacBook", "iPhone", "iPad"];

foreach ($products as $product) {
    echo "- $product<br>";
}

// Array có key
$info = ['name' => 'Bằng', 'age' => 21];
foreach ($info as $key => $value) {
    echo "$key: $value<br>";
}
?>
```

---

## 1.4 Hàm

### Định nghĩa hàm
```php
<?php
function sayHello($name) {
    echo "Xin chào, $name!";
}

sayHello("Bằng"); // Output: Xin chào, Bằng!
?>
```

### Hàm có return
```php
<?php
function calculateTotal($price, $quantity) {
    return $price * $quantity;
}

$total = calculateTotal(17990000, 2);
echo "Tổng: " . number_format($total);
?>
```

### Hàm phổ biến
```php
<?php
// String
echo strlen("Hello");        // 5
echo strtoupper("hello");    // HELLO

// Array
$arr = ["A", "B", "C"];
echo count($arr);            // 3

// Number
echo number_format(17990000); // 17,990,000
echo round(17.5);             // 18

// Date
echo date("Y-m-d");           // 2025-10-18
?>
```

---

## 1.5 Vai trò của PHP trong Web

### Mô hình hoạt động
```
Browser → Request → Server (PHP) → Database (MySQL) → Response → Browser
```

### PHP làm gì?

**1. Xử lý Form**
```php
<?php
if ($_SERVER['REQUEST_METHOD'] == 'POST') {
    $name = $_POST['name'];
    $email = $_POST['email'];
    
    // Lưu vào database
    DB::table('users')->insert([
        'name' => $name,
        'email' => $email
    ]);
}
?>
```

**2. Kết nối Database**
```php
<?php
// Lấy sản phẩm từ database
$products = DB::table('products')->get();

foreach ($products as $product) {
    echo $product->product_name;
}
?>
```

**3. Quản lý Session**
```php
<?php
session_start();

// Lưu vào session
$_SESSION['user_id'] = 123;

// Đọc từ session
if (isset($_SESSION['user_id'])) {
    echo "Đã đăng nhập";
}
?>
```

### PHP trong Laravel
```php
<?php
// Route
Route::get('/products', [ProductController::class, 'index']);

// Controller
class ProductController extends Controller
{
    public function index()
    {
        $products = Product::all();
        return view('index', compact('products'));
    }
}

// View (Blade)
@foreach($products as $product)
    <h3>{{ $product->product_name }}</h3>
    <p>{{ number_format($product->product_price) }} VND</p>
@endforeach
?>
```

---

## 📚 Tài liệu tham khảo

### Official Documentation:
- [PHP Manual](https://www.php.net/manual/en/)
- [Laravel Documentation](https://laravel.com/docs/11.x)
- [W3Schools PHP Tutorial](https://www.w3schools.com/php/)

### Best Practices:
- [PHP The Right Way](https://phptherightway.com/)
- [PHP Standards Recommendations (PSR)](https://www.php-fig.org/psr/)

### Video Tutorials:
- [PHP for Beginners](https://laracasts.com/series/php-for-beginners)
- [Laravel From Scratch](https://laracasts.com/series/laravel-8-from-scratch)

---

## 🎯 Bài tập thực hành

### Bài 1: Calculator
Tạo một calculator đơn giản với các phép toán cơ bản.

```php
<?php
function calculate($num1, $num2, $operator) {
    // TODO: Implement calculator logic
}

echo calculate(10, 5, '+'); // 15
echo calculate(10, 5, '-'); // 5
echo calculate(10, 5, '*'); // 50
echo calculate(10, 5, '/'); // 2
?>
```

### Bài 2: Product List
Tạo một danh sách sản phẩm và hiển thị.

```php
<?php
$products = [
    ['name' => 'MacBook Pro', 'price' => 17990000],
    ['name' => 'iPhone 15', 'price' => 29990000],
    ['name' => 'iPad Air', 'price' => 14990000]
];

// TODO: 
// 1. In ra tất cả sản phẩm
// 2. Tính tổng giá trị
// 3. Tìm sản phẩm đắt nhất
?>
```

### Bài 3: Shopping Cart
Tạo chức năng giỏ hàng đơn giản.

```php
<?php
session_start();

function addToCart($productId, $quantity) {
    // TODO: Implement add to cart
}

function getCartTotal() {
    // TODO: Calculate cart total
}

function removeFromCart($productId) {
    // TODO: Remove item from cart
}
?>
```

---

## ✅ Checklist Sprint 1 - Module 1

- [ ] Hiểu khái niệm PHP và vai trò trong web development
- [ ] Nắm vững cú pháp cơ bản (biến, kiểu dữ liệu, toán tử)
- [ ] Sử dụng thành thạo cấu trúc điều khiển (if, switch, for, foreach)
- [ ] Viết và sử dụng functions hiệu quả
- [ ] Hiểu mô hình client-server
- [ ] Hoàn thành 3 bài tập thực hành
- [ ] Review code với team
- [ ] Chuẩn bị cho Sprint Meeting 2

---

**Next Sprint:** Sprint Meeting 2 - Module 2: Laravel Framework Basics

**Last Updated:** 18/10/2025  
**Author:** Nguyễn Văn Bằng (BBangNguyen)
