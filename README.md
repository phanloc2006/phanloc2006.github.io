# Phan Văn Lộc — Bio & Liên kết cá nhân

Trang bio cá nhân tĩnh chạy trực tiếp trên GitHub Pages: **https://phanloc2006.github.io/**

## Cách chỉnh sửa & dán thêm link

### Cách 1: Chỉnh trực quan trên trình duyệt
1. Mở trang web và bấm nút **Chỉnh sửa Bio** ở cuối trang (hoặc truy cập `https://phanloc2006.github.io/?edit`).
2. Cập nhật tên, handle, bio, avatar, sở thích hoặc dán link Facebook, Instagram, TikTok, YouTube, Discord, Zalo, Email...
3. Bấm **Tải `index.html`**.
4. Vào repo này trên GitHub → chọn `index.html` (hoặc **Add file → Upload files**) → thay thế bằng file vừa tải về → **Commit changes**.

### Cách 2: Sửa trực tiếp trong code
Mở file `index.html` và chỉnh sửa phần JSON trong thẻ:

```html
<script id="profile-config" type="application/json">
  ...
</script>
```

Các liên kết để `"url": ""` hoặc `"enabled": false` sẽ tự ẩn khỏi trang công khai.

## Cấu trúc file
- `index.html` — Trang bio chính (gồm giao diện sáng/tối & công cụ chỉnh sửa tích hợp)
- `list-game.html` — Danh sách trò chơi yêu thích
- `xman.html` — Các blog hay đáng đọc
