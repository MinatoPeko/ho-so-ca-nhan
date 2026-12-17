# Hồ sơ cá nhân - Vũ Đức Hiếu

Trang hồ sơ cá nhân được xây dựng bằng **HTML5 ngữ nghĩa** và **CSS3 thuần** (không framework, không JavaScript).

## Cấu trúc dự án

- `index.html`: Cấu trúc trang gồm `header` (Hero + `nav` + nút đổi Sáng/Tối), `main` (5 `section`: Giới thiệu, Dự án của tôi, Sở thích, Học vấn & Đào tạo, Liên hệ) và `footer`.
- `style.css`:
  - Reset CSS cơ bản và typography dễ đọc.
  - Toàn bộ màu sắc và khoảng cách khai báo qua CSS Variables trong `:root`.
  - Hỗ trợ chế độ tối (`prefers-color-scheme: dark` và nút chuyển trực tiếp thuần CSS).
  - Bố cục Flexbox (navbar) + CSS Grid (lưới Dự án của tôi) + Card hover + animation `@keyframes` cho icon.
  - Responsive theo 3 kích thước: điện thoại (375px), tablet (768px), laptop (1024px+).
- `avatar-placeholder.svg`: Icon ảnh đại diện mặc định.

## Kiểm tra

- W3C Nu HTML Checker: 0 lỗi, 0 cảnh báo.
- Hiển thị gọn gàng trên 375px, không thanh cuộn ngang, menu không tràn.
