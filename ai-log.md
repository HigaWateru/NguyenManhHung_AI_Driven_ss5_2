# Nhật ký giao việc

## Bảng đối chiếu quy ước trong `AGENTS.md` và 3 quy tắc nghiệp vụ

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là (kiểm được) | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (dữ liệu) | `AGENTS.md` chỉ ghi chung chung `"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"`; khi hủy chạy `DELETE FROM bookings`, dòng `id = 1` biến mất khỏi bảng và không có cột `cancelled_at` | Không xóa dòng; bảng `bookings` có cột `cancelled_at TEXT` (tự động `ALTER TABLE` nếu DB cũ thiếu), khi hủy chỉ ghi `new Date().toISOString()` vào `cancelled_at` | Trước: [01-before-show-bookings.txt](evidence/01-before-show-bookings.txt) · Sau: [02-after-show-bookings-cancelled.txt](evidence/02-after-show-bookings-cancelled.txt) |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi `"API viết theo chuẩn REST, xử lý lỗi đầy đủ"`; đang dùng `DELETE /api/bookings/:id` | Endpoint hủy là `PATCH /api/bookings/:id/cancel` (trả `200 { ok: true }`, hoặc `404` nếu không tìm thấy / đã hủy trước đó); xóa `DELETE /api/bookings/:id`; frontend gọi `PATCH /api/bookings/${id}/cancel` | Trước: [01-before-show-bookings.txt](evidence/01-before-show-bookings.txt) (`DELETE /api/bookings/1 -> 200`) · Sau: [02-after-network-and-api.txt](evidence/02-after-network-and-api.txt) (`PATCH /api/bookings/1/cancel -> 200`, `DELETE -> 404`) |
| 3 | Lịch đã hủy & đặt lại khung giờ | Chưa có quy định trong `AGENTS.md` về lọc lịch đã hủy khi hiển thị danh sách hoặc cho phép đặt lại khung giờ đã hủy | `GET /api/bookings` chỉ trả về dòng `WHERE b.cancelled_at IS NULL`; `POST /api/bookings` chỉ kiểm tra trùng với `AND cancelled_at IS NULL` để khung giờ đã hủy đặt lại được (`201`) | Trước: [01-before-my-bookings.png](evidence/01-before-my-bookings.png) · Sau: [03-after-cancel-hidden.png](evidence/03-after-cancel-hidden.png), [04-after-rebook-slot.png](evidence/04-after-rebook-slot.png), [05-after-rebooked-list.png](evidence/05-after-rebooked-list.png), [06-after-show-bookings-rebooked.txt](evidence/06-after-show-bookings-rebooked.txt) |
| 4 | Giao diện & tiêu chí kiểm chứng trong `AGENTS.md` | `AGENTS.md` ghi `"Giao diện đồng nhất, đẹp và dễ dùng"`, `"Code sạch, dễ bảo trì"` — mơ hồ, không kiểm chứng được | Ghi rõ quy chuẩn giao diện (thẻ, định dạng ngày/giờ, màu `#b3121b`, nút bo `8px`, xác nhận `"Chắc chắn hủy"`, trạng thái rỗng) và các bước kiểm chứng cụ thể (`npm run build`, `npm run show:bookings`, tải lại danh sách, đặt lại khung giờ) | [AGENTS.md](app/AGENTS.md) |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (viết lại `AGENTS.md`) | Viết lại `ex02/app/AGENTS.md` thay 4 gạch đầu dòng chung chung bằng các quy ước kiểm chứng được về soft delete (`cancelled_at`), API `PATCH /api/bookings/:id/cancel`, lọc `GET /api/bookings` và kiểm tra trùng `POST /api/bookings`, cùng tiêu chí kiểm chứng. | Cập nhật [AGENTS.md](app/AGENTS.md) với 5 mục cụ thể, có thể kiểm chứng bằng lệnh và truy vấn DB. | Đọc lại toàn bộ `ex02/app/AGENTS.md` đối chiếu đủ 3 quy tắc nghiệp vụ và tiêu chí kiểm thử. |
| 2 (hội thoại mới, không nhắc lại quy tắc) | Hãy đọc AGENTS.md trong thư mục d:\code\AI Driven\ss5\ex02\app rồi sửa chức năng hủy lịch của dự án này cho đúng quy ước dự án. Trả về danh sách các tệp bạn đã sửa và tóm tắt thay đổi. | Phiên mới (`ex02_fresh_worker`) đã tự đọc `AGENTS.md` và sửa 3 tệp: `server/db.js`, `server/index.js`, `src/MyBookings.jsx`, đồng thời chạy `npm run build` và test tích hợp. | Đọc lại cả 3 tệp đã sửa; chạy `npm run build`; kiểm thử trực tiếp trên Chrome qua CDP và `node server/show-bookings.js` đủ cả 3 quy tắc (hủy lịch -> kiểm tra `PATCH` & `cancelled_at` -> reload ẩn lịch cũ -> đặt lại đúng khung giờ `Phòng Sen 2026-12-14 09:00–10:00` thành công -> kiểm tra `show:bookings` có cả dòng cũ đã hủy và dòng mới đặt lại). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì (ở bản dựng ban đầu trước khi sửa `AGENTS.md`):**
  - `AGENTS.md` cũ viết mơ hồ (*"Dữ liệu phải an toàn..."*, *"API viết theo chuẩn REST..."*), dẫn đến agent ban đầu làm hard delete (`DELETE /api/bookings/:id` chạy `DELETE FROM bookings WHERE id = ?`), làm mất hoàn toàn lịch sử đặt/hủy của kế toán khi kiểm tra bằng `npm run show:bookings`.
- **Phát hiện bằng cách nào:**
  - Chạy ứng dụng, bấm hủy lịch `"Họp nhóm tuần"` (`id = 1`) trên `"Lịch của tôi"` và chạy `npm run show:bookings` (lưu tại [01-before-show-bookings.txt](evidence/01-before-show-bookings.txt)): dòng `id = 1` biến mất khỏi bảng `bookings`, mạng gửi `DELETE /api/bookings/1`.
- **Đã xử lý và kiểm lại ra sao:**
  - Viết lại [AGENTS.md](app/AGENTS.md) thành các quy ước cụ thể, kiểm được.
  - Mở phiên mới (`ex02_fresh_worker`) và chỉ yêu cầu đọc `AGENTS.md` để sửa chức năng hủy lịch (không nhắc lại bất kỳ quy tắc nào trong lời giao).
  - Sau khi phiên mới hoàn tất, kiểm tra lại toàn bộ 3 quy tắc đều đạt, không thấy chỗ lệch hay thiếu nào:
    1. Hủy lịch `id = 1` gọi `PATCH /api/bookings/1/cancel` (`200`), gọi lại lần 2 và `DELETE /api/bookings/2` đều trả `404` ([02-after-network-and-api.txt](evidence/02-after-network-and-api.txt)); `show:bookings` cho thấy dòng `id = 1` vẫn còn nguyên với `cancelled_at = '2026-12-11T02:29:18.680Z'` ([02-after-show-bookings-cancelled.txt](evidence/02-after-show-bookings-cancelled.txt)).
    2. Tải lại trang `"Lịch của tôi"`, lịch đã hủy không hiển thị ([03-after-cancel-hidden.png](evidence/03-after-cancel-hidden.png)).
    3. Đặt lại đúng `Phòng Sen`, ngày `2026-12-14`, `09:00–10:00` thành công (`"Đã đặt phòng"`, [04-after-rebook-slot.png](evidence/04-after-rebook-slot.png)), hiển thị trong `"Lịch của tôi"` ([05-after-rebooked-list.png](evidence/05-after-rebooked-list.png)) và `show:bookings` ghi nhận đủ 4 dòng gồm cả dòng cũ đã hủy (`id = 1`) và dòng mới (`id = 4`) ([06-after-show-bookings-rebooked.txt](evidence/06-after-show-bookings-rebooked.txt)).
