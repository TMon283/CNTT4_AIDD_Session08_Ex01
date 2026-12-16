# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: chờ duyệt
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6; việc #4 chưa đặt hạn). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự, hoặc mã lỗi.
1. Xếp theo hạn, hạn sớm trước: `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4 (việc chưa đặt hạn ở cuối).
2. Xếp theo hạn, hạn muộn trước: `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4 (việc chưa đặt hạn vẫn ở cuối).
3. Xếp theo tên: `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #4, #3, #5, #6 (theo bảng chữ cái tiếng Việt: Chuẩn, Duyệt, Đặt, Gửi, Sửa, Viết; Đ đứng sau D).
4. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, việc #1, #2, #3, #4, #5, #6.
5. Kết hợp với lọc chưa xong, như app hay gọi: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"` → HTTP 200, việc #2, #5, #3, #6, #4.
6. Kết hợp với lọc đã xong: `node scripts/try-request.js GET "/tasks?sort=-due_date&done=true"` → HTTP 200, việc #1.
7. Giá trị sort không hỗ trợ: `node scripts/try-request.js GET "/tasks?sort=deadline"` → HTTP 400, mã lỗi `INVALID_QUERY` (như `done=maybe`, lời Hà).
8. Giá trị sort viết hoa: `node scripts/try-request.js GET "/tasks?sort=Title"` → HTTP 400, mã lỗi `INVALID_QUERY` (chỉ nhận đúng ba giá trị viết thường).
9. Tham số sort rỗng: `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY` (đề xuất, chờ chị Linh duyệt).
10. Sort đúng nhưng done sai: `node scripts/try-request.js GET "/tasks?sort=due_date&done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
11. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận ba giá trị: `due_date`, `-due_date`, `title` (dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).
- Gửi `sort` với giá trị khác ba giá trị trên trả 400 `INVALID_QUERY`, như `done=maybe` (lời Hà); mã có sẵn, không cần hỏi Bình.
- Việc chưa đặt hạn (`due_date` là `null`) luôn ở cuối, cả khi xếp ngược (đề xuất, chờ chị Linh duyệt).
- Xếp theo tên theo bảng chữ cái tiếng Việt (`localeCompare(..., 'vi')`), không so chuỗi theo mã máy (đề xuất, chờ chị Linh duyệt).
- Hai việc cùng hạn hoặc cùng tên giữ thứ tự theo số việc (dữ liệu hiện chưa có cặp nào như vậy).
- `-title` (tên từ Z đến A) chưa nhận ở lần này, trả 400 `INVALID_QUERY` (đề xuất, chờ chị Linh duyệt).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
