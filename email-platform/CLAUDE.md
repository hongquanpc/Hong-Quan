# Luật cho AI khi viết code dự án này

Đọc `docs/02-kien-truc.md` và giai đoạn đang làm trong `docs/10-lo-trinh.md` trước khi viết code. Làm từng giai đoạn; không làm trước tính năng của giai đoạn sau.

## Công nghệ

TypeScript (strict), Node LTS, pnpm workspace + Turborepo, Hono + Zod (API), Next.js + Tailwind (dashboard), PostgreSQL + Drizzle, Redis + BullMQ, Amazon SES v2, S3, Vitest, Playwright.

```
apps/api        API công khai + nhận sự kiện SES
apps/worker     gửi email, webhook, broadcast, lịch, dọn dữ liệu
apps/web        dashboard
apps/tracking   pixel mở, chuyển hướng click, hủy đăng ký
packages/db     schema, migration, truy vấn
packages/core   nghiệp vụ dùng chung, không phụ thuộc framework
packages/mailer interface EmailProvider + SES + bản giả để test
packages/sdk    SDK Node
```

## Luật không được phá

1. Mọi truy vấn dữ liệu khách hàng phải lọc theo `team_id`. Mỗi endpoint cần một test chứng minh team A không đọc được dữ liệu team B (trả 404).
2. API không gọi SES trực tiếp. API ghi database, worker gửi.
3. Trước khi gọi SES, worker luôn kiểm tra: tên miền đã xác minh, danh sách chặn, team không bị khóa.
4. Không lưu API key dạng thô. Không ghi log key, secret hay nội dung email.
5. Mọi job và bộ xử lý sự kiện phải an toàn khi chạy hai lần.
6. Mọi URL do khách nhập (webhook, `attachments[].path`) phải đi qua hàm chống SSRF dùng chung.
7. Test không được gửi email thật ra ngoài: dùng provider giả, hoặc hộp thư mô phỏng của SES.
8. API JSON dùng `snake_case`; thời gian là ISO 8601 UTC.
9. Đổi API thì sửa `docs/04-api.md` trong cùng commit; đổi bảng thì sửa `docs/03-database.md`.

Một việc chỉ xong khi typecheck, lint và test đều qua, và tiêu chí nghiệm thu của giai đoạn đã được chạy thử.
