# 01. Sản phẩm

## Resend là gì

Resend là nền tảng email dành cho lập trình viên. Thay vì tự dựng máy chủ mail, lập trình viên gọi một API:

```ts
await client.emails.send({
  from: 'Shop <hello@shop.vn>',
  to: 'khach@gmail.com',
  subject: 'Đơn hàng #123',
  html: '<p>Cảm ơn bạn!</p>',
});
```

Có hai loại email, và chúng khác nhau về luật lẫn cách tính tiền:

- **Email giao dịch:** gửi cho một người vì họ vừa làm gì đó, như mã OTP, hóa đơn, đặt lại mật khẩu. Tính theo số email.
- **Email marketing (broadcast):** gửi cho nhiều người trong danh sách. Tính theo số liên hệ và bắt buộc có nút hủy đăng ký.

Giá trị khách trả tiền không nằm ở lệnh gửi, mà ở chỗ email **vào được hộp thư đến** và khi không vào thì **biết lý do**.

## Bản đồ tính năng của Resend

| Nhóm | Resend có | Ta làm ở |
|---|---|---|
| Gửi email | Gửi đơn, gửi lô 100, đính kèm, lên lịch, hủy lịch, tag, chống gửi trùng | GĐ 1–2 |
| Tên miền | Xác minh SPF/DKIM, chọn vùng, TLS, tracking riêng | GĐ 1–2 |
| API key | Toàn quyền hoặc chỉ gửi, giới hạn theo tên miền | GĐ 1 |
| Danh sách chặn | Tự thêm khi bounce/khiếu nại, thêm bớt thủ công | GĐ 1 |
| Webhook | Ký, gửi lại, phát lại, xoay secret | GĐ 2 |
| Log và số liệu | Log từng request, biểu đồ tỷ lệ | GĐ 2 |
| Template | Nháp/xuất bản, biến, nhân bản | GĐ 3 |
| Danh bạ | Liên hệ, thuộc tính, nhóm (segment), chủ đề (topic), nhập CSV | GĐ 3 |
| Broadcast | Soạn, lên lịch, hủy, xem người nhận và link được bấm | GĐ 3 |
| Nhận email | Nhận, đọc, tải đính kèm | GĐ 4 |
| Automation | Chuỗi bước: chờ, điều kiện, gửi, cập nhật liên hệ | GĐ 4 |
| SMTP, MCP, CLI, SDK ngôn ngữ khác | Có | GĐ 4 |
| Inbox và agent, kiểm tra bảo mật, OAuth, Forge | Có | Không làm |

Resend cũng sở hữu [React Email](https://github.com/resend/react-email), thư viện mã nguồn mở (MIT) để viết email bằng React. Ta **dùng lại** nó, không viết bản khác.

## Người dùng và nhu cầu

| Ai | Cần gì |
|---|---|
| Lập trình viên | Gửi được email đầu tiên trong 5 phút; lỗi đọc là hiểu |
| Chủ SaaS nhỏ | Giá dễ đoán; biết khách có nhận được email không |
| Người làm marketing | Soạn và gửi bản tin không cần lập trình |
| Người vận hành (ta) | Phát hiện và khóa spammer trước khi AWS khóa ta |

## Điểm khác biệt đề xuất

Chỉ sao chép Resend thì không có lý do để khách chuyển sang. Các hướng nên kiểm chứng bằng cách hỏi 10 khách tiềm năng trước khi làm Giai đoạn 3:

- Giao diện, tài liệu và hỗ trợ tiếng Việt; hướng dẫn DNS cho nhà cung cấp tên miền trong nước.
- Thanh toán VND, chuyển khoản/VietQR, xuất hóa đơn VAT.
- Mẫu có sẵn cho thương mại điện tử Việt Nam.

## MVP (hết Giai đoạn 1)

Một người lạ có thể đăng ký, xác minh tên miền, tạo API key, gửi email và thấy trạng thái "đã giao" hoặc "bị trả lại" mà không cần ta hỗ trợ.

## Chỉ số theo dõi

| Chỉ số | Mục tiêu ban đầu (đề xuất) |
|---|---|
| Thời gian từ đăng ký tới email đầu tiên | trung vị < 10 phút |
| Từ lúc API nhận tới lúc SES nhận | p95 < 5 giây |
| Tỷ lệ bounce toàn hệ thống | < 2% |
| Tỷ lệ khiếu nại toàn hệ thống | < 0,05% |
| API hoạt động | 99,9% mỗi tháng |
