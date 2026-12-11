# Phân tích hội thoại dài của Nam & Kế hoạch làm lại

Nguồn đầu vào: [dox.md](./dox.md) (10 dòng trích hội thoại còn dở, chưa commit).

---

## 1. Tách việc và những điều đã chốt cho từng việc

Trong hội thoại gốc, 3 việc bị trộn lẫn vào nhau khiến agent không biết câu *"Làm tiếp đi"* ở dòng 9 nhắm tới việc nào. Tách rạch ròi thành 3 việc độc lập như sau:

| Mã | Tên việc | Những điều đã chốt trong hội thoại | Tình trạng ở hội thoại cũ | Tệp liên quan trên `starter-booking-app` |
|---|---|---|---|---|
| **Việc 1** | Thêm ô tìm theo nội dung ở màn `Lịch của tôi` | - Đặt tại màn `Lịch của tôi`.<br>- Tìm theo **nội dung** cuộc họp (`title`).<br>- **Lọc ngay khi gõ**.<br>- **Không phân biệt chữ hoa chữ thường**.<br>- Nếu không có kết quả thì hiển thị thông báo: **`"Không tìm thấy lịch phù hợp"`**. | Agent báo đã thêm lọc ngay khi gõ (Nam chưa mở web kiểm tra); yêu cầu không phân biệt hoa/thường và thông báo rỗng được nhắn xen ở dòng 7–8, chưa kiểm chứng. | `src/MyBookings.jsx`, `src/styles.css` |
| **Việc 2** | Hiện số lịch mỗi phòng theo ngày chọn được ở màn `Phòng họp` | - Đặt tại màn `Phòng họp`.<br>- Cho phép **chọn một ngày**; **ngày mặc định là `14/12/2026`** (`2026-12-14`).<br>- Hiển thị **số lịch đang hoạt động** của từng phòng trong ngày đó.<br>- **Lịch đã hủy (`cancelled_at` khác rỗng) không được đếm**. | Agent mới báo *"Đang sửa `server/index.js` để trả thêm số lịch"*, đang làm dở dang cả backend lẫn frontend. | `server/index.js`, `src/Rooms.jsx`, `src/styles.css` |
| **Việc 3** | Đổi tiêu đề màn `Đặt phòng` thành `"Đặt phòng mới"` | - Đổi tiêu đề hiển thị (`<h1>` ở `TITLES.book` trong `src/main.jsx`) từ `"Đặt phòng họp"` thành **`"Đặt phòng mới"`**.<br>- *(Cần xác nhận khi giao: giữ nguyên nhãn nút điều hướng `"Đặt phòng"` để khớp quy ước màn cũ hoặc đổi đồng bộ nếu muốn).* | Mới nhắn ở dòng 6, bị chen ngang bởi yêu cầu của Việc 1 nên chưa thực hiện. | `src/main.jsx` |

---

## 2. Đề xuất & so sánh các cách tổ chức hội thoại

Đề xuất **3 cách** tổ chức hội thoại để làm lại 3 việc trên:

- **Cách A — Một hội thoại dài duy nhất cho cả 3 việc**: Giao lần lượt hoặc gộp cả 3 việc trong cùng 1 luồng chat, làm xong hết mới kiểm tra và commit một lần.
- **Cách B — Tách 1 việc = 1 hội thoại mới = 1 lần kiểm tra & commit riêng** *(kèm `AGENTS.md` dùng chung và `docs/handoff.md` bàn giao)*: Mỗi việc mở một hội thoại mới chỉ chứa đúng phạm vi việc đó; làm xong việc nào mở web kiểm tra, chụp minh chứng và commit riêng việc đó rồi mới mở hội thoại tiếp theo.
- **Cách C — Tách hội thoại theo tầng kỹ thuật (1 luồng Backend/API + 1 luồng Frontend/UI)**: Gom phần sửa `server/index.js` (Việc 2) vào một hội thoại, rồi dùng một hội thoại khác sửa toàn bộ `src/` (Việc 1, 2, 3).

### Bảng so sánh theo 4 tiêu chí

| Tiêu chí | Cách A: 1 hội thoại dài | Cách B: 1 việc = 1 hội thoại = 1 commit | Cách C: Tách theo Backend / Frontend |
|---|---|---|---|
| **Dễ kiểm** | **Thấp.** Khó tách biệt thay đổi của từng việc khi mở web và xem `git diff`; sửa lỗi một việc dễ ảnh hưởng việc khác. | **Cao.** Mỗi việc có mục tiêu, tiêu chí kiểm tra và commit riêng; mở web kiểm gọn từng màn. | **Trung bình.** Kiểm API riêng và UI riêng được, nhưng Việc 2 phải đợi cả 2 luồng mới kiểm end-to-end được. |
| **Dễ bỏ một việc** | **Thấp.** Code của 3 việc đan trong cùng lịch sử chat và chưa commit, muốn bỏ Việc 2 phải lọc gỡ tay khỏi `server/index.js` và `src/`. | **Rất cao.** Chỉ cần không mở hội thoại cho việc muốn bỏ (hoặc `git revert` đúng 1 commit của việc đó), 2 việc kia nguyên vẹn. | **Trung bình.** Bỏ Việc 2 vẫn phải dọn code dở ở cả luồng Backend lẫn luồng Frontend. |
| **Số lần phải giải thích lại** | **Cao về cuối luồng.** Càng dài agent càng quên yêu cầu đầu; câu *"làm tiếp đi"* dễ hiểu sai ngữ cảnh. | **Thấp.** Quy ước chung đã nằm trong `AGENTS.md`; mỗi hội thoại chỉ cần 1 lời giao ngắn, rõ phạm vi. | **Trung bình–Cao.** Phải nhắc lại ngữ cảnh nghiệp vụ (ngày mặc định, `cancelled_at`) ở cả luồng Backend lẫn Frontend. |
| **Nguy cơ lẫn việc** | **Rất cao.** Đúng lỗi của hội thoại gốc: nhắc chen giữa Việc 1, 2, 3 làm agent sửa nhầm chỗ hoặc bỏ sót điều kiện. | **Rất thấp.** Mỗi hội thoại chỉ đọc tệp liên quan đến đúng 1 việc, không chạm tệp của việc khác. | **Trung bình–Cao.** Luồng Frontend vẫn gom cả 3 màn (`MyBookings`, `Rooms`, `main.jsx`) dễ phát sinh sửa chéo. |

---

## 3. Cách đã chọn & Lời giao cho từng việc

**Chọn Cách B (`1 việc = 1 hội thoại mới = 1 lần kiểm tra & commit riêng`)**, ưu tiên làm **Việc 3** trước vì phạm vi nhỏ, độc lập hoàn toàn (`src/main.jsx`), kiểm tra tức thì rồi mới bàn giao **Việc 1** và **Việc 2** qua `docs/handoff.md`.

### Lời giao Việc 3 (làm trước)
> Đọc `AGENTS.md` và `src/main.jsx`. Chỉ thực hiện đúng một việc: đổi tiêu đề `<h1>` của màn Đặt phòng (`TITLES.book`) từ `"Đặt phòng họp"` thành `"Đặt phòng mới"`, giữ nguyên chữ trên nút điều hướng `"Đặt phòng"` và giữ nguyên các màn còn lại. Không sửa `server/` hay các component khác. Xong việc chạy `npm run build` và báo kết quả để kiểm tra trên trình duyệt trước khi commit.

### Lời giao Việc 1 (hội thoại mới thứ 2)
> Đọc `AGENTS.md` và `src/MyBookings.jsx`. Chỉ thực hiện đúng một việc: thêm ô tìm kiếm theo nội dung (`title`) ở màn `Lịch của tôi`. Yêu cầu: lọc ngay khi gõ, không phân biệt chữ hoa chữ thường; nếu danh sách đang có lịch nhưng không có lịch nào khớp từ khóa thì hiển thị đúng dòng `"Không tìm thấy lịch phù hợp"` (giữ nguyên trạng thái trống ban đầu `"Bạn chưa có lịch đặt phòng nào."` khi tài khoản chưa có lịch). Không sửa `server/` hay màn khác. Chạy `npm run build` rồi báo để kiểm tra trước khi commit.

### Lời giao Việc 2 (hội thoại mới thứ 3)
> Đọc `AGENTS.md`, `server/index.js` và `src/Rooms.jsx`. Chỉ thực hiện đúng một việc: hiển thị số lịch đang hoạt động của mỗi phòng trong một ngày chọn được ở màn `Phòng họp`. Yêu cầu:
> - Backend (`server/index.js`): hỗ trợ lấy số lịch theo ngày (`?date=YYYY-MM-DD`) và chỉ đếm lịch chưa hủy (`cancelled_at IS NULL`).
> - Frontend (`src/Rooms.jsx`): có ô chọn ngày mặc định là `2026-12-14` (`14/12/2026`), hiển thị rõ số lịch của từng phòng trong ngày đang chọn (kể cả khi bằng `0`) và cập nhật ngay khi đổi ngày.
> - Giữ nguyên nút `"Đặt phòng này"` và 3 màn còn lại. Chạy `npm run build` rồi báo để kiểm tra trước khi commit.

---

## 4. Ghi nhận thực hiện trong phạm vi chỉ định (`ex10/`)

- Theo yêu cầu **"chỉ làm trong thư mục `ex10/`, không sửa gì trong các file khác"**, toàn bộ mã nguồn ứng dụng (`src/`, `server/`), `AGENTS.md`, `ai-log.md` gốc và `evidence/` gốc được **giữ nguyên trạng thái**.
- Việc 3 được chuẩn bị đầy đủ lời giao và tiêu chí nghiệm thu; lệnh thao tác khi triển khai thực tế trên nhánh làm việc riêng sẽ là:
  1. Sửa `TITLES.book` trong `src/main.jsx` thành `'Đặt phòng mới'`.
  2. Chạy `npm run build` và mở `http://localhost:5190` bấm tab `Đặt phòng` để xác nhận `<h1>` hiển thị `"Đặt phòng mới"`.
  3. Commit riêng Việc 3: `git add src/main.jsx && git commit -m "Doi tieu de man Dat phong thanh Dat phong moi"`.
- Hai việc còn lại (**Việc 1** và **Việc 2**) được bàn giao chi tiết trong [docs/handoff.md](./docs/handoff.md).
