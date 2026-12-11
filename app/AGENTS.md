# Quy ước dự án

- Giao diện dùng màu chính `#b3121b`, nút bo góc `8px`, ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `window.confirm()`.
- Hủy lịch không xóa dòng trong bảng `bookings`; chỉ cập nhật cột `cancelled_at` bằng thời điểm ISO qua `PATCH /api/bookings/:id/cancel`.
- Tạo hoặc đổi giờ trùng khung giờ chưa hủy cùng phòng (`cancelled_at IS NULL`) phải trả HTTP `409`.
- Không được xóa phòng đã từng có lịch trong bảng `bookings` (kể cả lịch đã hủy).
- Backend API chạy cố định ở cổng `5191`.
