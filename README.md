# 📦 Hệ thống Quản lý Thiết bị Công nghệ

Dự án quản lý thiết bị công nghệ được xây dựng trên nền tảng **Directus** - một Headless CMS mạnh mẽ, cho phép quản lý dữ liệu thiết bị, phân loại, theo dõi trạng thái, và tạo báo cáo một cách linh hoạt.

## 🚀 Tính năng chính

- ✅ **Quản lý Thiết bị**: Thêm, sửa, xóa thông tin thiết bị công nghệ (laptop, máy tính, điện thoại, máy in, v.v.)
- ✅ **Phân loại & Lọc**: Hệ thống phân loại theo danh mục, thương hiệu, trạng thái (mới, đang dùng, hỏng, thanh lý)
- ✅ **Theo dõi Lịch sử**: Ghi chú bảo trì, sửa chữa, bàn giao thiết bị
- ✅ **Quản lý File**: Upload hình ảnh thiết bị, tài liệu bảo hành, hướng dẫn sử dụng
- ✅ **Phân quyền**: Hệ thống Role-based Access Control (RBAC) cho admin, người quản lý, nhân viên
- ✅ **API tự động**: RESTful API + GraphQL để tích hợp với các hệ thống khác
- ✅ **Dashboard & Báo cáo**: Thống kê thiết bị theo trạng thái, giá trị tài sản

## 🛠️ Công nghệ sử dụng

| Công nghệ | Phiên bản | Mục đích |
|-----------|-----------|----------|
| **Directus** | 11.14.0 | Headless CMS Backend |
| **Node.js** | 20.x | Runtime environment |
| **PostgreSQL** | 13+ (Neon DB) | Database chính |
| **SQLite** | 5.1.7 | Database local (cho dev) |
| **Docker** | Latest | Container hóa (optional) |

## � Yêu cầu hệ thống

- **Node.js**: >= 18.x (khuyến nghị 20.x)
- **npm** hoặc **yarn**
- **PostgreSQL** (nếu chạy production) hoặc SQLite (nếu chạy local)
- **RAM**: Tối thiểu 512MB (khuyến nghị 1GB+)

## � Cài đặt

### 1. Clone repository

```bash
git clone https://github.com/ThagDev/StorageManage.git
cd tech-equipment-manager
```

### 2. Cài đặt dependencies

```bash
npm install
```

### 3. Cấu hình môi trường

#### 🔹 Chạy với SQLite (Local Development - Đơn giản nhất)

Tạo file `.env` ở thư mục gốc:

```env
# Database Configuration
KEY=random-key-123456789
SECRET=random-secret-987654321
DB_CLIENT='sqlite3'
DB_FILENAME='./data.db'

# Directus Configuration
HOST="127.0.0.1"
PORT=8055
PUBLIC_URL=http://localhost:8055

# Admin Configuration
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=admin

# CORS Configuration
CORS_ENABLED=true
CORS_ORIGIN=*

# Cache Configuration
CACHE_ENABLED=false

# Uploads
STORAGE_LOCATIONS="local"
STORAGE_LOCAL_ROOT="./tech-equipment-manager/uploads"

# Extensions
EXTENSIONS_PATH="./tech-equipment-manager/extensions"
```

#### 🔹 Chạy với PostgreSQL (Production)

Thay thế phần Database Configuration trong `.env`:

```env
DB_CLIENT='pg'
DB_HOST='your-database-host.neon.tech'
DB_PORT='5432'
DB_DATABASE='your_database_name'
DB_USER='your_username'
DB_PASSWORD='your_password'
DB_SSL='true'
```

### 4. Khởi tạo Database

```bash
npm run bootstrap
```

Lệnh này sẽ:
- Tạo các bảng hệ thống của Directus
- Tạo tài khoản admin mặc định (dựa vào `ADMIN_EMAIL` và `ADMIN_PASSWORD` trong `.env`)

### 5. Chạy ứng dụng

#### Development Mode:
```bash
npm run dev
```

#### Production Mode:
```bash
npm start
```

Ứng dụng sẽ chạy tại: **http://localhost:8055**

## 🎮 Sử dụng

1. Truy cập **http://localhost:8055** trên trình duyệt
2. Đăng nhập bằng tài khoản admin:
   - **Email**: `admin@example.com` (hoặc như trong file `.env`)
   - **Password**: `admin`
3. Bắt đầu tạo Collections (Bảng) cho thiết bị của bạn:
   - Ví dụ: `devices`, `categories`, `brands`, `maintenance_logs`

## � Cấu trúc thư mục

```
tech-equipment-manager/
├── tech-equipment-manager/   # Thư mục cấu hình Docker và uploads
│   ├── .env.example        # File env mẫu
│   ├── docker-compose.yaml # Docker config
│   ├── uploads/            # Thư mục lưu file upload
│   └── extensions/         # Custom extensions
├── .env                    # File cấu hình môi trường (không commit)
├── .gitignore              # Git ignore file
├── data.db                 # SQLite database (nếu dùng SQLite)
├── package.json            # Node dependencies
└── README.md               # File này
```

## � Các lệnh hữu ích

| Lệnh | Mô tả |
|------|-------|
| `npm run dev` | Chạy server ở chế độ development |
| `npm start` | Chạy server ở chế độ production |
| `npm run bootstrap` | Khởi tạo database lần đầu |
| `npx directus schema snapshot ./snapshot.yaml` | Tạo snapshot của database schema |
| `npx directus schema apply ./snapshot.yaml` | Apply snapshot vào database |

## 🐳 Chạy với Docker (Optional)

Nếu bạn muốn chạy bằng Docker:

```bash
cd tech-equipment-manager
docker compose up -d
```

## 🌐 API Endpoints

Sau khi khởi động, bạn có thể truy cập:

- **Admin Dashboard**: `http://localhost:8055`
- **REST API**: `http://localhost:8055/items/{collection_name}`
- **GraphQL**: `http://localhost:8055/graphql`
- **API Documentation**: `http://localhost:8055/server/specs/oas`

## 🔐 Bảo mật

**⚠️ Quan trọng:** Trước khi deploy production:

1. Thay đổi `KEY` và `SECRET` trong `.env` bằng chuỗi ngẫu nhiên dài (>= 32 ký tự)
2. Đổi mật khẩu admin mặc định
3. Cấu hình CORS cho đúng domain của bạn (không dùng `*`)
4. Bật SSL/HTTPS
5. Thêm biến `DB_SSL='true'` nếu dùng PostgreSQL cloud

## 🐛 Troubleshooting

### Lỗi: "Cannot find module 'directus'"
```bash
rm -rf node_modules package-lock.json
npm install
```

### Lỗi: "Database connection failed"
- Kiểm tra lại thông tin kết nối trong `.env`
- Đảm bảo PostgreSQL server đang chạy (nếu dùng local)
- Kiểm tra firewall/network nếu dùng cloud database

### Lỗi: "Port 8055 already in use"
```bash
# Tìm process đang dùng port 8055
lsof -i :8055
# Hoặc đổi PORT trong file .env
```

## 📝 License

MIT License

## � Liên hệ

- **GitHub**: [@ThagDev](https://github.com/ThagDev)
- **Repository**: [StorageManage](https://github.com/ThagDev/StorageManage)

---

**Ghi chú**: File `.env` chứa thông tin nhạy cảm, đừng commit lên Git!
