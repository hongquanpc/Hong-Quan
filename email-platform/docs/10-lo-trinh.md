# 10. Lộ trình

Mỗi giai đoạn kết thúc bằng một bài nghiệm thu chạy thật. Chưa qua thì chưa sang giai đoạn sau.

## Giai đoạn 0: Nền móng

- [ ] Chọn tên, mua tên miền, tạo tài khoản AWS, **nộp đơn ra khỏi SES sandbox** (mô tả rõ cách xử lý bounce, khiếu nại và chống spam)
- [ ] Dựng monorepo theo `CLAUDE.md`; `docker compose` có Postgres, Redis, LocalStack hoặc bản giả của S3/SQS
- [ ] Migration từ `03-database.md`; dữ liệu mẫu có hai team để test chéo
- [ ] CI: typecheck, lint, test, build
- [ ] Hạ tầng bằng code (Terraform hoặc tương đương) cho môi trường thử nghiệm
- [ ] `EmailProvider` bản giả và bản SES

**Nghiệm thu:** `pnpm dev` chạy toàn bộ trên máy mới theo đúng README; worker gửi được email tới `success@simulator.amazonses.com`.

## Giai đoạn 1: MVP

- [ ] Đăng ký, đăng nhập, tạo team
- [ ] API key: tạo, xem, thu hồi, phân quyền
- [ ] Tên miền: thêm, hiện DNS, tự kiểm tra
- [ ] `POST /emails` với `html`, `text`, `cc`, `bcc`, `reply_to`, `headers`, `tags`, đính kèm `content`
- [ ] Chống gửi trùng, giới hạn tốc độ, hạn mức
- [ ] Outbox, worker, xử lý email kẹt
- [ ] Nhận sự kiện SES, cập nhật trạng thái, danh sách chặn
- [ ] Dashboard: Bắt đầu, Emails, Tên miền, API key
- [ ] Giới hạn team mới, tự dừng team, trang quản trị tối thiểu
- [ ] SDK Node, tài liệu bắt đầu nhanh

**Nghiệm thu:**

1. Một người ngoài dự án gửi được email từ tên miền của họ tới Gmail, chỉ dựa vào tài liệu. Gmail báo SPF, DKIM, DMARC đều `PASS`.
2. Gửi tới `bounce@simulator.amazonses.com`: email thành `bounced`, địa chỉ vào danh sách chặn, lần gửi sau không gọi SES.
3. 50 request song song cùng `Idempotency-Key` chỉ tạo một email.
4. Tắt Redis khi đang gửi 1.000 email rồi bật lại: không mất, không trùng.
5. Team A gọi mọi endpoint bằng id của team B đều nhận 404.

## Giai đoạn 2: Dùng được thật

- [ ] Webhook: ký, thử lại, xem lần giao, phát lại, xoay secret
- [ ] Gửi lô, lên lịch, đổi lịch, hủy
- [ ] Đính kèm qua URL (chống SSRF), ảnh nhúng `content_id`
- [ ] Theo dõi mở và click, tên miền tracking riêng
- [ ] Log API, trang số liệu
- [ ] Thành viên, vai trò, nhật ký thao tác
- [ ] Gói cước, thanh toán, cảnh báo hạn mức
- [ ] Trang trạng thái, sao lưu, **thử khôi phục thật**

**Nghiệm thu:** webhook tới endpoint lỗi được thử đúng lịch; URL trỏ `169.254.169.254` và tên miền trỏ `127.0.0.1` đều bị chặn; email lên lịch đi trong vòng 30 giây so với giờ hẹn; khôi phục database từ bản sao lưu thành công.

## Giai đoạn 3: Marketing

Chỉ làm khi đã có khách trả tiền ở Giai đoạn 2 và họ yêu cầu.

- [ ] Liên hệ, thuộc tính, segment, topic, nhập CSV
- [ ] Template: nháp, xuất bản, biến
- [ ] Broadcast: soạn, gửi thử, lên lịch, hủy, tự tạm dừng
- [ ] Trang hủy đăng ký, hủy một cú bấm

**Nghiệm thu:** gửi 10.000 email bằng provider giả, tắt worker giữa chừng, bật lại, mỗi người nhận đúng một email; người hủy khi broadcast đang chạy không nhận nếu email chưa gửi; OTP gửi cùng lúc vẫn có p95 < 5 giây; nút hủy của Gmail hoạt động.

## Giai đoạn 4: Mở rộng

Chọn theo yêu cầu của khách, không làm tất cả: nhận email, automation, cổng SMTP, SDK Python/PHP/Go, máy chủ MCP, CLI, thêm vùng, IP riêng.

## Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| AWS từ chối hoặc chậm duyệt SES | Nộp ở Giai đoạn 0; `EmailProvider` cho phép đổi nhà cung cấp |
| Spammer làm hỏng uy tín chung | Các lớp chặn ở [08](08-bao-mat.md) có từ Giai đoạn 1, không để sau |
| Gửi trùng email | Idempotency, outbox, không tự gửi lại khi không chắc |
| Không ai cần thêm một Resend | Hỏi 10 khách tiềm năng trước Giai đoạn 1 và tìm 3 người dùng thử |
| Tốn công hỗ trợ DNS | Kiểm tra từng bản ghi, báo lỗi cụ thể |
