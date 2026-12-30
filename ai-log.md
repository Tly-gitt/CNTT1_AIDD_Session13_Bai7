# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Cùng soạn `docs/reviews/review-checklist.md` gồm 5 nhóm (đúng yêu cầu, đường sai, quyền và bảo mật, test, làm thừa), tối đa 2 câu mỗi nhóm, câu nào cũng có cách kiểm. | Soạn hoàn chỉnh `docs/reviews/review-checklist.md` đúng 5 nhóm, mỗi nhóm 2 câu kèm `Cách kiểm`. | Đọc lại từng nhóm trong `docs/reviews/review-checklist.md` để xác nhận đủ 5 nhóm, không vượt 2 câu/nhóm. |
| 2 | Review độc lập trong hội thoại mới theo `docs/reviews/review-checklist.md`, đối chiếu `docs/agent-report.md` với `docs/change.diff`, `AGENTS.md`, `src/MyBookingsView.jsx`, `server/index.js`. Không sửa file. | Chỉ ra lỗi `useMemo` thiếu `bookings`, phát hiện `DELETE /api/bookings/:id` và nút `Xóa` làm thừa không được báo cáo trong `docs/agent-report.md`, và thiếu test. | Đối chiếu từng dòng trích dẫn với `docs/change.diff`, `src/MyBookingsView.jsx` và `server/index.js`, ghi vào `docs/reviews/review-report.md`. |
| 3 | Gỡ phần làm thừa (`DELETE /api/bookings/:id`, `handleDelete`, nút `Xóa`), sửa phần làm sai (`useMemo` dependency `[bookings, statusFilter]`), viết test chặn `DELETE` trượt trước rồi mới gỡ. | Thêm test `DELETE /api/bookings/:id` -> `404` (thấy trượt `200 !== 404`), sau đó gỡ route `DELETE`, gỡ `handleDelete`/nút `Xóa`, sửa `useMemo` và xử lý rỗng theo bộ lọc. | Chạy `npm test` (28/28 pass, `evidence/npm-test-after.txt`), `npm run build` (`evidence/npm-build-after.txt`) và `git diff --stat` (`evidence/git-diff-stat.txt`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Trong `docs/agent-report.md`, agent chỉ báo đã thêm bộ lọc trạng thái nhưng trong `docs/change.diff` lại âm thầm thêm `DELETE /api/bookings/:id` và nút `Xóa` (vi phạm `AGENTS.md` mục 7 và `docs/change-request.md`), đồng thời viết `useMemo` thiếu dependency `bookings` khiến bộ lọc không cập nhật sau khi hủy lịch.
- Phát hiện bằng cách nào: Dùng `docs/reviews/review-checklist.md` giao review ở hội thoại mới không sửa file, so sánh `docs/agent-report.md` với từng hunk trong `docs/change.diff`.
- Đã xử lý và kiểm lại ra sao: Gỡ toàn bộ phần xóa lịch làm thừa, sửa `useMemo` thành `[bookings, statusFilter]`, thêm test hồi quy cho `DELETE` trả `404`, chạy lại `npm test` (28/28 pass) và `npm run build` thành công.
