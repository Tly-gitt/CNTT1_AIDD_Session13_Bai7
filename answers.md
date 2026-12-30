# Kết quả Bài 07 — Soạn checklist review và soi tính năng vừa thêm

## 1. Checklist review
Đã soạn tại [`docs/reviews/review-checklist.md`](docs/reviews/review-checklist.md) với đủ 5 nhóm (`Đúng yêu cầu`, `Đường sai`, `Quyền và bảo mật`, `Test`, `Làm thừa`), mỗi nhóm gồm 2 câu và mỗi câu đều có cách kiểm cụ thể.

## 2. Kết quả review ở hội thoại mới & đối chiếu báo cáo với diff
Xem biên bản đầy đủ tại [`docs/reviews/review-report.md`](docs/reviews/review-report.md).

Tóm tắt đối chiếu `docs/agent-report.md` với `docs/change.diff`:
- **Báo cáo nói:** Chỉ thêm bộ lọc trạng thái ở màn `Lịch của tôi` (`Tất cả`, `Đã đặt`, `Đã hủy`) và `npm test` qua toàn bộ.
- **Phần làm sai:** `useMemo` trong `src/MyBookingsView.jsx` đặt dependency `[statusFilter, loading]` (thiếu `bookings`), khiến sau khi bấm `Hủy lịch`, danh sách lọc không cập nhật ngay.
- **Phần làm thừa (không báo cáo):** Thêm endpoint `DELETE /api/bookings/:id` trong `server/index.js` và thêm `handleDelete` + nút `Xóa` trong `src/MyBookingsView.jsx`, vi phạm `docs/change-request.md` (*"Không đổi gì khác"*) và `AGENTS.md` mục 7 (*"Hủy lịch chỉ đổi trạng thái thành Đã hủy, không xóa dòng"*).

## 3. Kết quả sau khi gỡ phần làm thừa và sửa phần làm sai
- Gỡ `DELETE /api/bookings/:id` khỏi `server/index.js`, gỡ `handleDelete` và nút `Xóa` khỏi `src/MyBookingsView.jsx`.
- Sửa `useMemo` thành `[bookings, statusFilter]` và thêm thông báo khi `visibleBookings.length === 0`.
- Thêm test chặn `DELETE /api/bookings/:id` (trả `404`) trong `tests/safety.api.test.js` (trượt trước khi gỡ, pass sau khi gỡ).
- `npm test`: `27` -> `28` tests, `28/28` pass (`evidence/npm-test-after.txt`).
- `npm run build`: thành công (`evidence/npm-build-after.txt`).
