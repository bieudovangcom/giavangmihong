# Biểu Đồ Vàng - Giá vàng Mi Hồng GitHub Pages

Bộ source này được chuyển từ file HTML gốc sang dạng tĩnh để chạy trực tiếp trên GitHub Pages.

## Cấu trúc

```text
.
├── index.html
├── 404.html
├── .nojekyll
└── gia-vang/
    └── mihong/
        └── index.html
```

## Đã fix

- Sửa `type="...-text/javascript"` do Cloudflare Rocket Loader tạo ra, giúp JavaScript chạy lại bình thường.
- Xóa `/cdn-cgi/...`, Rocket Loader và Cloudflare Insights để tránh lỗi 404 trên GitHub Pages.
- Giải mã email bị Cloudflare che thành email thật.
- Xóa `csrf_token` vì GitHub Pages là web tĩnh, không có backend xử lý CSRF.
- Thêm Tailwind CDN fallback để layout không vỡ khi chạy độc lập.
- Thêm script nhỏ cho mobile menu, submenu và ô tìm kiếm.
- Thêm `.nojekyll` để GitHub Pages không bỏ qua file/thư mục đặc biệt.
- Tạo thêm đường dẫn `/gia-vang/mihong/` để khớp URL canonical.

## Cách deploy GitHub Pages

1. Tạo repository mới trên GitHub.
2. Upload toàn bộ file/thư mục trong bộ source này lên repo.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**.
5. Chọn branch `main`, thư mục `/root`, rồi bấm **Save**.
6. Mở link GitHub Pages được GitHub cấp.

## Lưu ý

Source vẫn dùng một số asset từ domain gốc `https://bieudovang.com/` như logo, CSS và JavaScript ngoài. Nếu muốn chạy độc lập 100%, cần tải các asset đó về thư mục local và đổi lại đường dẫn.
