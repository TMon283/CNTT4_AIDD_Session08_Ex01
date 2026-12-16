# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Claude, đóng vai agent theo lời giao brainstorm.txt) · Người duyệt: Nam (Hoàng Thái Minh) · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng màn hình "Việc của nhóm" trên app, mình muốn gõ một phần tên việc (có dấu hay không dấu đều được) và bật các nút lọc theo người phụ trách, xong hay chưa xong, hạn từ ngày đến ngày, để tìm nhanh đúng những việc cần xem, ví dụ việc của từng người có hạn trong tuần họp.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6; việc #4 chưa đặt hạn). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo số việc, hoặc mã lỗi.

1. Tìm một phần tên, không dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
2. Tìm có dấu, viết hoa: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, việc #1, #5.
3. Tìm không dấu, viết hoa (Caps Lock): `node scripts/try-request.js GET "/tasks?q=DANG NHAP"` → HTTP 200, việc #1, #5.
4. Khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "` → HTTP 200, việc #1, #5.
5. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat"` → HTTP 200, việc #4, #6 ("Đặt phòng họp tầng 3", "Viết hướng dẫn cài đặt").
6. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=khong co"` → HTTP 200, `[]` (mảng rỗng).
7. Ô tìm rỗng thì như chưa tìm: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
8. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5.
9. Người phụ trách không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]` (mảng rỗng).
10. Lọc hạn trong tuần họp, việc chưa đặt hạn không tính: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3, #6.
11. Chỉ gửi một đầu của khoảng hạn: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, việc #1, #2.
12. Kết hợp người phụ trách và khoảng hạn: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3.
13. Kết hợp ô tìm và done: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, việc #5.
14. Kết hợp không việc nào thỏa hết: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=2"` → HTTP 200, `[]` (mảng rỗng).
15. Bật cả năm bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3.
16. Tham số lạ (gõ nhầm tên): `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Người phụ trách không phải số nguyên dương: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-13-01"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Khoảng hạn ngược (từ ngày sau đến ngày): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-14"` → HTTP 400, mã lỗi `INVALID_QUERY`.
20. Phần cũ: không gửi tham số: `node scripts/try-request.js GET /tasks` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
21. Phần cũ: lọc done như trước: `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 200, việc #2, #3, #4, #5, #6; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
22. Phần cũ không hỏng: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Tìm theo tên người phụ trách (lời chị Linh: để lần sau).
- Sắp xếp kết quả; thứ tự giữ như hiện nay (lời chị Linh).
- Chia trang (lời chị Linh).
- Nút "quá hạn" hay "tuần này" do server tự tính theo ngày hôm nay; app gửi `due_from`, `due_to`.
- Giao diện ô tìm và nút lọc trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Tham số của `GET /tasks`: `q`, `assignee_id`, `due_from`, `due_to`, `done` (cách 1, Nam chọn; tên snake_case theo AGENTS.md).
- `q`: tìm một phần trong tên việc; trước khi so, cả hai bên về chữ thường, bỏ dấu (`đ` thành `d`), bỏ khoảng trắng hai đầu, gộp khoảng trắng giữa; `q` rỗng sau khi bỏ khoảng trắng thì như không gửi.
- `due_from`, `due_to`: dạng `YYYY-MM-DD`, ngày có thật (`isValidDate`), tính cả hai đầu; việc `due_date` là `null` không khớp.
- Nhiều tham số thì việc phải thỏa hết. Tham số khác năm tên trên, hoặc giá trị sai, trả 400 `INVALID_QUERY` (mã có sẵn, không cần hỏi Bình).
- Phản hồi giữ dạng mảng việc đủ các trường, thứ tự theo số việc; không có việc nào thì `[]`.

## Ràng buộc (từ AGENTS.md)
Tham số snake_case; lỗi qua `sendError` với mã có sẵn; tìm trong `src/utils/` trước khi viết hàm mới (`isValidDate`, `parseId`, `parseFlag` dùng lại được; hàm bỏ dấu chưa có); cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn, `scripts/`, `package.json`; không cài gói npm; không commit.
