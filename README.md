# Project Manager

Dự án Laravel + React + MySQL chạy bằng Docker.

## Cấu trúc dự án
- `backend/`: Laravel API
- `frontend/`: React (Vite)
- `docker/`: Dockerfiles và config cho Nginx, PHP, Frontend

## Hướng dẫn khởi chạy

### 1. Khởi động các container
Chạy lệnh sau ở thư mục gốc:
```bash
docker-compose up -d --build
```

### 2. Cài đặt Backend (chỉ cần chạy lần đầu hoặc khi đổi dependency)
```bash
docker exec -it laravel_app composer install
docker exec -it laravel_app php artisan migrate
```

### 3. Cấu hình DNS (Quan trọng)
Để truy cập được domain `manager.local`, bạn cần thêm dòng sau vào file hosts của Windows (`C:\Windows\System32\drivers\etc\hosts`):
```text
127.0.0.1 manager.local
```

### 4. Truy cập dự án
- **Frontend**: [http://localhost:5173](http://localhost:5173)
- **Backend (API)**: [http://manager.local/api/test](http://manager.local/api/test)


## Ghi chú
- Frontend đã được cấu hình proxy tự động chuyển các request từ `/api/*` sang Backend.
- Database MySQL được lưu trữ trong volume `db_data` để tránh mất dữ liệu khi xóa container.
- File `.env` của Laravel đã được cấu hình sẵn để kết nối với container `db`.
