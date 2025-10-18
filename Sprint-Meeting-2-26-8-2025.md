## ### User story 3: Module 1 - Giới thiệu PHP

**Dự án:** Laravel Shopping Cart  
---

## 1.6 Giới thiệu Laravel

**Laravel** = PHP framework phổ biến nhất, giúp xây dựng web nhanh và dễ bảo trì.

### Đặc điểm

✅ **MVC Pattern** - Tách biệt Model, View, Controller  
✅ **Eloquent ORM** - Query database dễ dàng  
✅ **Blade Template** - Template engine `{{ }}`  
✅ **Artisan CLI** - Command-line tools  

### So sánh PHP thuần vs Laravel

| Tác vụ | PHP thuần | Laravel |
|--------|-----------|---------|
| Query DB | `mysqli_query()` | `Product::all()` |
| Routing | `$_GET['page']` | `Route::get()` |
| Template | `<?php echo ?>` | `{{ }}` |

---

## 1.7 Cài đặt môi trường Laravel

### Yêu cầu

- PHP >= 8.2
- Composer
- MySQL

### Các bước cài đặt

**1. Tạo project**
```powershell
composer create-project laravel/laravel shopping-cart
cd shopping-cart
php artisan serve
```

**2. Cấu hình Database (.env)**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=shopping_cart
DB_USERNAME=root
DB_PASSWORD=
```

**3. Chạy migration**
```powershell
php artisan migrate
```

---

## 1.8 Cấu trúc code Laravel

### Thư mục quan trọng

```
shopping-cart/
├── app/
│   ├── Http/Controllers/    # Controllers
│   └── Models/              # Models
├── database/
│   ├── migrations/          # Database schema
│   └── seeders/             # Sample data
├── public/                  # CSS, JS, images
├── resources/views/         # Blade templates
├── routes/web.php           # Routes
└── .env                     # Config
```