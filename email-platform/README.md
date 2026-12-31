# Email Platform (tên tạm)

Bộ tài liệu để xây một nền tảng gửi email cho lập trình viên, hoạt động tương tự [Resend](https://resend.com): khách hàng xác minh tên miền, lấy API key, gọi API để gửi email, rồi theo dõi từng email có tới nơi hay không.

**Trạng thái:** mới có tài liệu, chưa có code.

## Đọc theo thứ tự

| File | Trả lời câu hỏi |
|---|---|
| [docs/01-san-pham.md](docs/01-san-pham.md) | Resend là gì, ta làm phần nào, bỏ phần nào? |
| [docs/02-kien-truc.md](docs/02-kien-truc.md) | Hệ thống gồm những gì, một email đi qua đâu? |
| [docs/03-database.md](docs/03-database.md) | Lưu dữ liệu thế nào? (SQL chạy được) |
| [docs/04-api.md](docs/04-api.md) | API công khai có endpoint nào, trả gì? |
| [docs/05-gui-email.md](docs/05-gui-email.md) | DNS, SES, bounce, tracking, hủy đăng ký |
| [docs/06-webhook.md](docs/06-webhook.md) | Báo sự kiện cho khách hàng ra sao? |
| [docs/07-dashboard.md](docs/07-dashboard.md) | Giao diện có màn hình nào? |
| [docs/08-bao-mat.md](docs/08-bao-mat.md) | Chặn spammer và bảo vệ dữ liệu thế nào? |
| [docs/09-chi-phi-va-gia.md](docs/09-chi-phi-va-gia.md) | Tốn bao nhiêu, bán bao nhiêu? |
| [docs/10-lo-trinh.md](docs/10-lo-trinh.md) | Làm gì trước, khi nào coi là xong? |

[CLAUDE.md](CLAUDE.md) là luật cho AI viết code trong thư mục này. Để bắt đầu, mở Claude Code tại đây và yêu cầu: *"Làm Giai đoạn 0 trong docs/10-lo-trinh.md"*.

## Việc bạn phải tự quyết hoặc tự làm

1. **Tên và tên miền.** Đổi tên tạm, tiền tố API key `ep_` và các địa chỉ `example.com`. Không dùng tên, logo, câu chữ hay giao diện sao chép từ Resend.
2. **Tài khoản AWS và xin SES ra khỏi sandbox.** Nên nộp sớm: khi chưa được duyệt, bạn chỉ gửi được tới địa chỉ đã xác minh, tối đa 200 email/24 giờ.
3. **Khách hàng mục tiêu.** Tài liệu giả định là lập trình viên và SaaS nhỏ ở Việt Nam. Nếu khác, sửa file 01 và 09.

## Độ tin cậy của thông tin về Resend

- **Endpoint, trường dữ liệu, tên sự kiện, mã lỗi:** lấy từ [OpenAPI chính thức v1.5.1](https://github.com/resend/resend-openapi) và [SDK Node chính thức](https://github.com/resend/resend-node), đọc ngày 31/12/2026.
- **Giới hạn, lịch gửi lại webhook, giá:** đối chiếu với [tài liệu](https://resend.com/docs/llms.txt) và [trang giá](https://resend.com/docs/knowledge-base/what-is-resend-pricing.md) chính thức ngày 31/12/2026. Giá có thể đổi, hãy xem lại trước khi dùng.
- **Kiến trúc, database, lộ trình:** là đề xuất cho dự án này. Resend không công bố đầy đủ hệ thống nội bộ của họ.
