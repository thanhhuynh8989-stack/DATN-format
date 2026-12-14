# Chuẩn hóa Thể thức Đồ án Tốt nghiệp (PWA)

Ứng dụng web tĩnh (Progressive Web App) định dạng và tái cấu trúc tệp báo cáo Đồ án Tốt nghiệp (`.docx`) chuẩn quy định ngay trên trình duyệt điện thoại và máy tính.

## Các tệp trong gói
- `index.html`: Giao diện ứng dụng và bộ xử lý XML trực tiếp trên trình duyệt (JSZip + DOMParser).
- `manifest.json`: Cấu hình PWA cho phép cài đặt ra màn hình chính Android/iOS.
- `sw.js`: Service Worker hỗ trợ chạy Offline.
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`: Bộ biểu tượng ứng dụng chuẩn PWA.

## Hướng dẫn đưa lên GitHub Pages
1. Tạo một Repository mới trên GitHub (chế độ **Public**).
2. Giải nén gói này và tải toàn bộ 7 tệp vào thư mục gốc của Repository.
3. Vào **Settings** -> **Pages** -> **Branch**: chọn `main` (`/root`) -> bấm **Save**.
4. Mở đường dẫn GitHub Pages trên trình duyệt điện thoại (Chrome/Safari) và chọn **Cài đặt ứng dụng / Thêm vào Màn hình chính**.
