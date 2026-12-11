# Tài liệu bàn giao (`handoff.md`) — Các việc còn lại từ hội thoại của Nam

## 1. Bối cảnh & Mốc bàn giao

- **Dự án:** `starter-booking-app` (React + Vite ở cổng `5190`, Node HTTP + SQLite ở cổng `5191`).
- **Quy ước bắt buộc:** Đọc [../../AGENTS.md](../../AGENTS.md) trước khi sửa mã nguồn (tiếng Việt 100%, màu nhấn `#b3121b`, không dùng `alert/confirm/prompt`, không xóa cứng `bookings`, không xóa `server/data.db`).
- **Mốc công việc ưu tiên trước (`Việc 3`):** Đổi tiêu đề `<h1>` màn `Đặt phòng` (`TITLES.book` trong `src/main.jsx`) thành `"Đặt phòng mới"` theo lời giao trong [../phan-tich-va-loi-giao.md](../phan-tich-va-loi-giao.md).
- **Lưu ý phạm vi hiện tại:** Theo yêu cầu của bài tập, chưa chỉnh sửa các tệp ngoài thư mục `ex10/`. Khi tiếp nhận làm tiếp từng việc bên dưới, mở **một hội thoại mới riêng cho mỗi việc**, hoàn thành và commit riêng rồi mới chuyển sang việc tiếp theo.

---

## 2. Việc còn lại 1: Ô tìm theo nội dung ở màn `Lịch của tôi`

### Tệp liên quan
- `src/MyBookings.jsx` (hiện đang gọi `GET /api/bookings?owner=Nam` và hiển thị danh sách `bookings`)
- `src/styles.css` (dùng lại biến `--border`, `--primary: #b3121b`, kiểu `input` có sẵn)

### Yêu cầu đã chốt
1. Thêm ô nhập tìm kiếm theo **nội dung** cuộc họp (`booking.title`) ở phía trên danh sách lịch trong `src/MyBookings.jsx`.
2. **Lọc ngay khi gõ** (`onChange`), **không phân biệt chữ hoa chữ thường** (so sánh `toLowerCase()`, nên `trim()` khoảng trắng đầu/cuối từ khóa).
3. Phân biệt rõ 2 trường hợp không có thẻ lịch hiển thị:
   - Tài khoản chưa có lịch nào (`bookings.length === 0`): giữ nguyên trạng thái trống cũ `"Bạn chưa có lịch đặt phòng nào."` kèm nút `"Đặt phòng"`.
   - Đã có lịch nhưng từ khóa không khớp lịch nào: hiển thị đúng câu **`"Không tìm thấy lịch phù hợp"`** (kèm nút xóa nhanh bộ lọc nếu cần, không xóa các thao tác `Đổi giờ` / `Hủy lịch`).

### Tiêu chí kiểm tra trước khi commit
- Gõ `"demo"` hoặc `"DEMO"` -> lọc ra `"Demo cho khách"`.
- Gõ `"xyz"` -> hiển thị `"Không tìm thấy lịch phù hợp"`.
- Xóa ô tìm -> toàn bộ lịch đang hoạt động hiện lại theo thứ tự tăng dần ngày & giờ; `Đổi giờ` và `Hủy lịch` vẫn chạy bình thường.
- Chụp ảnh minh chứng và commit riêng: `git commit -m "Them o tim theo noi dung o man Lich cua toi"`.

---

## 3. Việc còn lại 2: Hiện số lịch mỗi phòng theo ngày chọn được ở màn `Phòng họp`

### Tệp liên quan
- `server/index.js` (`GET /api/rooms` hiện tại đang trả `SELECT * FROM rooms`)
- `src/Rooms.jsx` (hiện tại gọi `/api/rooms` và hiển thị `name`, `capacity`)
- `src/styles.css`

### Yêu cầu đã chốt
1. **Backend (`server/index.js`):**
   - Hỗ trợ lấy số lịch theo ngày truyền qua query (ví dụ `GET /api/rooms?date=2026-12-14`, hoặc trả mặc định theo ngày nếu cần, nhưng giữ tương thích ngược khi `BookingForm.jsx` / `DailySchedule.jsx` gọi `GET /api/rooms` không tham số).
   - **Chỉ đếm lịch chưa hủy (`b.cancelled_at IS NULL`)** cho đúng `b.date = ?`.
2. **Frontend (`src/Rooms.jsx`):**
   - Thêm bộ chọn ngày (`<input type="date">`), **giá trị mặc định là `2026-12-14`** (`14/12/2026`).
   - Mỗi thẻ phòng hiển thị số lịch trong ngày đang chọn (ví dụ `"Số lịch trong ngày: 1"` hoặc `"Số lịch trong ngày: 0"`).
   - Đổi ngày trên giao diện -> tự tải lại và cập nhật đúng số lịch của từng phòng; có đủ 3 trạng thái đang tải / báo lỗi tiếng Việt / danh sách trống.

### Tiêu chí kiểm tra trước khi commit
- Mở màn `Phòng họp`: ngày mặc định là `14/12/2026`; với dữ liệu mẫu ban đầu (`server/db.js`), `Phòng Sen` có `1` lịch, `Phòng Trúc` có `1` lịch, `Phòng Mai` có `0` lịch.
- Hủy một lịch ở ngày `2026-12-14` -> quay lại `Phòng họp` kiểm tra số lịch của phòng đó giảm đi `1` (không đếm lịch có `cancelled_at`).
- Đổi sang ngày `2026-12-15` -> `Phòng Mai` hiển thị `1` lịch (`Demo cho khách`), `Phòng Sen` và `Phòng Trúc` hiển thị `0`.
- Kiểm tra `BookingForm` và `DailySchedule` vẫn tải danh sách phòng bình thường.
- Chụp ảnh minh chứng và commit riêng: `git commit -m "Hien so lich moi phong theo ngay o man Phong hop"`.
