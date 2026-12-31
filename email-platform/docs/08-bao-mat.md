# 08. Bảo mật và chống lạm dụng

Rủi ro lớn nhất không phải bị tấn công, mà là **kẻ gửi spam và lừa đảo dùng nền tảng**. Nếu để lọt, AWS khóa tài khoản và mọi khách hàng ngừng gửi được.

## Chặn spammer

| Lớp | Biện pháp |
|---|---|
| Đăng ký | Xác minh email, CAPTCHA, chặn email dùng một lần, giới hạn số tài khoản theo IP |
| Trước khi xác minh tên miền | Chỉ gửi được tới chính email của mình |
| Tên miền | Xác minh DNS bắt buộc; người duyệt tên miền giả thương hiệu (`vietcornbank.com`) |
| Team mới | Giới hạn ngày tăng dần ([05](05-gui-email.md)) |
| Nội dung | Kiểm tra link với danh sách độc hại; chặn đính kèm thực thi (`.exe`, `.js`, `.scr`...) |
| Danh sách nhập | Cảnh báo nhiều địa chỉ chung (`info@`), tên miền không có MX |
| Khi đang gửi | Tự dừng team khi vượt ngưỡng bounce hoặc khiếu nại |
| Toàn hệ thống | Nút dừng khẩn cấp theo team và cho tất cả |

Cần trang quản trị nội bộ: tìm team, xem tỷ lệ, khóa, mở, ghi lý do. Cần địa chỉ `abuse@` có người đọc và Điều khoản cấm mua danh sách email.

## API key

- Tạo từ 32 byte ngẫu nhiên: `ep_<base62>`. Tiền tố giúp công cụ quét mã nguồn phát hiện key bị lộ.
- Chỉ lưu SHA-256. Key đủ ngẫu nhiên nên không cần bcrypt.
- Cache key trong Redis tối đa 60 giây và xóa cache ngay khi thu hồi.
- Khuyên khách dùng `sending_access` giới hạn theo tên miền.

## Dữ liệu

- TLS ở mọi kết nối; mã hóa lưu trữ cho Postgres và S3.
- Secret webhook mã hóa bằng khóa trong KMS.
- S3 không công khai; tải qua link ký hết hạn sau 1 giờ.
- Log không chứa nội dung email. Email chứa OTP và link đặt lại mật khẩu, nên thời hạn lưu nội dung càng ngắn càng tốt và cho khách tắt lưu.
- Nhân viên xem nội dung email của khách phải có lý do và được ghi `audit_logs`.

## Đăng nhập dashboard

Dùng thư viện hoặc dịch vụ xác thực có sẵn, không tự viết. Hỗ trợ link qua email hoặc Google, và xác thực hai lớp. Cookie `HttpOnly`, `Secure`, `SameSite=Lax`, có chống CSRF.

Email đăng nhập của ta phải đi qua một đường gửi riêng. Nếu dùng chính nền tảng, khi hệ thống hỏng thì không ai đăng nhập được để sửa.

## Danh sách kiểm tra mỗi endpoint

- [ ] Lọc theo `team_id`, có test chéo team
- [ ] Kiểm tra quyền của key hoặc vai trò
- [ ] Zod giới hạn độ dài và kích thước
- [ ] Không cho ký tự xuống dòng trong header, tiêu đề, tên người gửi
- [ ] URL của khách đi qua hàm chống SSRF
- [ ] Lỗi trả ra không lộ chi tiết nội bộ

## Pháp lý (cần luật sư xác nhận)

- **Việt Nam:** Nghị định 91/2020/NĐ-CP về chống thư rác (đồng ý trước, gắn nhãn quảng cáo, cách từ chối) và Luật Bảo vệ dữ liệu cá nhân có hiệu lực từ 01/01/2026, gồm quy định chuyển dữ liệu ra nước ngoài, liên quan vì dữ liệu nằm ở AWS Singapore.
- **Khách ở nước ngoài:** GDPR (EU) và CAN-SPAM (Mỹ).
- Cần có: Điều khoản, Chính sách bảo mật, Chính sách sử dụng, Thỏa thuận xử lý dữ liệu.
