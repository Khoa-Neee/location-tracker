# 📍 Location Tracker

Ứng dụng theo dõi vị trí thiết bị theo thời gian thực, được xây dựng với HTML, CSS, JavaScript và Supabase.

![Demo](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

## ✨ Tính năng

- 🔢 **Tạo mã theo dõi 6 số** - Chia sẻ mã để người khác theo dõi
- 🗺️ **Bản đồ real-time** - Xem vị trí trên bản đồ OpenStreetMap
- 📍 **Cập nhật 5 giây/lần** - Vị trí được cập nhật liên tục
- 🔒 **Tự động xóa** - Dữ liệu bị xóa khi đóng tab
- 📱 **Responsive** - Hoạt động trên cả desktop và mobile
- 🔍 **Phóng to bản đồ** - Xem toàn màn hình
- 🔄 **Giữ session khi F5** - Không mất dữ liệu khi refresh

## 🛠️ Công nghệ sử dụng

- **Frontend**: HTML, CSS, JavaScript
- **Database**: [Supabase](https://supabase.com) (PostgreSQL)
- **Map**: [Leaflet.js](https://leafletjs.com) + OpenStreetMap
- **Location API**: Browser Geolocation API

## 🚀 Cài đặt

### 1. Clone repository
```bash
git clone https://github.com/YOUR_USERNAME/location-tracker.git
cd location-tracker
```

### 2. Cấu hình Supabase

1. Tạo tài khoản tại [supabase.com](https://supabase.com)
2. Tạo project mới
3. Chạy SQL để tạo bảng:

```sql
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    code TEXT UNIQUE NOT NULL,
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    city TEXT,
    accuracy INTEGER,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tắt RLS để cho phép anonymous access
ALTER TABLE locations DISABLE ROW LEVEL SECURITY;
```

4. Cập nhật `SUPABASE_URL` và `SUPABASE_KEY` trong `create.html` và `track.html`

### 3. Chạy local

Sử dụng Live Server hoặc mở trực tiếp file `index.html`

```bash
# Với VS Code Live Server
# Hoặc dùng Python
python -m http.server 8000
```

## 📖 Cách sử dụng

### Chia sẻ vị trí:
1. Mở trang **"Tạo thiết bị"**
2. Nhập tên thiết bị
3. Cho phép truy cập vị trí
4. Chia sẻ mã 6 số cho người cần theo dõi

### Theo dõi vị trí:
1. Mở trang **"Theo dõi"**
2. Nhập mã 6 số
3. Xem vị trí trên bản đồ

## 📁 Cấu trúc thư mục

```
├── index.html      # Trang chủ
├── create.html     # Trang tạo thiết bị
├── track.html      # Trang theo dõi
├── style.css       # CSS styles
├── app.js          # JavaScript utilities
└── README.md       # Documentation
```

## ⚠️ Lưu ý

- **Quyền vị trí**: Cần cho phép truy cập vị trí trong browser và Windows
- **Độ chính xác**: 
  - Laptop (WiFi): ~50-500m
  - Điện thoại (GPS): ~10-50m
- **Bảo mật**: Mã Supabase trong code là public key, an toàn để expose

## 📄 License

MIT License - Sử dụng tự do cho mục đích học tập và cá nhân.

---

Made with ❤️ by Khoa Châu
