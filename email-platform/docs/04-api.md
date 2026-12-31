# 04. API công khai

Địa chỉ gốc: `https://api.example.com`. Ta giữ đường dẫn và tên trường gần giống Resend để khách chuyển sang ít phải sửa code.

## Quy ước

- **Xác thực:** `Authorization: Bearer ep_...`
- **Phân trang:** `?limit=1..100` cùng `after` **hoặc** `before` (id của phần tử). Trả `{ "object": "list", "has_more": false, "data": [] }`.
- **Chống gửi trùng:** header `Idempotency-Key`, tối đa 256 ký tự, giữ 24 giờ.
- **Tốc độ:** 10 request/giây mỗi team, dùng chung cho mọi key. Trả các header `ratelimit-limit`, `ratelimit-remaining`, `ratelimit-reset`; khi bị chặn thêm `retry-after`. Hạn mức đã dùng nằm ở `x-daily-quota` và `x-monthly-quota`.

### Cách `Idempotency-Key` hoạt động

| Tình huống | Kết quả |
|---|---|
| Key mới | Xử lý bình thường, lưu phản hồi thành công |
| Cùng key, cùng nội dung | Trả lại phản hồi cũ, không gửi lại |
| Cùng key, khác nội dung | `409 invalid_idempotent_request` |
| Cùng key, request đầu chưa xong | `409 concurrent_idempotent_requests` |
| Request đầu thất bại | Không lưu, được thử lại |

## Lỗi

```json
{ "statusCode": 422, "name": "validation_error", "message": "Trường `to` phải là email hợp lệ." }
```

| HTTP | `name` | Khi nào |
|---|---|---|
| 400 | `invalid_idempotency_key` | Key rỗng hoặc quá 256 ký tự |
| 401 | `missing_api_key` | Không có header xác thực |
| 401 | `restricted_api_key` | Key chỉ gửi mà gọi endpoint khác |
| 401 | `invalid_api_key` | Key sai hoặc đã thu hồi |
| 403 | `suspended_api_key` | Team bị khóa |
| 403 | `invalid_from_address` | Tên miền gửi chưa xác minh hoặc key không được dùng |
| 404 | `not_found` | Không tồn tại, hoặc thuộc team khác |
| 409 | `invalid_idempotent_request`, `concurrent_idempotent_requests` | Xem bảng trên |
| 422 | `validation_error`, `invalid_attachment` | Dữ liệu sai |
| 429 | `rate_limit_exceeded` | Quá nhanh |
| 429 | `daily_quota_exceeded`, `monthly_quota_exceeded` | Hết hạn mức |
| 500 | `internal_server_error` | Lỗi của ta |

Bảng này dựa trên [danh sách lỗi của Resend](https://resend.com/docs/api-reference/errors.md), có ba chỗ cố ý làm khác cho rõ hơn: Resend trả `validation_error` khi key sai (400 hoặc 401) và khi tên miền chưa xác minh (403), còn ta dùng tên riêng; dữ liệu sai ta luôn trả 422, còn Resend có lúc trả 400.

## Email

### `POST /emails`

| Trường | Kiểu | Ghi chú |
|---|---|---|
| `from` * | string | `Tên <a@mien.vn>` hoặc `a@mien.vn` |
| `to` * | string \| string[] | Tối đa 50 |
| `subject` * | string | Không bắt buộc nếu template đã có |
| `html`, `text` | string | Cần ít nhất một, hoặc dùng `template`. Thiếu `text` thì tự tạo từ `html` |
| `cc`, `bcc`, `reply_to` | string \| string[] | |
| `template` | `{ id, variables }` | Không dùng chung với `html`/`text` (GĐ 3) |
| `headers` | object | Cấm ghi đè `From`, `To`, `DKIM-Signature`, `Return-Path`...; cấm ký tự xuống dòng |
| `attachments` | object[] | `filename`, `content` (base64) hoặc `path` (URL), `content_type`, `content_id` |
| `tags` | `{ name, value }[]` | Chỉ `A-Z a-z 0-9 _ -`, tối đa 256 ký tự |
| `scheduled_at` | ISO 8601 | Tối đa 30 ngày tới. Resend còn nhận câu như `in 1 hour`; ta chưa làm |
| `topic_id` | uuid | Không gửi nếu người nhận đã từ chối chủ đề (GĐ 3) |

```bash
curl -X POST https://api.example.com/emails \
  -H "Authorization: Bearer $EMAIL_API_KEY" \
  -H "Idempotency-Key: order-123-confirmation" \
  -H "Content-Type: application/json" \
  -d '{"from":"Shop <hello@shop.vn>","to":["khach@example.com"],"subject":"Đơn hàng #123","html":"<p>Cảm ơn bạn!</p>"}'
```

Trả `200 { "id": "0192f0c1-..." }`. Nghĩa là **đã nhận**, chưa phải đã giao. Toàn bộ email sau khi mã hóa tối đa 40 MB.

### Các endpoint email khác

| Endpoint | Việc |
|---|---|
| `POST /emails/batch` | Mảng tối đa 100 email. Một email sai thì từ chối cả lô. Không hỗ trợ `attachments` và `scheduled_at` ở bản đầu |
| `GET /emails` · `GET /emails/{id}` | Danh sách · chi tiết kèm `last_event` |
| `PATCH /emails/{id}` | Đổi `scheduled_at` khi còn `scheduled` |
| `POST /emails/{id}/cancel` | Hủy khi còn `scheduled` |
| `GET /emails/{id}/attachments` | Đính kèm, có `download_url` hết hạn |
| `GET /emails/metrics` | Số liệu theo thời gian và tên miền |

## Tài nguyên khác

| GĐ | Endpoint |
|---|---|
| 1 | `POST, GET /domains` · `GET, PATCH, DELETE /domains/{id}` · `POST /domains/{id}/verify` |
| 1 | `POST, GET /api-keys` · `PATCH, DELETE /api-keys/{id}` |
| 1 | `POST, GET /suppressions` · `GET, DELETE /suppressions/{id hoặc email}` · `POST /suppressions/batch/add` · `POST /suppressions/batch/remove` |
| 2 | `POST, GET /webhooks` · `GET, PATCH, DELETE /webhooks/{id}` · `POST /webhooks/{id}/signing-secret/rotate` |
| 2 | `GET /webhooks/{id}/events` · `GET .../events/{event_id}/attempts` · `POST .../events/{event_id}/replay` |
| 2 | `GET /logs` · `GET /logs/{id}` · `GET /usage` |
| 3 | `POST, GET /templates` · `GET, PATCH, DELETE /templates/{id}` · `POST .../publish` · `POST .../duplicate` |
| 3 | `POST, GET /contacts` · `GET, PATCH, DELETE /contacts/{id hoặc email}` · `POST, GET /contacts/imports` |
| 3 | `POST, GET /segments` · `GET, PATCH, DELETE /segments/{id}` · `POST, DELETE /contacts/{id}/segments/{segment_id}` |
| 3 | `POST, GET /topics` · `GET, PATCH, DELETE /topics/{id}` · `GET, PATCH /contacts/{id}/topics` |
| 3 | `POST, GET /contact-properties` · `GET, PATCH, DELETE /contact-properties/{id}` |
| 3 | `POST, GET /broadcasts` · `GET, PATCH, DELETE /broadcasts/{id}` · `POST .../send` · `POST .../cancel` · `GET .../recipients` · `GET .../clicked-links` |
| 4 | `GET /emails/receiving...` · `/automations...` · `POST /events/send` |

`audiences` là tên cũ của `segments` trong Resend; không làm lại.

### Dữ liệu tạo mới

| Endpoint | Trường |
|---|---|
| `POST /domains` | `name` *, `region`, `custom_return_path` (mặc định `send`), `open_tracking`, `click_tracking`, `tracking_subdomain`, `tls` (`opportunistic`/`enforced`) |
| `POST /api-keys` | `name` *, `permission` (`full_access`/`sending_access`), `domain_id`. Trả `token` **một lần duy nhất** |
| `POST /webhooks` | `endpoint` *, `events` *. Trả `signing_secret` |
| `POST /templates` | `name` *, `html` *, `alias`, `from`, `subject`, `reply_to`, `text`, `variables[{key,type,fallback_value}]` |
| `POST /contacts` | `email` *, `first_name`, `last_name`, `unsubscribed`, `properties`, `segments`, `topics` |
| `POST /topics` | `name` * (≤50), `default_subscription` * (không đổi được sau khi tạo), `description` (≤200), `visibility` |
| `POST /broadcasts` | `from` *, `subject` *, `segment_id` *, `html`, `text`, `name`, `reply_to`, `preview_text`, `topic_id`, `send`, `scheduled_at` |

`*` là bắt buộc.

## SDK Node

SDK trả `{ data, error }` thay vì ném lỗi, giống Resend:

```ts
const { data, error } = await client.emails.send({ from, to, subject, react: <Welcome /> });
```

Trường `react` được SDK chuyển thành HTML bằng `@react-email/render` trước khi gọi API; API không nhận `react`. Schema Zod của API sinh ra file OpenAPI, dùng cho trang tài liệu và các SDK khác.
