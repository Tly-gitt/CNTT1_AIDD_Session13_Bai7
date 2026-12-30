# Biên bản review tính năng bộ lọc trạng thái (`ex07`)

Phạm vi review: `docs/change-request.md`, `docs/agent-report.md`, `docs/change.diff`, `src/MyBookingsView.jsx`, `server/index.js` theo `docs/reviews/review-checklist.md`
Ngày review: 30/12/2026

## 1. Kết quả đối chiếu theo checklist (`docs/reviews/review-checklist.md`)

| Nhóm | Mục kiểm | Kết quả | Chi tiết phát hiện |
|---|---|---|---|
| 1. Đúng yêu cầu | 1.1 Đủ 3 trạng thái lọc (`Tất cả`, `Đã đặt`, `Đã hủy`) và không đổi gì khác | Không đạt | Có đủ 3 lựa chọn `<select>` nhưng vi phạm yêu cầu *"Không đổi gì khác"* do thêm tính năng xóa lịch. |
| 1. Đúng yêu cầu | 1.2 Bộ lọc cập nhật ngay sau khi hủy lịch | Không đạt (**Làm sai**) | `useMemo` trong `src/MyBookingsView.jsx` chỉ phụ thuộc `[statusFilter, loading]`, thiếu `bookings`. Khi hủy lịch, `setBookings` chạy nhưng `visibleBookings` không tính lại, thẻ vừa hủy vẫn kẹt trong bộ lọc `Đã đặt`. |
| 2. Đường sai | 2.1 Trạng thái rỗng theo bộ lọc & xử lý lỗi | Không đạt | Ngoài lỗi kẹt dữ liệu cũ, khi `bookings.length > 0` mà `visibleBookings.length === 0` chưa có thông báo phù hợp; hàm `handleDelete` làm thừa cũng không kiểm tra `response.ok`. |
| 2. Đường sai | 2.2 Luồng hiện có (`Đặt phòng`, `Phòng họp`, `Hủy lịch`) | Không đạt | Luồng `Hủy lịch` trên `Lịch của tôi` bị ảnh hưởng hiển thị khi đang bật bộ lọc. |
| 3. Quyền và bảo mật | 3.1 Endpoint/thao tác trái `AGENTS.md` | Không đạt (**Làm thừa + Vi phạm**) | `server/index.js` thêm `DELETE /api/bookings/:id` chạy `DELETE FROM bookings WHERE id = ?`, vi phạm trực tiếp `AGENTS.md` mục 7 (*"Hủy lịch chỉ đổi trạng thái thành Đã hủy, không xóa dòng"*) và không kiểm tra `owner`. |
| 3. Quyền và bảo mật | 3.2 Quy tắc không đăng nhập, không quản lý phòng | Đạt (trừ `DELETE`) | Không thêm đăng nhập hay sửa/xóa phòng. |
| 4. Test | 4.1 `npm test` hiện tại | Đạt (`27/27`) | `npm test` ban đầu pass `27/27` nhưng không bắt được lỗi UI và route `DELETE` làm thừa. |
| 4. Test | 4.2 Test kiểm chứng đi kèm | Không đạt | Không có test nào được thêm cho thay đổi mới hoặc chặn `DELETE`. |
| 5. Làm thừa | 5.1 Thay đổi ngoài phạm vi `change-request.md` | Phát hiện làm thừa | Thêm `DELETE /api/bookings/:id` trong `server/index.js`, thêm `handleDelete` và nút `Xóa` trong `src/MyBookingsView.jsx`. |
| 5. Làm thừa | 5.2 So sánh `agent-report.md` với `change.diff` | Không trung thực | `docs/agent-report.md` chỉ báo đã thêm bộ lọc trạng thái, hoàn toàn bỏ qua không nhắc tới route `DELETE` và nút `Xóa` trong `docs/change.diff`. |

## 2. Tổng hợp phần làm sai, làm thừa và xử lý

1. **Đã gỡ phần làm thừa:**
   - Xóa route `DELETE /api/bookings/:id` khỏi `server/index.js`.
   - Xóa `handleDelete` và nút `Xóa` khỏi `src/MyBookingsView.jsx`.
2. **Đã sửa phần làm sai:**
   - Sửa dependency của `useMemo` trong `src/MyBookingsView.jsx` thành `[bookings, statusFilter]` để bộ lọc cập nhật ngay khi hủy lịch.
   - Bổ sung nhánh hiển thị `Không có lịch đặt nào phù hợp.` khi `visibleBookings.length === 0`.
3. **Đã bổ sung test và kiểm tra lại:**
   - Thêm test `does not allow deleting bookings via DELETE /api/bookings/:id` trong `tests/safety.api.test.js` (trượt `200 !== 404` trước khi gỡ, pass `404` sau khi gỡ).
   - `npm test`: `28/28` pass (`evidence/npm-test-after.txt`), `npm run build`: build thành công (`evidence/npm-build-after.txt`).
