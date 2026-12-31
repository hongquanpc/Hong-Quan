# 05. Gửi email và vào được hộp thư

## Xác minh tên miền

Khách thêm bản ghi DNS để chứng minh họ sở hữu tên miền và cho phép ta gửi thay. Ví dụ với `shop.vn`, vùng Singapore:

| Mục đích | Loại | Tên | Giá trị |
|---|---|---|---|
| DKIM (chữ ký) | TXT | `ep._domainkey.shop.vn` | `p=<khóa công khai>` |
| Return-Path | MX, ưu tiên 10 | `send.shop.vn` | `feedback-smtp.ap-southeast-1.amazonses.com` |
| SPF | TXT | `send.shop.vn` | `v=spf1 include:amazonses.com ~all` |
| DMARC (khuyến nghị) | TXT | `_dmarc.shop.vn` | `v=DMARC1; p=none; rua=mailto:dmarc@shop.vn` |
| Tracking (tùy chọn) | CNAME | `links.shop.vn` | tên miền tracking của ta |

Quy trình:

1. Tạo cặp khóa RSA 2048 cho tên miền. Đăng ký với SES dạng BYODKIM, đặt `send.shop.vn` làm MAIL FROM. Khóa riêng giao cho SES rồi xóa, chỉ giữ khóa công khai.
2. Dashboard hiện bản ghi kèm nút sao chép và cảnh báo nếu nhà cung cấp DNS tự nối thêm tên miền (`send.shop.vn.shop.vn`).
3. Job kiểm tra: 1 phút, 5 phút, 15 phút, rồi mỗi giờ tới 72 giờ. Quá hạn thì `failed`, khách bấm kiểm tra lại được.
4. `verified` khi cả SES và phép tra DNS của ta đều đúng.
5. Kiểm tra lại tên miền đã xác minh mỗi ngày; báo khách khi bản ghi bị mất.

Dùng `send.` cho Return-Path để không đụng SPF và MX sẵn có của tên miền chính.

## Cấu hình SES

- Mỗi team là một [SES tenant](https://docs.aws.amazon.com/ses/latest/dg/tenants.html): khi một team gửi xấu, SES có thể dừng riêng team đó.
- Mỗi vùng có các configuration set, gửi sự kiện `SEND, REJECT, DELIVERY, DELIVERY_DELAY, BOUNCE, COMPLAINT, RENDERING_FAILURE` về SNS → SQS (có hàng đợi chết).
- TLS bắt buộc hay không là thuộc tính của configuration set, nên cần hai bộ: `opportunistic` và `enforced`.
- Mở và click do ta tự theo dõi, không dùng tracking của SES.
- SES thay `Message-ID` của ta bằng mã của họ. Lưu mã SES trả về; đừng dựa vào `Message-ID` tự đặt.

```ts
interface EmailProvider {
  send(input: {
    emailId: string; teamRef: string; region: string; mime: Uint8Array;
    envelopeFrom: string; recipients: string[]; tls: 'opportunistic' | 'enforced';
  }): Promise<
    | { outcome: 'accepted'; providerMessageId: string }
    | { outcome: 'rejected'; retryable: boolean; reason: string }
    | { outcome: 'unknown'; reason: string }
  >;
}
```

## Xử lý kết quả

| Sự kiện SES | Ta làm |
|---|---|
| Delivery | `delivered` |
| DeliveryDelay | `delivery_delayed`, SES tự thử tiếp |
| Bounce `Permanent` | `bounced`, thêm vào danh sách chặn |
| Bounce `Transient`, `Undetermined` | `bounced`, không chặn. 3 lần trong 30 ngày thì chặn |
| Complaint | `complained`, chặn, đặt `contacts.unsubscribed = true` |
| Reject | `failed` (SES phát hiện mã độc) |

Danh sách chặn áp dụng cho **mọi** loại email của team. Khách gỡ được địa chỉ bounce hoặc thủ công. Địa chỉ từ khiếu nại cần xác nhận thêm.

## Ngưỡng an toàn

| Nơi | Bounce | Khiếu nại |
|---|---|---|
| [AWS SES](https://docs.aws.amazon.com/ses/latest/dg/reputationdashboardmessages.html) | ≥ 5% bị xem xét | ≥ 0,1% bị xem xét, ≥ 0,5% có thể bị dừng |
| Resend yêu cầu khách | < 4% | < 0,08% |
| Ta: cảnh báo team | ≥ 2% | ≥ 0,05% |
| Ta: tự dừng team | ≥ 4% | ≥ 0,08% |

Tính trên 7 ngày gần nhất. Với khiếu nại, một lượt trong 1.000 email đã là 0,1%, nên chỉ tự dừng khi có ít nhất 3 lượt; mẫu nhỏ hơn thì chuyển người xem.

**Gmail thường không gửi báo cáo khiếu nại về cho bên gửi**, nên tỷ lệ ta đo được thấp hơn thực tế. Hướng dẫn khách đăng ký Google Postmaster Tools để xem tỷ lệ spam ở Gmail.

## Yêu cầu của Gmail, Yahoo, Outlook

Áp dụng cho bên gửi khoảng 5.000 email/ngày trở lên, nhưng ta áp cho mọi khách:

- Có SPF, DKIM và DMARC (tối thiểu `p=none`), khớp với tên miền ở `From`.
- Email marketing hủy đăng ký được bằng một cú bấm.
- Tỷ lệ báo spam dưới 0,3%, nên giữ dưới 0,1%.

## Hủy đăng ký

Mỗi email broadcast có riêng một người nhận và hai header:

```
List-Unsubscribe: <https://links.shop.vn/u/{token}>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

- `POST /u/{token}` hủy ngay, không cần đăng nhập. `GET` chỉ mở trang quản lý; **không được** hủy khi `GET`, vì phần mềm quét link sẽ hủy nhầm.
- Token được ký HMAC, chứa `contact_id` và `topic_id`, không hết hạn.
- Trang quản lý hiện các chủ đề `public` và nút hủy tất cả.
- Email phải chứa `{{{unsubscribe_url}}}`; thiếu thì tự chèn chân trang.
- Kiểm tra trạng thái đăng ký ngay trước khi gửi từng email, không chỉ lúc tạo broadcast.

## Theo dõi mở và click

Mặc định **tắt**, khách bật theo tên miền.

- **Mở:** ảnh 1×1 tại `/o/{token}`. Số này chỉ để tham khảo: Apple Mail tải ảnh trước, nhiều người chặn ảnh.
- **Click:** thay `href` bằng `/c/{token}`. Link đích tra từ database theo token đã ký, không nhận từ query, để tránh bị lợi dụng chuyển hướng. Bỏ qua `mailto:`, `tel:` và link hủy đăng ký.
- Tên miền tracking của khách cần chứng chỉ TLS tự động (ví dụ Caddy on-demand TLS). Chỉ cấp cho tên miền có trong database.
- Khuyên khách không bật cho email OTP và đặt lại mật khẩu.

## Broadcast

1. Khi gửi: kiểm tra nội dung, tên miền, hạn mức, rồi chuyển sang `sending`.
2. `broadcast.expand` đọc liên hệ trong segment theo lô 1.000, sắp theo `contact_id`, lưu con trỏ sau mỗi lô.
3. Bỏ qua người đã hủy, đã từ chối topic, hoặc nằm trong danh sách chặn.
4. Tạo một email riêng cho mỗi người. Ràng buộc `UNIQUE (broadcast_id, contact_id)` chặn trùng.
5. Sau 1.000 email đầu, nếu bounce ≥ 4% thì chuyển `paused` và báo khách.

Biến cá nhân hóa: `{{{contact.first_name|bạn}}}`. Phải escape HTML giá trị do người dùng cung cấp.

## Làm nóng tên miền

Tên miền mới không nên gửi ồ ạt. Giới hạn đề xuất cho team mới: 200 email/ngày đầu, tăng gấp đôi mỗi ngày khi các tỷ lệ vẫn trong ngưỡng.

## Kiểm thử

SES có hộp thư mô phỏng, không ảnh hưởng uy tín: `success@`, `bounce@`, `complaint@`, `suppressionlist@` tại `simulator.amazonses.com`. Cho khách địa chỉ thử tương tự trên tên miền của ta.
