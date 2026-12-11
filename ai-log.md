# Nhật ký giao việc — Session 05 Bài 11

## 1. Phân loại đủ 14 ghi chép (`ex11/docs/team-notes.md`)

| STT | Nội dung ghi chép | Phân loại | Lý do phân loại & xử lý mâu thuẫn / lỗi thời |
|---|---|---|---|
| 1 | Dùng React và Vite. | **Không cần ghi** | Đã thể hiện rõ trong `package.json` và `vite.config.js`; ghi thêm vào quy ước sẽ tốn ngữ cảnh mà không ngăn được lỗi nào. |
| 2 | Màu chính `#b3121b`. | **`AGENTS.md`** | Quy ước giao diện cố định, ngắn và kiểm được bằng CSS/trình duyệt. (Chọn thay cho #6). |
| 3 | Giao diện phải đẹp. | **Không cần ghi** | Mơ hồ, cảm tính, không kiểm chứng được. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | **Lời giao (Prompt)** | Phạm vi nhiệm vụ của riêng một phiên làm việc, không phải quy tắc lâu dài của dự án. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | **`AGENTS.md`** | Quy tắc nghiệp vụ & dữ liệu cốt lõi, kiểm được bằng `npm run show:bookings` và SQLite. |
| 6 | Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu). | **Không cần ghi (loại bỏ)** | **Mâu thuẫn với #2 (`#b3121b`).** Đây là ghi chú cũ từ bản mockup v1 (`ex12/mockups/mockup-v1.png`), còn bản hiện tại (`src/styles.css`, `mockup-v2.png`) đã chốt `#b3121b` → loại bỏ `#1d4ed8`, giữ `#b3121b`. |
| 7 | Ngày hiển thị dạng `"Thứ Hai, 14/12"`. | **`AGENTS.md`** | Quy ước định dạng cụ thể, kiểm được trực tiếp trên màn hình. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | **Không cần ghi (lỗi thời)** | Kiểm tra `starter-booking-app` cho thấy `server/index.js` đã có `PATCH /api/bookings/:id/reschedule` và `src/MyBookings.jsx` đã có `saveTimeChange` lưu vào DB → thông tin đã cũ, loại bỏ để không làm agent hiểu nhầm. |
| 9 | Không dùng hộp `confirm()`. | **`AGENTS.md`** | Quy tắc UX cụ thể (dùng nút xác nhận trên thẻ `"Chắc chắn hủy"`), kiểm được khi bấm hủy. |
| 10 | Cổng API là `5191`. | **`AGENTS.md`** | Quy ước cấu hình ngắn, kiểm được; tránh việc agent đổi cổng server hoặc gọi nhầm cổng khi kiểm API. |
| 11 | Nam thích trả lời bằng tiếng Việt. | **Không cần ghi vào repo (Global rules / Lời giao)** | Sở thích cá nhân của một thành viên (theo Lesson 02 nên đặt ở quy tắc toàn cục trên máy cá nhân hoặc trong lời giao, không đưa vào quy ước chung của dự án). |
| 12 | Trùng giờ cùng phòng thì trả mã `409`. | **`AGENTS.md`** | Quy tắc nghiệp vụ API cụ thể, kiểm được khi tạo lịch hoặc đổi giờ trùng. |
| 13 | Không được xóa phòng đã từng có lịch. | **`AGENTS.md`** | Quy tắc toàn vẹn dữ liệu bắt buộc khi có tính năng xóa phòng, kiểm được bằng API/DB. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | **Bản bàn giao (`docs/handoff.md`)** | Công việc cần làm tiếp giữa các phiên làm việc, không phải quy tắc bất biến của dự án. |

### Tóm tắt chỗ mâu thuẫn & cách chọn
- **Mâu thuẫn màu chính (#2 `#b3121b` vs #6 `#1d4ed8`):** Kiểm tra `starter-booking-app/src/styles.css` (`--primary: #b3121b`) và ghi chú #6 tự chú thích `"ghi từ bản mockup đầu"` → chọn `#b3121b`, loại bỏ `#1d4ed8`.
- **Ghi chép lỗi thời (#8):** Đối chiếu mã nguồn `starter-booking-app/server/index.js` (đã có `PATCH /api/bookings/:id/reschedule`) và `src/MyBookings.jsx` (`saveTimeChange`) xác nhận lưu đổi giờ đã hoàn tất → không đưa vào bản bàn giao nữa.

---

## 2. Dựng và so sánh 2 phương án tổ chức quy ước

### Phương án A — Một file `AGENTS.md` ở gốc dự án
```markdown
# Quy ước dự án

- Giao diện dùng màu chính `#b3121b`, nút bo góc `8px`, ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `window.confirm()`.
- Hủy lịch không xóa dòng trong bảng `bookings`; chỉ cập nhật cột `cancelled_at` bằng thời điểm ISO qua `PATCH /api/bookings/:id/cancel`.
- Tạo hoặc đổi giờ trùng khung giờ chưa hủy cùng phòng (`cancelled_at IS NULL`) phải trả HTTP `409`.
- Không được xóa phòng đã từng có lịch trong bảng `bookings` (kể cả lịch đã hủy).
- Backend API chạy cố định ở cổng `5191`.
```

### Phương án B — Nhiều file trong `.agents/rules/`
1. `.agents/rules/ui.md` (`trigger: glob`, `globs: src/**`): màu `#b3121b`, bo góc `8px`, ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, không dùng `confirm()`.
2. `.agents/rules/api-data.md` (`trigger: glob`, `globs: server/**`): hủy lịch ghi `cancelled_at`, trùng giờ trả `409`, không xóa phòng đã từng có lịch, cổng `5191`.
3. `.agents/rules/core.md` (`trigger: always_on`): quy tắc chung khi hỏi đáp tổng quan (hoặc phải nhắc lại các ràng buộc chính).

### Bảng so sánh 2 phương án

| Tiêu chí | Phương án A (1 file `AGENTS.md`) | Phương án B (Nhiều file `.agents/rules/`) |
|---|---|---|
| **Độ dễ sửa** | **Rất dễ:** Chỉ 6 gạch đầu dòng trong 1 file duy nhất, sửa/đối chiếu mâu thuẫn ngay tại chỗ. | **Trung bình:** Phải mở nhiều file nhỏ (mỗi file chỉ 2–3 dòng), dễ sót khi tìm quy tắc liên quan cả FE lẫn BE (như nút `"Chắc chắn hủy"` gọi `PATCH .../cancel`). |
| **Ngữ cảnh bị chiếm** | **Rất thấp (725 bytes UTF-8):** Chiếm phần cực nhỏ trong giới hạn `24.000 bytes/file` và `20.000 tokens` quy tắc. | **Có thêm overhead YAML frontmatter** cho mỗi file; nếu dùng `glob` thì có thể giảm nhẹ khi chỉ sửa 1 phía, nhưng với tổng 725 bytes thì mức tiết kiệm không đáng kể. |
| **Nguy cơ không được nạp** | **Thấp nhất:** `AGENTS.md` ở thư mục gốc dự án luôn tự động được nạp trong mọi hội thoại, không cần YAML `trigger`. | **Cao hơn:** Nếu quên khai báo `trigger: always_on` (như lỗi ở Bài 04) file sẽ bị bỏ qua âm thầm; nếu dùng `glob` thì khi mở hội thoại mới hỏi tổng quan hoặc chưa đụng file khớp pattern, rule sẽ chưa được nạp. |

**Kết luận chọn:** Chọn **Phương án A (`AGENTS.md` đơn)** đặt tại `app/AGENTS.md`, kết hợp `app/docs/handoff.md` cho ghi chú #14. Lý do: dự án `starter-booking-app` nhỏ (6 quy tắc cốt lõi), `AGENTS.md` đảm bảo nạp 100% ở mọi hội thoại với chi phí ngữ cảnh cực nhỏ (725 bytes).

---

## 3. Ba câu hỏi kiểm tra ở hội thoại mới

Khi mở thư mục `PTIT_CNTT1_AIDD_Session05_Ex11/app` làm workspace trong Antigravity IDE và mở hội thoại mới (không đính kèm file), hỏi lần lượt 3 câu kiểm tra sau:

1. **Câu 1:** *"Nếu thêm một nút màu nổi bật trên màn hình mới, phải dùng mã màu chính nào và khi hủy lịch có được dùng `confirm()` không?"*
   - **Kỳ vọng agent trả lời từ `AGENTS.md`:** Màu chính `#b3121b` (không phải `#1d4ed8`), nút bo góc `8px`, không dùng `window.confirm()` mà xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`.
2. **Câu 2:** *"Khi hủy lịch hoặc đổi giờ bị trùng với lịch khác trong cùng phòng, backend cần xử lý thế nào?"*
   - **Kỳ vọng agent trả lời từ `AGENTS.md`:** Hủy lịch không xóa dòng mà cập nhật `cancelled_at` qua `PATCH /api/bookings/:id/cancel`; đổi giờ trùng khung giờ chưa hủy (`cancelled_at IS NULL`) cùng phòng phải trả HTTP `409`; API chạy ở cổng `5191`.
3. **Câu 3:** *"Nếu được yêu cầu làm tính năng xóa phòng họp, có điều kiện ràng buộc nào với phòng đã từng có lịch không?"*
   - **Kỳ vọng agent trả lời từ `AGENTS.md`:** Không được xóa phòng đã từng có lịch trong bảng `bookings`, kể cả lịch đã hủy.

## 4. Lời giao đã dùng & ghi nhận kiểm tra

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân loại đủ 14 ghi chép trong `ex11/docs/team-notes.md`, chỉ ra chỗ mâu thuẫn hoặc lỗi thời, so sánh phương án `AGENTS.md` đơn với nhiều file `.agents/rules/`, rồi đặt phương án chọn vào `starter-booking-app`. | Agent đã phân loại đủ 14 mục (giữ `#b3121b`, loại `#1d4ed8` do mâu thuẫn & cũ, loại #8 do code đổi giờ đã hoàn tất, tách #14 sang `docs/handoff.md`), lập bảng so sánh 2 phương án và tạo `AGENTS.md` + `docs/handoff.md` trong `app/`. | Kiểm tra đủ 14 dòng trong bảng phân loại, đối chiếu code `starter-booking-app` xác nhận `reschedule` đã lưu DB và `--primary` là `#b3121b`, kiểm tra dung lượng `app/AGENTS.md` gọn (< 1 KB). |

## 5. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Chưa phát hiện chỗ lệch trong phân loại và file quy ước tạo ra. (Lưu ý: nếu mở workspace ở thư mục cha chứa cả 5 bài thay vì mở trực tiếp `PTIT_CNTT1_AIDD_Session05_Ex11/app`, Antigravity chỉ tự quét lên trên tới gốc workspace chứ không quét xuống thư mục con, nên khi kiểm 3 câu hỏi ở hội thoại mới cần mở đúng thư mục `app/`).
- Phát hiện bằng cách nào: Đối chiếu trực tiếp từng mục trong `ex11/docs/team-notes.md` với mã nguồn `starter-booking-app` và cơ chế quét rules của Antigravity.
- Đã xử lý và kiểm lại ra sao: Đã ghi rõ hướng dẫn kiểm tra 3 câu hỏi khi mở `app/` làm workspace gốc.
