# Phan Văn Lộc — Bio & Liên kết cá nhân

Trang bio cá nhân tĩnh chạy trên GitHub Pages: **https://phanloc2006.github.io/**

## Cách cập nhật thông tin & dán thêm link
Mở file `index.html` trên GitHub và chỉnh sửa phần JSON trong thẻ:

```html
<script id="profile-config" type="application/json">
  ...
</script>
```

- Các liên kết để `"url": ""` hoặc `"enabled": false` sẽ tự ẩn khỏi trang công khai.
- Người xem truy cập trang chỉ xem thông tin, sao chép link và chuyển giao diện sáng/tối.

## Cấu trúc file
- `index.html` — Trang bio chính (chỉ xem, có Light/Dark mode)
- `list-game.html` — Trang phụ (đang ẩn)
- `xman.html` — Trang phụ (đang ẩn)
