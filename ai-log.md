# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | hội thoại dài của Nam: ba việc đan nhau, chưa commit, agent không biết "làm tiếp" cái gì. Nam nhờ bạn làm lại trên starter-booking-app.<br><br>Tách ra: có những việc nào, mỗi việc đã chốt điều gì.<br>Đề xuất ít nhất hai cách tổ chức hội thoại; so sánh theo: dễ kiểm, dễ bỏ một việc, số lần phải giải thích lại, nguy cơ lẫn việc.<br>Chọn một cách, viết lời giao cho từng việc.<br>Làm và commit một việc theo cách đã chọn; viết docs/handoff.md cho hai việc còn lại.<br><br>ai-log.md (theo mẫu), ảnh trong evidence/. chỉ làm trong file ex10 không sửa gì trong các file khác | Agent phát hiện mâu thuẫn giữa yêu cầu *"Làm và commit một việc"* và *"chỉ làm trong ex10 không sửa gì trong các file khác"*, nên đã hỏi xác nhận phương án thực hiện và chọn việc làm trước. | Đọc câu hỏi trắc nghiệm và chọn phương án chỉ tạo/sửa tài liệu trong `ex10/` (không chạm `src/`, `AGENTS.md`, `ai-log.md`, `evidence/` ở thư mục gốc), ưu tiên **Việc 3** (`Đổi tiêu đề màn Đặt phòng thành "Đặt phòng mới"`). |
| 2 | (Tiếp tục sau khi chọn phương án 1 và Việc 3) | Agent tạo bộ tài liệu trong `ex10/`: `phan-tich-va-loi-giao.md`, `docs/handoff.md`, `ai-log.md`, và chụp ảnh hiện trạng 3 màn liên quan vào `ex10/evidence/`. | Đọc lại `ex10/dox.md` đối chiếu đủ 3 việc và các điểm đã chốt; kiểm tra `git status` xác nhận không có tệp nào ngoài `ex10/` bị chỉnh sửa; xem trực tiếp ảnh trong `ex10/evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ban đầu hai yêu cầu *"Làm và commit một việc theo cách đã chọn"* và *"chỉ làm trong file ex10 không sửa gì trong các file khác"* có thể hiểu theo hai hướng trái ngược (sửa `src/main.jsx` + commit git vs. giữ nguyên toàn bộ dự án gốc và chỉ xuất tài liệu trong `ex10/`).
- Phát hiện bằng cách nào: Agent rà soát `git status` và đối chiếu ràng buộc *"chỉ làm trong file ex10 không sửa gì trong các file khác"* trước khi chỉnh sửa bất kỳ tệp nào, sau đó hỏi xác nhận rõ ràng trước khi thực thi.
- Đã xử lý và kiểm lại ra sao: Sau khi xác nhận chỉ thao tác trong `ex10/`, toàn bộ phân tích tách việc, bảng so sánh 3 cách tổ chức hội thoại, 3 lời giao độc lập, tài liệu bàn giao `ex10/docs/handoff.md`, nhật ký `ex10/ai-log.md` và ảnh hiện trạng trong `ex10/evidence/` đều được lưu gọn trong `ex10/`. Đã kiểm tra `git status --short` để xác nhận không chạm `src/`, `server/`, `AGENTS.md`, `ai-log.md` gốc hay `evidence/` gốc.
