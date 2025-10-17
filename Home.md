HOME
Laravel Shopping Cart - Wiki Home

Welcome to the **Laravel Shopping Cart** project documentation! This is a modern e-commerce web application built with Laravel 11 and powered by Aiven MySQL cloud database.

---

## 📋 Mục lục (Table of Contents)

1. [Giới thiệu về dự án](#1-giới-thiệu-về-dự-án)
2. [Công nghệ sử dụng](#2-công-nghệ-sử-dụng)
3. [Phương pháp phát triển](#3-phương-pháp-phát-triển)
4. [Sprint Review](#4-sprint-review)
5. [Chức năng hệ thống](#5-chức-năng-hệ-thống)
6. [Product Backlog](#6-product-backlog)
7. [Thiết kế hệ thống](#7-thiết-kế-hệ-thống)
8. [Hướng dẫn cài đặt & chạy](#8-hướng-dẫn-cài-đặt--chạy)
9. [Demo & Kết quả](#9-demo--kết-quả)

---

## 1. Giới thiệu về dự án

**Laravel Shopping Cart** là hệ thống quản lý và bán hàng trực tuyến toàn diện được xây dựng trên nền tảng Laravel 11. Dự án bao gồm hai phần chính:

- **Giao diện người dùng (Client)**: Cho việc duyệt sản phẩm, tìm kiếm, và đặt hàng trực tuyến
- **Hệ thống quản trị (Admin)**: Để quản lý sản phẩm, đơn hàng, và người dùng

Ứng dụng hỗ trợ:
- ✅ Danh mục sản phẩm đa dạng với 12+ sản phẩm
- ✅ Giỏ hàng thông minh với tính năng cập nhật real-time
- ✅ Tìm kiếm và lọc sản phẩm
- ✅ Quản lý đơn hàng và thanh toán
- ✅ Giao diện responsive, tương thích mọi thiết bị
- ✅ Database cloud-based với Aiven MySQL

**🔗 Thông tin dự án:**
- **Live Demo:** [https://web-production-3318.up.railway.app](https://web-production-3318.up.railway.app)
- **GitHub Repository:** [BBangNguyen/mywebb](https://github.com/BBangNguyen/mywebb)
- **Production Host:** Railway Platform
- **Database:** Aiven MySQL Cloud

---

## 2. Công nghệ sử dụng

### Backend
- **Framework:** Laravel 11.43.2 (PHP 8.3+)
- **Database:** MySQL 8.0 (sử dụng Aiven cho production)
- **Authentication:** Laravel Guards (Web cho client, Admin cho quản trị)
- **Session:** Database-driven sessions
- **Architecture:** MVC Pattern

### Frontend
- **Template Engine:** Blade Templates
- **CSS Framework:** Tailwind CSS 3.x
- **Build Tool:** Vite 5.x
- **Icons:** FontAwesome (via public/css)
- **JavaScript:** Vanilla JS

### DevOps & Tools
- **Version Control:** Git + GitHub
- **Deployment:** Railway (production)
- **Database Hosting:** Aiven Cloud (Finland)
- **Package Manager:** Composer 2.8.6, NPM
- **Development Server:** PHP Artisan Server
- **IDE:** VS Code
- **Terminal:** PowerShell (Windows 11)

### Dependencies (110 packages)
- laravel/framework ^11.31
- PHP 8.3.0
- MySQL PDO drivers
- SSL/TLS support

---

## 3. Phương pháp phát triển

Dự án được phát triển theo **mô hình Agile/Scrum**, chia thành nhiều Sprint với chu kỳ phát triển ngắn và linh hoạt.

### Quy trình Sprint
Mỗi Sprint bao gồm các giai đoạn:
1. **Sprint Planning**: Lập kế hoạch và phân chia tasks
2. **Development**: Phát triển tính năng theo backlog
3. **Testing**: Kiểm thử thủ công và unit tests cơ bản
4. **Review**: Đánh giá kết quả với stakeholders
5. **Retrospective**: Rút kinh nghiệm và cải tiến

### Version Control & Collaboration
- **Git** cho quản lý mã nguồn
- **GitHub** làm repository trung tâm
- Branching strategy: `main` branch cho production
- Commit messages chuẩn: `feat:`, `fix:`, `docs:`, `refactor:`

### Testing Strategy
- Manual testing cho user flows chính
- Database testing với migrations & seeders
- Browser compatibility testing (Chrome, Firefox, Safari)
- Mobile responsive testing

### CI/CD Pipeline
- Auto-deploy khi push lên `main` branch
- Railway tự động build và deploy
- Environment variables quản lý trên Railway dashboard

---

## 4. Sprint Review

| Sprint | Ngày | Nội dung chính |
|--------|------|----------------|
| **Sprint 1** | 25-02-2025 | Setup project, database design, Laravel installation |
| **Sprint 2** | 03-03-2025 | User authentication, product model & migrations |
| **Sprint 3** | 10-03-2025 | Shopping cart functionality, session management |
| **Sprint 4** | 01-10-2025 | Product seeding, image management (12 products) |
| **Sprint 5** | 17-10-2025 | Aiven MySQL integration, database migration |
| **Sprint 6** | 18-10-2025 | Railway deployment setup, Procfile & nixpacks config |
| **Sprint 7** | 18-10-2025 | Production deployment, environment variables, live testing |

### Các mốc quan trọng:
- ✅ **25-02-2025**: Project initialization
- ✅ **03-03-2025**: Database schema created (users, products, carts tables)
- ✅ **01-10-2025**: Product catalog with 12 items
- ✅ **17-10-2025**: Cloud database migration (SQLite → Aiven MySQL)
- ✅ **18-10-2025**: Production deployment on Railway

---

## 5. Chức năng hệ thống

### 🛍️ Client (Người dùng cuối)

#### Trang chủ (Homepage)
- Hiển thị danh sách sản phẩm nổi bật với hình ảnh
- Grid layout responsive (3-4 sản phẩm/hàng)
- Header với navigation và giỏ hàng counter
- Search bar để tìm kiếm sản phẩm

#### Danh sách sản phẩm (Product Listing)
- Hiển thị 12 sản phẩm với hình ảnh từ Unsplash
- Thông tin: tên, giá, mô tả ngắn
- Filter theo loại sản phẩm (điện thoại, laptop, phụ kiện)
- Responsive layout cho mobile/tablet

#### Chi tiết sản phẩm
- Hình ảnh sản phẩm chất lượng cao
- Thông tin đầy đủ: tên, giá, mô tả chi tiết
- Nút "Thêm vào giỏ hàng"
- Số lượng có thể điều chỉnh

#### Giỏ hàng (Shopping Cart)
- Danh sách sản phẩm đã chọn
- Cập nhật số lượng real-time
- Xóa sản phẩm khỏi giỏ
- Tính tổng tiền tự động
- Nút "Thanh toán"

#### Tìm kiếm (Search)
- Search box trên header
- Tìm kiếm theo tên sản phẩm
- Hiển thị kết quả ngay lập tức
- Redirect đến trang kết quả tìm kiếm

#### Thanh toán (Checkout)
- Form thông tin khách hàng
- Xem lại đơn hàng
- Xác nhận và hoàn tất đặt hàng
- Lưu thông tin vào database

### 👨‍💼 Admin (Quản trị viên)

#### Dashboard
- Tổng quan thống kê:
  - Số lượng sản phẩm
  - Số đơn hàng
  - Số người dùng
  - Doanh thu (placeholder)

#### Quản lý Sản phẩm (Products)

---

## 💻 System Requirements

### Minimum Requirements
```
PHP >= 8.2
Composer >= 2.0
MySQL >= 8.0 (or Aiven Cloud)
Node.js >= 18.x
NPM >= 9.x
```

### Recommended Development Environment
```
PHP 8.3.0
Composer 2.8.6
MySQL 8.0 (Aiven)
Node.js 20.x LTS
Windows 11 / macOS / Linux
```

---

## 📥 Installation Guide

### 1. Clone Repository
```bash
git clone https://github.com/BBangNguyen/mywebb.git
cd mywebb
```

### 2. Install PHP Dependencies
```bash
composer install
```

### 3. Install Node Dependencies
```bash
npm install
```

### 4. Environment Configuration
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 5. Configure Database
Edit `.env` file with your Aiven MySQL credentials:
```env
DB_CONNECTION=mysql
DB_HOST=mysql-3d5620ea-bangnguyen-aiven.b.aivencloud.com
DB_PORT=10173
DB_DATABASE=defaultdb
DB_USERNAME=avnadmin
DB_PASSWORD=your_password_here
```