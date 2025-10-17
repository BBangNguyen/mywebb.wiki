
**Dự án:** Laravel Shopping Cart    
---

## User Story 5: Route

### Route là gì?

**Route** = Định nghĩa URL và mapping với Controller.

File: `routes/web.php`

### Cú pháp

```php
<?php
Route::get('/url', [Controller::class, 'method']);
Route::post('/url', [Controller::class, 'method']);
Route::patch('/url', [Controller::class, 'method']);
Route::delete('/url', [Controller::class, 'method']);
```
### Ví dụ Shopping Cart

```php
<?php
use App\Http\Controllers\ProductController;
use App\Http\Controllers\CartController;

Route::get('/', [ProductController::class, 'index'])->name('home');
Route::get('/search', [ProductController::class, 'search'])->name('search');

Route::get('/cart', [CartController::class, 'index'])->name('cart');
Route::post('/cart/add', [CartController::class, 'add'])->name('cart.add');
Route::patch('/cart/update/{id}', [CartController::class, 'update'])->name('cart.update');
Route::delete('/cart/delete/{id}', [CartController::class, 'delete'])->name('cart.delete');

Route::get('/checkout', [CartController::class, 'checkout'])->name('checkout');
```

### Route Parameters

```php
<?php
// Required
Route::get('/product/{id}', [ProductController::class, 'show']);

// Optional
Route::get('/user/{name?}', function ($name = 'Guest') {
    return "Hello, $name";
});

// Multiple
Route::get('/post/{year}/{month}', function ($year, $month) {
    return "$year-$month";
});
```

### Named Routes

```php
<?php
// Định nghĩa
Route::get('/cart', [CartController::class, 'index'])->name('cart');

// Sử dụng trong View
<a href="{{ route('cart') }}">Giỏ hàng</a>

// Sử dụng trong Controller
return redirect()->route('cart');
```

### Xem routes

```powershell
php artisan route:list
```

---

## User Story 6: Controllers

### Controller là gì?

**Controller** = Xử lý logic, nhận request và trả về response.

### Tạo Controller

```powershell
php artisan make:controller ProductController
```

### ProductController

```php
<?php
// app/Http/Controllers/ProductController.php
namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller
{
    public function index()
    {
        $products = Product::all();
        return view('index', compact('products'));
    }
    
    public function search(Request $request)
    {
        $keyword = $request->input('search');
        $products = Product::where('product_name', 'like', "%$keyword%")->get();
        return view('search', compact('products', 'keyword'));
    }
}
```

### CartController

```php
<?php
// app/Http/Controllers/CartController.php
namespace App\Http\Controllers;

use App\Models\Cart;
use App\Models\Product;
use Illuminate\Http\Request;

class CartController extends Controller
{
    // Hiển thị giỏ hàng
    public function index()
    {
        $cartItems = Cart::where('session_id', session()->getId())
                         ->with('product')
                         ->get();
        
        $total = $cartItems->sum(fn($item) => 
            $item->product->product_price * $item->quantity
        );
        
        return view('cart', compact('cartItems', 'total'));
    }
    
    // Thêm vào giỏ
    public function add(Request $request)
    {
        $productId = $request->input('product_id');
        $quantity = $request->input('quantity', 1);
        
        $cartItem = Cart::where('session_id', session()->getId())
                        ->where('product_id', $productId)
                        ->first();
        
        if ($cartItem) {
            $cartItem->quantity += $quantity;
            $cartItem->save();
        } else {
            Cart::create([
                'product_id' => $productId,
                'quantity' => $quantity,
                'session_id' => session()->getId()
            ]);
        }
        
        return redirect()->route('cart')->with('success', 'Đã thêm vào giỏ');
    }
    
    // Cập nhật số lượng
    public function update(Request $request, $id)
    {
        $cart = Cart::findOrFail($id);
        $cart->quantity = $request->input('quantity');
        $cart->save();
        
        return redirect()->route('cart');
    }
    
    // Xóa sản phẩm
    public function delete($id)
    {
        Cart::findOrFail($id)->delete();
        return redirect()->route('cart');
    }
    
    // Checkout
    public function checkout()
    {
        $cartItems = Cart::where('session_id', session()->getId())
                         ->with('product')
                         ->get();
        
        if ($cartItems->isEmpty()) {
            return redirect()->route('cart');
        }
        
        $total = $cartItems->sum(fn($item) => 
            $item->product->product_price * $item->quantity
        );
        
        return view('checkout', compact('cartItems', 'total'));
    }
}
```

---

## User Story 7: View

### View là gì?

**View** = Blade template hiển thị HTML.

File: `resources/views/*.blade.php`

### Blade Syntax

```blade
{{-- Hiển thị biến --}}
{{ $product->product_name }}

{{-- If-Else --}}
@if($products->count() > 0)
    <p>Có sản phẩm</p>
@else
    <p>Không có sản phẩm</p>
@endif

{{-- Foreach --}}
@foreach($products as $product)
    <div>{{ $product->product_name }}</div>
@endforeach

{{-- Forelse (có empty) --}}
@forelse($products as $product)
    <div>{{ $product->product_name }}</div>
@empty
    <p>Không có sản phẩm</p>
@endforelse
```

### Ví dụ 1: Trang chủ

```blade
<!-- resources/views/index.blade.php -->
<!DOCTYPE html>
<html>
<head>
    <title>Shopping Cart</title>
    <link href="{{ asset('css/style.css') }}" rel="stylesheet">
</head>
<body>
    <h1>Danh sách sản phẩm</h1>
    
    <form action="{{ route('search') }}" method="GET">
        <input type="text" name="search" placeholder="Tìm kiếm...">
        <button>Tìm</button>
    </form>
    
    <div class="product-grid">
        @forelse($products as $product)
            <div class="product-card">
                <img src="{{ $product->product_image }}" alt="{{ $product->product_name }}">
                <h3>{{ $product->product_name }}</h3>
                <p>{{ number_format($product->product_price) }} VND</p>
                
                <form action="{{ route('cart.add') }}" method="POST">
                    @csrf
                    <input type="hidden" name="product_id" value="{{ $product->id }}">
                    <button>Thêm vào giỏ</button>
                </form>
            </div>
        @empty
            <p>Không có sản phẩm</p>
        @endforelse
    </div>
</body>
</html>
```

### Ví dụ 2: Giỏ hàng

```blade
<!-- resources/views/cart.blade.php -->
<!DOCTYPE html>
<html>
<head>
    <title>Giỏ hàng</title>
</head>
<body>
    <h1>Giỏ hàng</h1>
    
    @if(session('success'))
        <div class="alert">{{ session('success') }}</div>
    @endif
    
    @if($cartItems->isEmpty())
        <p>Giỏ hàng trống</p>
    @else
        <table>
            <thead>
                <tr>
                    <th>Sản phẩm</th>
                    <th>Giá</th>
                    <th>Số lượng</th>
                    <th>Tổng</th>
                    <th>Xóa</th>
                </tr>
            </thead>
            <tbody>
                @foreach($cartItems as $item)
                    <tr>
                        <td>{{ $item->product->product_name }}</td>
                        <td>{{ number_format($item->product->product_price) }}</td>
                        <td>
                            <form action="{{ route('cart.update', $item->id) }}" method="POST">
                                @csrf
                                @method('PATCH')
                                <input type="number" name="quantity" value="{{ $item->quantity }}" min="1">
                                <button>Cập nhật</button>
                            </form>
                        </td>
                        <td>{{ number_format($item->product->product_price * $item->quantity) }}</td>
                        <td>
                            <form action="{{ route('cart.delete', $item->id) }}" method="POST">
                                @csrf
                                @method('DELETE')
                                <button>Xóa</button>
                            </form>
                        </td>
                    </tr>
                @endforeach
            </tbody>
            <tfoot>
                <tr>
                    <td colspan="3">Tổng:</td>
                    <td colspan="2"><strong>{{ number_format($total) }} VND</strong></td>
                </tr>
            </tfoot>
        </table>
        
        <a href="{{ route('home') }}">Tiếp tục mua</a>
        <a href="{{ route('checkout') }}">Thanh toán</a>
    @endif
</body>
</html>
```

### Assets & CSRF

```blade
{{-- CSS/JS/Images --}}
<link href="{{ asset('css/style.css') }}" rel="stylesheet">
<script src="{{ asset('js/app.js') }}"></script>
<img src="{{ asset('img/product.png') }}">

{{-- CSRF Token (bắt buộc cho POST/PATCH/DELETE) --}}
<form method="POST">
    @csrf
    {{-- Form fields --}}
</form>

{{-- Method Spoofing --}}
<form method="POST">
    @csrf
    @method('PATCH')
</form>
```

---

## 🔄 Quy trình hoạt động

```
User → URL → Route → Controller → Model → Database
                         ↓
                      View (Blade) → HTML → Browser
```

**Ví dụ: Thêm vào giỏ hàng**

```
1. User click "Thêm vào giỏ"
2. POST /cart/add (product_id=5)
3. Route → CartController::add()
4. Controller kiểm tra & lưu vào database
5. redirect()->route('cart')
6. GET /cart
7. CartController::index() → lấy dữ liệu
8. return view('cart') → Blade render HTML
9. Browser hiển thị giỏ hàng
```
---
## ✅ Tóm tắt

- **Route** = `routes/web.php`, định nghĩa URL
- **Controller** = `app/Http/Controllers/`, xử lý logic
- **View** = `resources/views/*.blade.php`, hiển thị HTML
- **Flow**: Route → Controller → Model → View → Browser
- **Blade**: `{{ }}`, `@if`, `@foreach`, `@forelse`
- **CSRF**: `@csrf` bắt buộc trong form POST
- **Assets**: `asset('css/style.css')`
- **Named routes**: `route('cart')`, `route('product.show', $id)`

---

**Dự án:** Laravel Shopping Cart  
**GitHub:** https://github.com/BBangNguyen/mywebb  
**Live:** https://web-production-3318.up.railway.app  

**Previous:** Sprint Meeting 2 - Laravel Framework  
**Next:** Sprint Meeting 4 - Database & Eloquent ORM
