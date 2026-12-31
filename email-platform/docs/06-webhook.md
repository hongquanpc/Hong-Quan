# 06. Webhook

Webhook báo cho hệ thống của khách khi có sự kiện, để họ khỏi phải hỏi API liên tục.

## Sự kiện

| Nhóm | Sự kiện | GĐ |
|---|---|---|
| Email | `email.sent`, `email.scheduled`, `email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`, `email.opened`, `email.clicked`, `email.failed`, `email.suppressed` | 2 |
| Tên miền | `domain.created`, `domain.updated`, `domain.deleted` | 2 |
| Danh sách chặn | `suppression.added`, `suppression.removed` | 2 |
| Liên hệ | `contact.created`, `contact.updated`, `contact.deleted`, `contact.topics.updated` | 3 |
| Chủ đề | `topic.created`, `topic.updated`, `topic.deleted` | 3 |
| Nhận email | `email.received` | 4 |

Resend còn nhóm `inbox.*`, ta không làm.

```json
{
  "type": "email.bounced",
  "created_at": "2027-01-15T08:00:03.000Z",
  "data": {
    "email_id": "0192f0c1-7a10-7000-8000-000000000001",
    "message_id": "<0100...@ap-southeast-1.amazonses.com>",
    "created_at": "2027-01-15T08:00:00.000Z",
    "from": "Shop <hello@shop.vn>",
    "to": ["khach@example.com"],
    "subject": "Đơn hàng #123",
    "tags": { "type": "order" },
    "bounce": { "type": "Permanent", "subType": "General", "message": "Mailbox does not exist" }
  }
}
```

Trường thêm theo loại: `click { ipAddress, link, timestamp, userAgent }`, `failed { reason }`, `suppressed { type, message }`. `broadcast_id` và `template_id` có khi phù hợp.

## Chữ ký

Theo chuẩn [Standard Webhooks](https://www.standardwebhooks.com), cũng là thuật toán SDK Resend đang dùng. Tài liệu Resend đặt tên header là `svix-id`, `svix-timestamp`, `svix-signature`; ta dùng tên theo chuẩn:

```
webhook-id: <id lần giao, giữ nguyên khi gửi lại>
webhook-timestamp: <giây Unix>
webhook-signature: v1,<base64>
```

- Chữ ký = `base64(HMAC-SHA256(secret, id + "." + timestamp + "." + body_thô))`. Secret là phần sau `whsec_`, giải mã base64.
- Bên nhận so sánh bằng hàm thời gian cố định và từ chối nếu lệch quá 5 phút.
- Phải kiểm tra trên **body thô**, không phải JSON đã parse rồi ghép lại.
- Xoay secret: trong 24 giờ, gửi hai chữ ký cách nhau bằng dấu cách, một theo secret mới, một theo secret cũ.

## Giao và thử lại

- Thành công là HTTP 200–299 trong 10 giây. Không đi theo chuyển hướng.
- Lịch thử lại giống Resend: ngay lập tức, sau 5 giây, 5 phút, 30 phút, 2 giờ, 5 giờ, 10 giờ, thêm 10 giờ nữa. Hết lượt thì `failed`.
- Endpoint lỗi liên tục 5 ngày thì tắt và gửi email báo khách.
- Không cam kết thứ tự và có thể giao trùng. Tài liệu cho khách phải nói rõ: chống trùng bằng `webhook-id`.
- Phát lại thủ công tạo thêm một lần giao ngay, không đổi lịch tự động đang chạy.
- Giới hạn số kết nối đồng thời theo từng endpoint, để một máy chủ chậm không làm nghẽn khách khác.

## Chống SSRF

Khách có thể nhập URL trỏ vào mạng nội bộ của ta. Bắt buộc:

- Chỉ `https`, cổng 443.
- Phân giải DNS, từ chối IP nội bộ, loopback, link-local (gồm `169.254.169.254`) và IPv6 tương đương.
- Kết nối đúng IP vừa kiểm tra, để DNS không đổi giữa chừng.
- Chặn thêm ở tường lửa mạng của worker.
