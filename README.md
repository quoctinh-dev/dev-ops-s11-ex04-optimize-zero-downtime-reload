# Bài 4: Tối ưu hóa và Reload cấu hình không gián đoạn

## 1. Cấu trúc thư mục
- `default.conf`: Cấu hình Nginx bật `client_max_body_size 10m` và nén `gzip` cho HTML, CSS, JS, JSON.
- `README.md`: Tóm tắt cấu hình tối ưu, quy trình kiểm tra cú pháp và giải đáp câu hỏi tình huống.

## 2. Tối ưu hóa Upload & Gzip
- `client_max_body_size 10m;`: Tăng giới hạn kích thước body của request lên 10MB, xử lý lỗi `413 Request Entity Too Large` khi người dùng tải ảnh avatar 3MB.
- Cấu hình `gzip`: Nén các định dạng văn bản (`text/plain`, `text/css`, `application/javascript`, `application/json`, ...) trước khi gửi về client để giảm băng thông và tăng tốc tải trang.

## 3. Kiểm tra cấu hình & Zero-downtime Reload trên Production
1. **Kiểm tra cú pháp trước tiên:** Chạy `sudo nginx -t` để đảm bảo không có lỗi cú pháp trước khi áp dụng.
2. **Dùng `systemctl reload nginx` thay vì `systemctl restart nginx`:**
   - `systemctl reload nginx` áp dụng cấu hình mới mà không ngắt đột ngột các kết nối đang xử lý (các worker cũ hoàn tất request đang chạy, worker mới nhận request mới — đảm bảo zero-downtime).
   - `systemctl restart nginx` dừng toàn bộ process hiện tại rồi bật lại, dễ làm gián đoạn request của khách hàng đang online hoặc gây downtime nếu cấu hình mới có lỗi.