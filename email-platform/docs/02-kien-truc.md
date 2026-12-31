# 02. Kiến trúc

## Quyết định chính

**Dùng Amazon SES để giao email, không tự dựng máy chủ mail.** Tự dựng nghĩa là phải tự nuôi uy tín IP trong nhiều tháng. Mọi lời gọi SES nằm sau interface `EmailProvider`, để sau này đổi hoặc thêm nhà cung cấp.

**Dùng một PostgreSQL, một Redis.** Postgres là nguồn sự thật. Redis chỉ chứa hàng đợi và bộ đếm; mất Redis không được mất email.

## Sơ đồ

```mermaid
flowchart LR
  K[App của khách] -->|HTTPS| API[apps/api]
  U[Trình duyệt] --> WEB[apps/web]
  WEB --> PG[(PostgreSQL)]
  API --> PG
  API --> RD[(Redis)]
  API --> S3[(S3)]
  RD --> W[apps/worker]
  W --> PG
  W --> S3
  W -->|SES v2| SES[Amazon SES]
  SES --> MX[Gmail, Outlook...]
  SES -->|sự kiện| SNS[SNS] --> SQS[SQS] --> W
  W -->|webhook có chữ ký| K
  MX -->|mở, bấm link| T[apps/tracking] --> PG
```

## Đường đi của một email

1. API xác thực key, kiểm tra tốc độ, quyền, dữ liệu, tên miền và hạn mức.
2. Trong **một transaction**: ghi `idempotency_keys`, `emails`, `email_recipients`, `usage_counters` và một dòng `outbox`. Trả `{ "id": "..." }`.
3. Bộ chuyển outbox đọc dòng mới và đẩy vào BullMQ. Nhờ outbox, Redis sập lúc này cũng không mất email.
4. Worker chuyển trạng thái `queued → sending` bằng một câu `UPDATE` có điều kiện. Không cập nhật được dòng nào thì dừng, vì worker khác đã nhận.
5. Worker loại người nhận nằm trong danh sách chặn, chèn tracking, dựng MIME và gọi SES kèm `email_id` làm tag.
6. SES nhận: lưu mã của SES, chuyển sang `sent`.
7. SES báo kết quả qua SNS → SQS. Worker ghi `email_events`, cập nhật trạng thái, thêm danh sách chặn nếu cần, tạo webhook.

### Trường hợp không chắc đã gửi

Nếu worker chết sau khi SES nhận nhưng trước khi lưu kết quả, email kẹt ở `sending`. SES không có khóa chống trùng, nên **không thể bảo đảm gửi đúng một lần tuyệt đối**. Cách xử lý:

- Tag `email_id` giúp ghép sự kiện SES về đúng email, kể cả khi chưa lưu mã SES.
- Email kẹt ở `sending` quá 15 phút mà không có sự kiện nào thì chuyển `failed` với lý do `unknown_outcome` và cảnh báo người vận hành. Không tự gửi lại, vì gửi trùng hóa đơn hay OTP tệ hơn báo lỗi.
- Chỉ tự gửi lại khi SES trả lỗi rõ ràng là chưa nhận (bị giới hạn tốc độ, lỗi 5xx có phản hồi). Hết giờ kết nối được coi là không chắc.

## Trạng thái email

```mermaid
stateDiagram-v2
  [*] --> queued
  [*] --> scheduled
  scheduled --> queued: đến giờ
  scheduled --> canceled: khách hủy
  queued --> sending
  sending --> sent
  sending --> failed
  queued --> suppressed: mọi người nhận bị chặn
  sent --> delivery_delayed
  sent --> delivered
  delivery_delayed --> delivered
  sent --> bounced
  delivery_delayed --> bounced
  delivered --> opened
  opened --> clicked
  delivered --> complained
  opened --> complained
  clicked --> complained
```

Tên trạng thái trùng với trường `last_event` của Resend, trừ `sending` là trạng thái nội bộ; API trả nó thành `queued`.

Sự kiện có thể đến sai thứ tự hoặc lặp lại. Mỗi trạng thái có một thứ hạng; chỉ cập nhật khi hạng mới cao hơn:

`queued 0 · sending 1 · sent 2 · delivery_delayed 3 · delivered 4 · opened 5 · clicked 6 · bounced 7 · complained 8`

Email có nhiều người nhận thì trạng thái thật nằm ở `email_recipients`; `emails.last_event` là hạng cao nhất trong số đó.

## Hàng đợi

| Hàng đợi | Việc | Thử lại |
|---|---|---|
| `email.transactional` | Email giao dịch, ưu tiên cao | 5 lần, chờ tăng dần + ngẫu nhiên |
| `email.broadcast` | Email marketing, tốc độ riêng | như trên |
| `broadcast.expand` | Chia broadcast thành từng email | theo lô, có con trỏ để chạy tiếp |
| `webhook.deliver` | Gửi webhook | xem [06](06-webhook.md) |
| `domain.verify` | Kiểm tra DNS | thưa dần tới 72 giờ |
| `contact.import` | Nhập CSV | theo lô |

Tách hai hàng email để một bản tin 100.000 người không làm chậm mã OTP. Tổng tốc độ gửi phải thấp hơn giới hạn SES cấp cho tài khoản, điều khiển bằng token bucket trong Redis.

**Lên lịch:** không giữ job hẹn giờ dài trong Redis. Mỗi 10 giây, worker lấy các email có `scheduled_at <= now()` bằng `FOR UPDATE SKIP LOCKED`.

## Triển khai

| Phần | Ban đầu | Khi lớn |
|---|---|---|
| API, worker, tracking | Container, 2 bản mỗi loại | Tự co giãn theo độ dài hàng đợi |
| Dashboard | Vercel hoặc container | như cũ |
| PostgreSQL | Dịch vụ quản lý, có khôi phục theo thời điểm | Bản đọc, phân mảnh `emails` theo tháng |
| Redis | Dịch vụ quản lý, `noeviction` | Cụm riêng cho hàng đợi |
| Vùng AWS | `ap-southeast-1` (Singapore) | Thêm vùng cho khách chọn |

Resend cho chọn 4 vùng: `us-east-1`, `eu-west-1`, `sa-east-1`, `ap-northeast-1`. Không có Singapore, và [dữ liệu tài khoản luôn lưu ở Mỹ](https://resend.com/docs/dashboard/domains/regions.md) dù chọn vùng nào. Đây có thể là lợi thế về độ trễ và nơi lưu dữ liệu cho khách Việt Nam. Hãy đo thực tế trước khi quảng cáo.

## Giám sát

Cảnh báo ngay khi: job chờ lâu nhất trong hàng giao dịch > 60 giây; có email kẹt ở `sending`; SQS chết có tin; tỷ lệ bounce > 2% hoặc khiếu nại > 0,05%; lỗi API 5xx > 1%.
