# Bản bàn giao công việc

## Trạng thái hiện tại
- Chức năng đổi giờ (`PATCH /api/bookings/:id/reschedule` và form sửa trên màn `"Lịch của tôi"`) đã hoàn thiện phần giao diện và lưu xuống SQLite.

## Bước tiếp theo
- Kiểm thử tình huống đổi giờ sang khung giờ bị trùng với một lịch chưa hủy khác trong cùng phòng (xác nhận API trả mã `409` và giao diện hiển thị lỗi trên thẻ mà không ghi đè dữ liệu).
