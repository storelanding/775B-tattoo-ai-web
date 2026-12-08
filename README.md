# Make your tattoo website

Site tĩnh bằng HTML và CSS. Mở `index.html` để xem tại máy. Thông tin ứng dụng và nguồn ảnh nằm trong `site.json`.

## Triển khai

- **Cloudflare Pages** → kết nối repo, chọn preset **None**, để trống lệnh build và đặt thư mục đầu ra là `/`. Cấu hình tên miền trong **Custom domains**.
- **Vercel** → import repo, chọn preset **Other**, để trống lệnh build và đặt thư mục đầu ra là `.`. Cấu hình tên miền trong **Settings → Domains**.

Tên miền khai báo ở mục website nhà phát triển trên Google Play cần phục vụ `/app-ads.txt`. URL chính sách quyền riêng tư trên Google Play trỏ tới `/policies.html` trên tên miền đó.

- **Privacy Policy URL:** `https://make-yourtattoo-ai.vercle.app/policies.html`
- **Data deletion URL** (Google Play › Data safety): `https://make-yourtattoo-ai.vercle.app/policies.html#delete-data`
