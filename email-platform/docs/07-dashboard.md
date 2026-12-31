# 07. Dashboard

Danh sách màn hình được thiết kế theo các tài nguyên API ở file 04. Đây là thiết kế riêng, không phải bản chép giao diện Resend.

## Menu

```
Emails        /emails
Broadcasts    /broadcasts        (GĐ 3)
Templates     /templates         (GĐ 3)
Danh bạ       /contacts          (GĐ 3: liên hệ, segment, topic, thuộc tính)
Số liệu       /metrics           (GĐ 2)
Tên miền      /domains
Log           /logs              (GĐ 2)
API key       /api-keys
Webhook       /webhooks          (GĐ 2)
Cài đặt       /settings          (team, thành viên, sử dụng, thanh toán, danh sách chặn)
```

## Màn hình

| Màn hình | Nội dung | Trạng thái trống |
|---|---|---|
| Bắt đầu | 3 bước: tạo key, gửi email thử, thêm tên miền. Có code sẵn key | - |
| Emails | Bảng: người nhận, tiêu đề, trạng thái, thời gian. Lọc theo trạng thái, ngày, key; tìm theo địa chỉ | Đoạn code gửi email đầu tiên |
| Chi tiết email | Dòng thời gian sự kiện; tab Xem trước, Văn bản, HTML; lý do bounce bằng lời dễ hiểu | - |
| Tên miền | Trạng thái, vùng. Chi tiết: bảng DNS có nút sao chép, trạng thái **từng bản ghi**, nút kiểm tra lại | Nút thêm tên miền |
| API key | Tên, vài ký tự đầu, quyền, lần dùng cuối. Key hiện một lần | Nút tạo key |
| Số liệu | Số gửi; tỷ lệ giao, bounce, khiếu nại kèm ngưỡng an toàn | "Chưa có email trong khoảng này" |
| Log | Phương thức, đường dẫn, mã trả về. Chi tiết: request và response | - |
| Webhook | Danh sách, sự kiện, từng lần giao, nút phát lại | Nút thêm endpoint |
| Broadcast | Trình soạn, chọn segment, gửi thử, lên lịch; sau khi gửi hiện kết quả | Nút tạo |
| Template | Trình soạn, biến, nháp và xuất bản | Vài mẫu có sẵn |

Trình soạn thảo: đánh giá [React Email Editor](https://react.email/docs/editor) trước khi tự viết.

## Nguyên tắc

- **Lỗi phải chỉ cách sửa.** Không viết "DNS không hợp lệ", mà viết "Bản ghi TXT `send.shop.vn` đang là X, cần là Y".
- Mỗi trang có đường dẫn riêng và bộ lọc nằm trong URL, để gửi link cho đồng nghiệp.
- Hành động không hoàn tác được (xóa tên miền, gửi broadcast) phải xác nhận và nói rõ hậu quả, ví dụ "Gửi tới 12.430 người".
- HTML email hiển thị trong `iframe` có `sandbox`, không cho chạy script, tải từ tên miền khác với dashboard.
- Chế độ sáng và tối; dùng được bằng bàn phím; trạng thái có cả chữ lẫn màu.
- Giao diện tiếng Việt và tiếng Anh ngay từ đầu; chữ nằm trong file ngôn ngữ.

## Quyền

| Việc | owner | admin | member |
|---|---|---|---|
| Xem email, số liệu | ✓ | ✓ | ✓ |
| Tạo template, broadcast nháp | ✓ | ✓ | ✓ |
| Gửi broadcast; quản lý tên miền, key, webhook | ✓ | ✓ | |
| Mời, xóa thành viên | ✓ | ✓ | |
| Thanh toán, xóa team | ✓ | | |
