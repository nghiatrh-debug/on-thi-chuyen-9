# Web App Ôn Thi Vào Lớp 10 & Trường Chuyên — Vật Lý & Toán 9

Bộ tài liệu web tương tác hoàn toàn tĩnh (HTML/CSS/JS thuần, không cần backend, không phụ thuộc CDN, không cần build step), sẵn sàng deploy trực tiếp lên **GitHub Pages**, **Vercel** hoặc **Cloudflare Pages**.

## Cấu trúc thư mục

- `index.html` — Trang chủ Web App tổng hợp tiến độ cả 3 học phần (442 thẻ bài tập, 281 sơ đồ SVG).
- `manifest.json`, `icon.svg`, `.nojekyll` — Cấu hình PWA (cài thành biểu tượng App trên điện thoại/iPad) và tắt Jekyll trên GitHub Pages.
- `vat-ly-9/` — **Vật Lý 9 Luyện thi Chuyên** (6 Chủ đề + `index.html`, 290 thẻ bài tập, 155 sơ đồ SVG).
- `toan-9-thuc-te/` — **Toán 9 Lập PT & Toán Thực tế** (6 Dạng `2.45 → 2.160` + `index.html`, 116 bài, 88 sơ đồ SVG).
- `toan-9-hinh-hoc/` — **Hình học Đường tròn 9 ôn thi vào 10 & PTNK** (4 Dạng `5.107 → 5.142` + `index.html`, 36 bài, 38 sơ đồ SVG).

## Cách đẩy lên GitHub & bật GitHub Pages (cho tài khoản Agy đã kết nối GitHub)

1. Khởi tạo git trong thư mục này (`git init`, `git add .`, `git commit -m "Initial deploy: Web App On Thi Ly & Toan 9"`).
2. Tạo repo mới trên GitHub (ví dụ `on-thi-chuyen-9`, chế độ **Public** để bật GitHub Pages miễn phí) hoặc đẩy vào repo có sẵn:
   ```bash
   gh repo create on-thi-chuyen-9 --public --source=. --remote=origin --push
   ```
3. Bật **GitHub Pages** cho nhánh `main`, thư mục gốc `/` (root):
   ```bash
   gh api -X POST repos/{owner}/on-thi-chuyen-9/pages -f source[branch]=main -f source[path]=/
   ```
4. Sau ~1 phút, Web App sẽ hoạt động tại:
   `https://<username>.github.io/on-thi-chuyen-9/`
