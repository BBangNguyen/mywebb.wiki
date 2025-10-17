Laravel Shopping Cart - Wiki Home

Welcome to the **Laravel Shopping Cart** project documentation! This is a modern e-commerce web application built with Laravel 11 and powered by Aiven MySQL cloud database.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [System Requirements](#-system-requirements)
- [Installation Guide](#-installation-guide)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [API Endpoints](#-api-endpoints)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Project Overview

**Laravel Shopping Cart** is a fully functional e-commerce platform featuring:
- Product catalog with 12+ products
- Shopping cart functionality
- Admin panel for product management
- Responsive design with Tailwind CSS
- Cloud-based MySQL database (Aiven)
- Production-ready deployment configuration

**Live Demo:** [View on Railway](https://web-production-3318.up.railway.app)  
**GitHub Repository:** [BBangNguyen/mywebb](https://github.com/BBangNguyen/mywebb)

---

## ✨ Features

### Customer Features
- 🏪 Browse product catalog with images
- 🔍 Search products by name
- 🛒 Add/remove items from shopping cart
- 💰 View cart total and checkout
- 📱 Mobile-responsive interface

### Admin Features
- 📦 Product CRUD operations
- 🖼️ Product image management
- 💵 Price management
- 📝 Product descriptions
- 👤 User authentication

### Technical Features
- ⚡ Fast Laravel 11 framework
- ☁️ Cloud MySQL database (Aiven)
- 🔐 Secure SSL connections
- 🎨 Modern Tailwind CSS styling
- 📊 Database migrations & seeders
- 🚀 One-click Railway deployment

---

## 🛠️ Technology Stack

### Backend
- **Framework:** Laravel 11.43.2
- **Language:** PHP 8.3.0
- **Database:** MySQL 8.0 (Aiven Cloud)
- **Authentication:** Laravel Breeze
- **Session:** Database-driven

### Frontend
- **CSS Framework:** Tailwind CSS 3.x
- **Build Tool:** Vite
- **JavaScript:** Vanilla JS + Alpine.js

### DevOps
- **Version Control:** Git + GitHub
- **CI/CD:** Railway (auto-deploy)
- **Package Manager:** Composer, NPM
- **Database Hosting:** Aiven (Finland)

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

### 6. Run Migrations & Seed Data
```bash
# Create database tables
php artisan migrate

# Seed sample products (12 products)
php artisan db:seed
```

### 7. Build Frontend Assets
```bash
npm run build
# or for development with hot-reload:
npm run dev
```

### 8. Start Development Server
```bash
php artisan serve
```

Visit: **http://localhost:8000**

---

## 🗄️ Database Schema

### Tables

#### `products`
Stores product information
```sql
- id (bigint, primary key)
- product_name (varchar)
- product_price (decimal)
- product_image (varchar)
- product_describe (text)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `carts`
Stores shopping cart items
```sql
- id (bigint, primary key)
- product_id (bigint, foreign key)
- quantity (integer)
- user_id (bigint, nullable)
- session_id (varchar)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `users`
User authentication
```sql
- id (bigint, primary key)
- name (varchar)
- email (varchar, unique)
- password (varchar)
- remember_token (varchar)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `menus`
Admin menu management (legacy table for product management)
```sql
- id (bigint, primary key)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `sessions`
Database-driven sessions
```sql
- id (varchar, primary key)
- user_id (bigint, nullable)
- ip_address (varchar)
- user_agent (text)
- payload (longtext)
- last_activity (integer)
```

#### `cache`
Cache storage
```sql
- key (varchar, primary key)
- value (mediumtext)
- expiration (integer)
```

---

## 📁 Project Structure

```
Shopping-cart/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── ProductController.php      # Product listing
│   │       ├── CartController.php         # Cart operations
│   │       ├── CheckoutController.php     # Checkout process
│   │       └── admin/
│   │           ├── MenuController.php     # Admin CRUD
│   │           └── LoginController.php    # Admin auth
│   └── Models/
│       ├── Product.php                    # Product model
│       ├── Cart.php                       # Cart model
│       └── User.php                       # User model
├── database/
│   ├── migrations/                        # Database structure
│   └── seeders/
│       └── DatabaseSeeder.php             # Sample data (12 products)
├── public/
│   ├── img/                               # Product images (12 images)
│   └── css/
│       └── style.css                      # Custom styles
├── resources/
│   ├── views/
│   │   ├── index.blade.php                # Homepage
│   │   ├── cart.blade.php                 # Cart page
│   │   ├── checkout.blade.php             # Checkout page
│   │   ├── search.blade.php               # Search results
│   │   ├── header.blade.php               # Header component
│   │   └── admin/                         # Admin views
│   ├── css/
│   │   └── app.css                        # Tailwind CSS
│   └── js/
│       └── app.js                         # JavaScript entry
├── routes/
│   └── web.php                            # Application routes
├── .env                                   # Environment variables
├── composer.json                          # PHP dependencies
├── package.json                           # Node dependencies
├── Procfile                               # Railway start command
├── nixpacks.toml                          # Railway build config
└── README.md                              # Project readme
```
Laravel Shopping Cart - Wiki Home

Welcome to the **Laravel Shopping Cart** project documentation! This is a modern e-commerce web application built with Laravel 11 and powered by Aiven MySQL cloud database.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [System Requirements](#-system-requirements)
- [Installation Guide](#-installation-guide)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [API Endpoints](#-api-endpoints)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Project Overview

**Laravel Shopping Cart** is a fully functional e-commerce platform featuring:
- Product catalog with 12+ products
- Shopping cart functionality
- Admin panel for product management
- Responsive design with Tailwind CSS
- Cloud-based MySQL database (Aiven)
- Production-ready deployment configuration

**Live Demo:** [View on Railway](https://web-production-3318.up.railway.app)  
**GitHub Repository:** [BBangNguyen/mywebb](https://github.com/BBangNguyen/mywebb)

---

## ✨ Features

### Customer Features
- 🏪 Browse product catalog with images
- 🔍 Search products by name
- 🛒 Add/remove items from shopping cart
- 💰 View cart total and checkout
- 📱 Mobile-responsive interface

### Admin Features
- 📦 Product CRUD operations
- 🖼️ Product image management
- 💵 Price management
- 📝 Product descriptions
- 👤 User authentication

### Technical Features
- ⚡ Fast Laravel 11 framework
- ☁️ Cloud MySQL database (Aiven)
- 🔐 Secure SSL connections
- 🎨 Modern Tailwind CSS styling
- 📊 Database migrations & seeders
- 🚀 One-click Railway deployment

---

## 🛠️ Technology Stack

### Backend
- **Framework:** Laravel 11.43.2
- **Language:** PHP 8.3.0
- **Database:** MySQL 8.0 (Aiven Cloud)
- **Authentication:** Laravel Breeze
- **Session:** Database-driven

### Frontend
- **CSS Framework:** Tailwind CSS 3.x
- **Build Tool:** Vite
- **JavaScript:** Vanilla JS + Alpine.js

### DevOps
- **Version Control:** Git + GitHub
- **CI/CD:** Railway (auto-deploy)
- **Package Manager:** Composer, NPM
- **Database Hosting:** Aiven (Finland)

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

### 6. Run Migrations & Seed Data
```bash
# Create database tables
php artisan migrate

# Seed sample products (12 products)
php artisan db:seed
```

### 7. Build Frontend Assets
```bash
npm run build
# or for development with hot-reload:
npm run dev
```

### 8. Start Development Server
```bash
php artisan serve
```

Visit: **http://localhost:8000**

---

## 🗄️ Database Schema

### Tables

#### `products`
Stores product information
```sql
- id (bigint, primary key)
- product_name (varchar)
- product_price (decimal)
- product_image (varchar)
- product_describe (text)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `carts`
Stores shopping cart items
```sql
- id (bigint, primary key)
- product_id (bigint, foreign key)
- quantity (integer)
- user_id (bigint, nullable)
- session_id (varchar)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `users`
User authentication
```sql
- id (bigint, primary key)
- name (varchar)
- email (varchar, unique)
- password (varchar)
- remember_token (varchar)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `menus`
Admin menu management (legacy table for product management)
```sql
- id (bigint, primary key)
- created_at (timestamp)
- updated_at (timestamp)
```

#### `sessions`
Database-driven sessions
```sql
- id (varchar, primary key)
- user_id (bigint, nullable)
- ip_address (varchar)
- user_agent (text)
- payload (longtext)
- last_activity (integer)
```

#### `cache`
Cache storage
```sql
- key (varchar, primary key)
- value (mediumtext)
- expiration (integer)
```

---

## 📁 Project Structure

```
Shopping-cart/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── ProductController.php      # Product listing
│   │       ├── CartController.php         # Cart operations
│   │       ├── CheckoutController.php     # Checkout process
│   │       └── admin/
│   │           ├── MenuController.php     # Admin CRUD
│   │           └── LoginController.php    # Admin auth
│   └── Models/
│       ├── Product.php                    # Product model
│       ├── Cart.php                       # Cart model
│       └── User.php                       # User model
├── database/
│   ├── migrations/                        # Database structure
│   └── seeders/
│       └── DatabaseSeeder.php             # Sample data (12 products)
├── public/
│   ├── img/                               # Product images (12 images)
│   └── css/
│       └── style.css                      # Custom styles
├── resources/
│   ├── views/
│   │   ├── index.blade.php                # Homepage
│   │   ├── cart.blade.php                 # Cart page
│   │   ├── checkout.blade.php             # Checkout page
│   │   ├── search.blade.php               # Search results
│   │   ├── header.blade.php               # Header component
│   │   └── admin/                         # Admin views
│   ├── css/
│   │   └── app.css                        # Tailwind CSS
│   └── js/
│       └── app.js                         # JavaScript entry
├── routes/
│   └── web.php                            # Application routes
├── .env                                   # Environment variables
├── composer.json                          # PHP dependencies
├── package.json                           # Node dependencies
├── Procfile                               # Railway start command
├── nixpacks.toml                          # Railway build config
└── README.md                              # Project readme
```
