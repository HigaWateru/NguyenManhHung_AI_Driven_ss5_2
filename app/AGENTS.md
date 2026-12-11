# Quy ước dự án

## 1. Dữ liệu & hủy lịch (Soft delete)
- Bảng `bookings` trong `server/db.js` phải có cột `cancelled_at TEXT` (mặc định `NULL`). Nếu tệp `server/data.db` đã tồn tại từ trước và chưa có cột `cancelled_at`, tự động bổ sung khi khởi động bằng `PRAGMA table_info(bookings)` và `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT`.
- Hủy lịch **không được xóa dòng** khỏi bảng `bookings` (cấm `DELETE FROM bookings`). Khi hủy, chỉ cập nhật `cancelled_at = new Date().toISOString()` cho bản ghi khớp `id` và đang có `cancelled_at IS NULL`.

## 2. API hủy lịch
- Endpoint hủy lịch là `PATCH /api/bookings/:id/cancel` (xóa bỏ/không dùng `DELETE /api/bookings/:id`).
- Trả về `200` với `{ "ok": true }` khi cập nhật thành công; trả về `404` với `{ "error": "Không tìm thấy" }` nếu `id` không tồn tại hoặc lịch đã được hủy trước đó (`changes === 0`).
- Frontend (`src/MyBookings.jsx`) phải gọi `PATCH /api/bookings/${id}/cancel` khi người dùng bấm `"Chắc chắn hủy"`.

## 3. Danh sách lịch & đặt lại khung giờ đã hủy
- `GET /api/bookings` (cả khi có và không có query `?owner=...`) chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`), sắp xếp theo `ORDER BY b.date ASC, b.start_time ASC`.
- `POST /api/bookings` khi kiểm tra trùng phòng và khung giờ chỉ xét các lịch chưa hủy (`AND cancelled_at IS NULL`), để khung giờ của lịch đã hủy có thể đặt lại thành công (`201`).
- Lỗi dữ liệu đầu vào không hợp lệ trả `400`, trùng lịch trả `409`, tạo mới thành công trả `201`.

## 4. Giao diện
- Danh sách lịch trong `"Lịch của tôi"` hiển thị bằng thẻ (`.booking-list` / `.booking-card`), không dùng bảng; ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Màu chính `#b3121b`, nút bo góc `8px`; hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng hộp thoại `confirm()`); khi không có lịch nào thì hiện lời nhắn và nút `"Đặt phòng"`.

## 5. Tiêu chí kiểm chứng
- Chạy `npm run build` không lỗi.
- Hủy 1 lịch rồi chạy `npm run show:bookings`: dòng bị hủy vẫn còn trong bảng `bookings` và có giá trị thời điểm ISO trong cột `cancelled_at`.
- Tải lại `"Lịch của tôi"`: lịch đã hủy không xuất hiện trong danh sách.
- Đặt lại đúng phòng, ngày, khung giờ vừa hủy: đặt thành công (`201` / `"Đã đặt phòng"`) và lịch mới hiển thị trong `"Lịch của tôi"`.
