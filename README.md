# 🏃 Shop Quần Áo Thể Thao — E-Commerce Platform

> Website thương mại điện tử chuyên bán quần áo thể thao, được xây dựng với kiến trúc **Full-Stack** hiện đại: **React + TypeScript** (Frontend) và **Laravel 12** (Backend API).

---

## 📋 Mục lục

- [Tổng quan](#-tổng-quan)
- [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
- [Tính năng chính](#-tính-năng-chính)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)
- [Hướng dẫn cài đặt](#-hướng-dẫn-cài-đặt)
- [Chạy dự án](#-chạy-dự-án)
- [Tài khoản mặc định](#-tài-khoản-mặc-định)
- [API Endpoints](#-api-endpoints)
- [Screenshots](#-screenshots)
- [Đóng góp](#-đóng-góp)
- [Giấy phép](#-giấy-phép)

---

## 🌟 Tổng quan

**Shop Quần Áo Thể Thao** là một nền tảng TMĐT hoàn chỉnh với đầy đủ các chức năng từ phía **Khách hàng** (Client) và **Quản trị viên** (Admin/Staff). Dự án được phát triển theo mô hình **SPA (Single Page Application)** với REST API, đảm bảo trải nghiệm mượt mà cho người dùng.


## 🛠 Công nghệ sử dụng

### Frontend (`FE-DATN/`)

| Công nghệ | Phiên bản | Mục đích |
|---|---|---|
| **React** | 18.2 | UI Library |
| **TypeScript** | 5.8 | Type Safety |
| **Vite** | 6.3 | Build Tool |
| **TailwindCSS** | 3.4 | Styling |
| **Ant Design** | 5.25 | UI Components |
| **TanStack React Query** | 5.77 | Server State Management |
| **Zustand** | 5.0 | Client State Management |
| **React Router DOM** | 6.23 | Routing |
| **React Hook Form + Zod** | 7.58 / 3.25 | Form Validation |
| **Axios** | 1.9 | HTTP Client |
| **Framer Motion** | 12.19 | Animations |
| **Recharts / Chart.js** | 2.15 / 4.5 | Charts & Dashboard |
| **Swiper / React Slick** | 11.2 / 0.30 | Carousel / Slider |
| **React Quill** | 2.0 | Rich Text Editor |
| **Lucide React / React Icons** | — | Icon Libraries |

### Backend (`ShopQuanAoTheThao/`)

| Công nghệ | Phiên bản | Mục đích |
|---|---|---|
| **PHP** | ≥ 8.2 | Ngôn ngữ lập trình |
| **Laravel** | 12.x | PHP Framework |
| **Laravel Sanctum** | 4.1 | API Authentication (Token-based) |
| **Cloudinary** | 3.0 | Lưu trữ & quản lý hình ảnh |
| **Guzzle HTTP** | 7.9 | HTTP Client (cho API bên thứ 3) |
| **Doctrine DBAL** | 4.2 | Database Schema Modifications |

### Thanh toán & Dịch vụ bên thứ 3

| Dịch vụ | Mục đích |
|---|---|
| **VNPay** | Cổng thanh toán trực tuyến |
| **ZaloPay** | Cổng thanh toán trực tuyến |
| **Cloudinary** | CDN & lưu trữ hình ảnh sản phẩm |
| **SMTP Mail** | Gửi email thông báo (OTP, đơn hàng, ví tiền...) |

---

## ✨ Tính năng chính

### 👤 Phía Khách hàng (Client)

| Module | Chức năng |
|---|---|
| **🔐 Xác thực** | Đăng ký, Đăng nhập, OTP qua Email, Quên/Đặt lại mật khẩu |
| **🏠 Trang chủ** | Banner slider, Sản phẩm nổi bật, Danh mục, Bài viết |
| **📦 Sản phẩm** | Xem danh sách, Lọc theo danh mục/thuộc tính/giá, Chi tiết sản phẩm, Sản phẩm liên quan |
| **🛒 Giỏ hàng** | Thêm/Sửa/Xóa sản phẩm, Cập nhật số lượng, Chọn biến thể |
| **💳 Thanh toán** | COD, VNPay, ZaloPay, Thanh toán bằng Ví điện tử, Áp mã giảm giá |
| **📋 Đơn hàng** | Xem lịch sử, Chi tiết đơn hàng, Hủy đơn, Trả hàng, Xác nhận đã nhận |
| **💰 Ví tiền** | Nạp tiền (VNPay), Rút tiền, Lịch sử giao dịch |
| **⭐ Đánh giá** | Đánh giá sản phẩm, Sửa/Xóa đánh giá |
| **❤️ Yêu thích** | Thêm/Xóa sản phẩm yêu thích |
| **👤 Tài khoản** | Xem/Sửa thông tin cá nhân, Đổi mật khẩu, Tổng quan tài khoản |
| **💬 Tin nhắn** | Nhắn tin trực tiếp với Admin/Staff |
| **🤖 AI Chatbot** | Trợ lý AI hỗ trợ tư vấn sản phẩm |
| **📰 Bài viết** | Xem danh sách bài viết, Chi tiết bài viết |
| **📞 Liên hệ** | Gửi form liên hệ/phản hồi |
| **🔍 Tìm kiếm** | Tìm sản phẩm theo tên |
| **🚚 Phí vận chuyển** | Tính phí ship tự động |

### 🛡 Phía Quản trị (Admin / Staff)

| Module | Chức năng |
|---|---|
| **📊 Dashboard** | Thống kê tổng quan, Biểu đồ doanh thu |
| **👥 Tài khoản** | Quản lý Admin/Staff/Khách hàng, Khóa/Mở khóa tài khoản |
| **📦 Sản phẩm** | CRUD sản phẩm, Xóa mềm/Khôi phục, Quản lý hình ảnh Cloudinary |
| **🏷 Danh mục** | CRUD danh mục, Xóa mềm/Khôi phục |
| **🎨 Thuộc tính** | Quản lý thuộc tính (Màu, Size...), Giá trị thuộc tính |
| **📐 Biến thể** | Quản lý biến thể sản phẩm (SKU, giá, tồn kho) |
| **📋 Đơn hàng** | Xem/Cập nhật trạng thái đơn hàng, Hủy đơn, Ghi chú |
| **🎟 Mã giảm giá** | CRUD mã giảm giá, Gửi mã cho khách hàng qua email |
| **💰 Ví tiền** | Duyệt yêu cầu nạp/rút tiền |
| **🖼 Banner** | Quản lý banner trang chủ, Xóa mềm/Khôi phục |
| **📰 Bài viết** | CRUD bài viết (Rich Text Editor), Xóa mềm/Khôi phục |
| **⭐ Đánh giá** | Xem/Ẩn đánh giá sản phẩm |
| **💬 Tin nhắn** | Trả lời tin nhắn từ khách hàng |
| **📞 Liên hệ** | Xem/Phản hồi form liên hệ, Cập nhật trạng thái |
| **🚚 Phí ship** | Cấu hình phí vận chuyển theo khu vực |
| **👤 Hồ sơ** | Chỉnh sửa thông tin cá nhân admin |

### 📧 Email thông báo tự động

- Xác thực OTP khi đăng ký
- Xác nhận đơn hàng mới
- Thay đổi trạng thái đơn hàng
- Hủy đơn hàng
- Hết hàng (Out of stock)
- Thanh toán thành công
- Đặt lại mật khẩu
- Khóa/Mở khóa tài khoản
- Gửi mã giảm giá
- Giao dịch ví tiền
- Phản hồi liên hệ

---

## 📁 Cấu trúc thư mục

```
duan1/
├── FE-DATN/                    # 🖥 Frontend (React + TypeScript)
│   ├── public/                 # Static assets
│   ├── src/
│   │   ├── api/                # Axios instance & config
│   │   ├── assets/             # Images, fonts
│   │   ├── components/         # Shared components (Header, Footer, Dialog...)
│   │   ├── hooks/              # Custom hooks (30 hooks: useProduct, useOrder, useWallet...)
│   │   ├── layouts/            # Admin & Client layouts
│   │   ├── pages/
│   │   │   ├── admin/          # 20 module trang admin
│   │   │   │   ├── san_pham/   # Quản lý sản phẩm
│   │   │   │   ├── danh_muc/   # Quản lý danh mục
│   │   │   │   ├── oder/       # Quản lý đơn hàng
│   │   │   │   ├── tai_khoan/  # Quản lý tài khoản
│   │   │   │   ├── ma_giam_gia/# Quản lý mã giảm giá
│   │   │   │   └── ...
│   │   │   └── client/         # 9+ module trang client
│   │   │       ├── home/       # Trang chủ
│   │   │       ├── san_pham/   # Danh sách & chi tiết SP
│   │   │       ├── Cart/       # Giỏ hàng
│   │   │       ├── checkout/   # Thanh toán
│   │   │       ├── profile/    # Tài khoản cá nhân
│   │   │       └── ...
│   │   ├── routes/             # React Router config
│   │   ├── services/           # API service functions (27 services)
│   │   ├── stores/             # Zustand stores
│   │   ├── types/              # TypeScript interfaces
│   │   ├── utils/              # Utility functions
│   │   └── validations/        # Zod validation schemas
│   ├── package.json
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── vite.config.ts
│
└── ShopQuanAoTheThao/          # ⚙️ Backend (Laravel 12)
    ├── app/
    │   ├── Console/            # Artisan commands
    │   ├── Http/
    │   │   ├── Controllers/
    │   │   │   └── Api/
    │   │   │       ├── Admin/  # 19 Admin controllers
    │   │   │       ├── Client/ # 17 Client controllers
    │   │   │       └── Payment/# VNPay & ZaloPay controllers
    │   │   ├── Middleware/     # Auth, Admin, Staff middleware
    │   │   ├── Requests/       # Form request validation
    │   │   └── Resources/      # API resources
    │   ├── Mail/               # 14 Mailable classes
    │   ├── Models/             # 27 Eloquent models
    │   ├── Providers/
    │   └── Services/
    ├── config/                 # App configuration
    ├── database/
    │   ├── factories/          # Model factories
    │   ├── migrations/         # 65 migration files
    │   └── seeders/            # 17 seeders
    ├── routes/
    │   ├── apiAdmin.php        # Admin API routes
    │   └── apiUser.php         # Client API routes
    ├── composer.json
    └── .env.example
```

---

## 💻 Yêu cầu hệ thống

### Backend
- **PHP** ≥ 8.2
- **Composer** ≥ 2.x
- **MySQL** ≥ 8.0 (hoặc MariaDB ≥ 10.5)
- **Laravel** 12.x

### Frontend
- **Node.js** ≥ 18.x
- **npm** ≥ 9.x (hoặc yarn)

### Dịch vụ bên thứ 3
- Tài khoản **Cloudinary** (lưu trữ ảnh)
- Tài khoản **VNPay Sandbox** (thanh toán)
- Tài khoản **ZaloPay Sandbox** (thanh toán)
- **SMTP Email** (Gmail hoặc Mailtrap)

---

## 🚀 Hướng dẫn cài đặt

### 1. Clone dự án

```bash
git clone <repository-url>
cd duan1
```

### 2. Cài đặt Backend

```bash
cd ShopQuanAoTheThao

# Cài đặt dependencies
composer install

# Tạo file .env
cp .env.example .env

# Tạo app key
php artisan key:generate

# Cấu hình .env (xem mục bên dưới)

# Chạy migration & seed
php artisan migrate
php artisan db:seed
```

#### Cấu hình `.env` Backend

```env
# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=shop_quan_ao_the_thao
DB_USERNAME=root
DB_PASSWORD=

# Cloudinary
CLOUDINARY_URL=cloudinary://API_KEY:API_SECRET@CLOUD_NAME
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Mail (Gmail example)
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your_email@gmail.com
MAIL_FROM_NAME="Shop Quần Áo Thể Thao"

# VNPay
VNPAY_TMN_CODE=your_tmn_code
VNPAY_HASH_SECRET=your_hash_secret
VNPAY_URL=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html

# ZaloPay
ZALOPAY_APP_ID=your_app_id
ZALOPAY_KEY1=your_key1
ZALOPAY_KEY2=your_key2
```

### 3. Cài đặt Frontend

```bash
cd FE-DATN

# Cài đặt dependencies
npm install
```

---

## ▶️ Chạy dự án

### Chạy Backend (Laravel)

```bash
cd ShopQuanAoTheThao

# Chạy server API
php artisan serve
# Server chạy tại: http://localhost:8000

# (Tùy chọn) Chạy queue worker cho email
php artisan queue:listen
```

### Chạy Frontend (React)

```bash
cd FE-DATN

# Chạy dev server
npm run dev
# App chạy tại: http://localhost:3000
```

### Chạy đồng thời cả hai (từ thư mục Backend)

```bash
cd ShopQuanAoTheThao
composer dev
# Chạy đồng thời: server, queue, logs, vite
```

---

## 🔑 Tài khoản mặc định

> ⚠️ Kiểm tra file `database/seeders/` để biết thông tin tài khoản được seed sẵn.

| Vai trò | Email | Ghi chú |
|---|---|---|
| Admin | *(xem seeder)* | Quyền quản trị toàn bộ |
| Staff | *(xem seeder)* | Quyền quản lý hạn chế |
| Customer | Tự đăng ký | Qua trang đăng ký |

---

## 📡 API Endpoints

API được chia thành 2 nhóm route chính:

### Admin API (`/api/admin/`)

| Prefix | Chức năng | Auth |
|---|---|---|
| `POST /admin/login` | Đăng nhập admin | — |
| `/admin/users/*` | Quản lý tài khoản | Sanctum + Admin/Staff |
| `/admin/products/*` | Quản lý sản phẩm | Sanctum + Admin/Staff |
| `/admin/category/*` | Quản lý danh mục | Sanctum + Admin/Staff |
| `/admin/variants/*` | Quản lý biến thể | Sanctum + Admin/Staff |
| `/admin/attributes/*` | Quản lý thuộc tính | Sanctum + Admin/Staff |
| `/admin/orders/*` | Quản lý đơn hàng | Sanctum + Admin/Staff |
| `/admin/discount-codes/*` | Quản lý mã giảm giá | Sanctum + Admin/Staff |
| `/admin/wallet-transactions/*` | Quản lý giao dịch ví | Sanctum + Admin/Staff |
| `/admin/banner/*` | Quản lý banner | Sanctum + Admin/Staff |
| `/admin/posts/*` | Quản lý bài viết | Sanctum + Admin/Staff |
| `/admin/reviews/*` | Quản lý đánh giá | Sanctum + Admin/Staff |
| `/admin/tin-nhans/*` | Quản lý tin nhắn | Sanctum + Admin/Staff |
| `/admin/shipping-fees/*` | Quản lý phí ship | Sanctum + Admin/Staff |
| `/admin/contacts/*` | Quản lý liên hệ | Sanctum + Admin/Staff |
| `/admin/dashboard/` | Thống kê | Sanctum + Admin/Staff |

### Client API (`/api/`)

| Prefix | Chức năng | Auth |
|---|---|---|
| `/auth/*` | Đăng ký, Đăng nhập, OTP, Quên MK | — / Sanctum |
| `/products/*` | Danh sách, Chi tiết, Lọc SP | — |
| `/categories` | Danh mục | — |
| `/banner` | Banner trang chủ | — |
| `/posts/*` | Bài viết | — |
| `/cart/*` | Giỏ hàng | Sanctum |
| `/client/orders/*` | Đơn hàng khách | Sanctum |
| `/review/*` | Đánh giá sản phẩm | Sanctum |
| `/wallet/*` | Ví điện tử | Sanctum |
| `/wishlists/*` | SP yêu thích | Sanctum |
| `/payment/vnpay/*` | Thanh toán VNPay | Sanctum |
| `/payment/zalopay/*` | Thanh toán ZaloPay | Sanctum |
| `/tin-nhans/*` | Tin nhắn | Sanctum |
| `/contact/*` | Liên hệ | — |
| `/chat` | AI Chatbot | — |
| `/client/profile` | Hồ sơ cá nhân | Sanctum |
| `/client/discount-codes` | Mã giảm giá của tôi | Sanctum |

---

## 📊 Database Models (27 Models)

```
User            — Người dùng (Admin/Staff/Customer)
Role            — Vai trò
Product         — Sản phẩm
Category        — Danh mục
Attribute       — Thuộc tính (Màu, Size...)
AttributeValue  — Giá trị thuộc tính
Variant         — Biến thể sản phẩm
VariantAttribute— Thuộc tính biến thể
Cart            — Giỏ hàng
CartItem        — Chi tiết giỏ hàng
Order           — Đơn hàng
OrderDetail     — Chi tiết đơn hàng
PaymentMethod   — Phương thức thanh toán
DiscountCode    — Mã giảm giá
UserDiscountCode— Mã giảm giá người dùng
Wallet          — Ví điện tử
WalletTransaction— Giao dịch ví
DanhGia         — Đánh giá sản phẩm
Banner          — Banner quảng cáo
Post            — Bài viết / Tin tức
Message         — Tin nhắn
Wishlist        — Sản phẩm yêu thích
Diachi          — Địa chỉ giao hàng
Contact         — Liên hệ / Phản hồi
Shipping        — Vận chuyển
ShippingFee     — Phí vận chuyển
ActivityLog     — Nhật ký hoạt động
```

---

## 🖼 Screenshots

> 📸 *Thêm ảnh chụp màn hình tại đây để minh họa giao diện.*


![Trang chủ](./screenshots/trangchu.png)
![Danh sách sản phẩm](./screenshots/a1.png)
![Chi tiết sản phẩm](./screenshots/a2.png)
![Trang thanh toán](./screenshots/a4.png)
![Trang liên hệ](./screenshots/a5.png)
![Trang ví sản phẩm](./screenshots/a1.png)

![Giỏ hàng](./screenshots/a3.png)
![Admin Dashboard](./screenshots/a7.png)


---

## 🤝 Đóng góp

1. Fork dự án
2. Tạo branch tính năng (`git checkout -b feature/tinh-nang-moi`)  
3. Commit thay đổi (`git commit -m 'Thêm tính năng mới'`)
4. Push lên branch (`git push origin feature/tinh-nang-moi`)  
5. Tạo Pull Request

---

## 📄 Giấy phép

Dự án được phát triển phục vụ mục đích học tập — **Đồ án tốt nghiệp (DATN)**.

---

<p align="center">
  Made with ❤️ by DATN Team
</p>
