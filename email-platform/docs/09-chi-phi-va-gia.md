# 09. Chi phí và giá

## Giá Resend để tham khảo

Nguồn: [bảng giá chính thức](https://resend.com/docs/knowledge-base/what-is-resend-pricing.md), xem ngày 31/12/2026.

**Email giao dịch**

| Gói | Giá/tháng | Email/tháng | Giới hạn |
|---|---|---|---|
| Free | $0 | 3.000 | 100 email/ngày, 3 tên miền |
| Pro | $20 | 50.000 | Không giới hạn ngày, 10 tên miền |
| Pro | $35 | 100.000 | như trên |
| Scale | $90 | 100.000 | 1.000 tên miền |
| Scale | $350 | 500.000 | như trên |
| Scale | $650 | 1.000.000 | như trên |
| Scale | $1.150 | 2.500.000 | như trên |

Gửi vượt: $0,90/1.000 email, giảm tới $0,46 ở mức cao; mặc định tắt, khách tự bật. Mỗi người nhận `to`, `cc`, `bcc` tính là một email; email nhận vào cũng tính. Mọi gói lưu dữ liệu 30 ngày. IP riêng $30/tháng, chỉ cho gói Scale gửi trên 3.000 email/ngày.

**Marketing:** miễn phí 1.000 liên hệ; Pro từ $40 cho 5.000 liên hệ tới $650 cho 150.000.

## Chi phí gửi của ta

[SES](https://aws.amazon.com/ses/pricing/) lấy $0,10/1.000 email theo kiểu trả lẻ. Từ 21/07/2026, tài khoản mới mặc định ở gói Essentials, được báo là $0,16/1.000; AWS cho chuyển sang trả lẻ. SES tính theo **người nhận**, nên ta cũng đếm hạn mức theo người nhận.

| Email/tháng | SES trả lẻ | SES Essentials | Giá Resend |
|---|---|---|---|
| 50.000 | $5 | $8 | $20 |
| 100.000 | $10 | $16 | $35 |
| 2.500.000 | $250 | $400 | $1.150 |

Phí SES thấp hơn nhiều so với giá bán, nhưng chưa gồm dung lượng đính kèm, SNS/SQS, máy chủ, thanh toán, hỗ trợ và chống spam. Hai khoản cuối thường là công người, tốn hơn phí gửi.

**Hạ tầng cố định ban đầu:** ước lượng thô $100–250/tháng cho Postgres, Redis, container, S3 và giám sát. Hãy tính lại bằng công cụ của nhà cung cấp trước khi chốt giá.

## Bảng giá đề xuất

Chỉ là giả thuyết để hỏi khách, chưa kiểm chứng thị trường. Phí SES tính ở mức $0,16.

| Gói | Giá/tháng | Email | Tên miền | Lưu dữ liệu | Phí SES tối đa (≈ 26.000đ/$) |
|---|---|---|---|---|---|
| Miễn phí | 0đ | 3.000 (100/ngày) | 1 | 30 ngày | ≈ 12.000đ |
| Khởi đầu | 249.000đ | 30.000 | 5 | 30 ngày | ≈ 125.000đ |
| Phát triển | 699.000đ | 100.000 | 20 | 30 ngày | ≈ 416.000đ |
| Doanh nghiệp | Liên hệ | > 500.000 | Tùy | Tùy | - |

Gói miễn phí chỉ có 1 tên miền, ít hơn Resend (3), để hạn chế spammer trong giai đoạn đầu.

Nếu chuyển được sang mức $0,10, phí SES giảm khoảng 37%. Nên xác nhận mức áp dụng trước khi công bố giá.

## Tính tiền

- Tính email khi API nhận; hoàn lại khi `canceled`, `suppressed`, hoặc `failed` do lỗi của ta. Email bounce vẫn tính vì SES vẫn thu.
- Báo khách ở 80% và 100% hạn mức.
- Gói miễn phí hết hạn mức thì dừng (429). Gói trả phí cho gửi vượt có tính tiền, kèm trần do khách đặt.
- Thanh toán: VietQR/chuyển khoản qua cổng trong nước trước, thẻ quốc tế sau.
