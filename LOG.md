# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-2. Phần soát và sửa do Claude (trợ lý AI) làm theo yêu cầu của Minh, không dùng Antigravity; Minh đọc lại và chịu trách nhiệm bản nộp.

- Họ tên: Hoàng Thái Minh
- Lớp: CNTT4
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

Số dòng ghi theo bản của agent (commit f476d44).

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` |
| spec dòng 11, 12 (tiêu chí 1, 2 xếp theo hạn) | Dữ liệu | Sửa | Chỉ liệt kê 5 việc, bỏ sót việc #4 có `due_date` null; thêm #4 ở cuối cả khi xếp ngược (đề xuất, chờ chị Linh duyệt) | `grep -n '"due_date": null' data/tasks.json` → dòng 27 (việc #4) |
| spec dòng 13 (tiêu chí 3 xếp theo tên) | Dữ liệu | Sửa | Thứ tự 2,1,3,5,6,4 là so chuỗi theo mã máy, đẩy "Đặt phòng họp" xuống cuối; theo bảng chữ cái tiếng Việt là 2,1,4,3,5,6 | `node -e "..sort((a,b)=>a.title.localeCompare(b.title,'vi'))"` → `2,1,4,3,5,6`; so chuỗi thường → `2,1,3,5,6,4` |
| spec mục Tiêu chí (thiếu sort sai) | Mã | Sửa | Hà dặn gửi sort sai thì báo lỗi như `done=maybe`; mã có sẵn `INVALID_QUERY`. Thêm tiêu chí 7 đến 10 (sort lạ, viết hoa, rỗng, kèm done sai) | `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, `"code": "INVALID_QUERY"`; `git grep -n "INVALID_QUERY" src` → src/routes/tasks.js:11 |
| spec mục Tiêu chí (thiếu kết hợp với done) | Dữ liệu | Sửa | Hà: "App hay gọi kèm done=false" mà spec không có tiêu chí nào; thêm tiêu chí 5 (#2, #5, #3, #6, #4) và 6 (#1) | `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"` → HTTP 200, id 2, 3, 4, 5, 6 (mã hiện tại lọc được, chưa xếp) |
| spec dòng 14, 15 (tiêu chí 4, 5: không gửi sort, phần cũ) | Dữ liệu | Giữ | Không gửi sort trả đúng #1 đến #6 như hiện nay; `npm run check` giữ phần cũ | `node scripts/try-request.js GET /tasks` → HTTP 200, id 1 đến 6 |
| plan dòng 35, 36 (Run của Task 1) | Đối chiếu | Sửa | Lệnh lọc `x.due_date` trước khi xếp nên in đúng `1,2,5,3,6` mà không kiểm việc #4; xếp đủ sáu việc thì `localeCompare` trên null báo lỗi. Bỏ bộ lọc, Expected `1,2,5,3,6,4` | `node -e "..sort((a,b)=>a.due_date.localeCompare(b.due_date))"` → `Cannot read properties of null (reading 'localeCompare')` |
| plan dòng 43 đến 61 (Task 2) | Đối chiếu | Sửa | Một task làm cả hạn, ngược, tên, giá trị lạ, docs/api.md mà chỉ một Run với Expected "chạy ổn là xong"; tách thành Task 2 (hạn), Task 3 (tên), Task 4 (lỗi), Task 5 (kết hợp, api.md), mỗi task có Run và Expected đúng từng id | `grep -n "Run:\|Expected:" docs/plans/sort-tasks.md` → Task 2 chỉ có dòng 58, 59 |
| plan dòng 63 đến 68 (Task 3 "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Không có lệnh kiểm, chỉ "đảm bảo mọi thứ hoạt động đúng"; thay bằng các Run cụ thể ở Task 5 mới | `node ../../check.mjs plan docs/plans/sort-tasks.md docs/specs/sort-tasks.md` (bản của agent) → `Kết quả: 4/7 mục đạt.`, Task 3 chưa có lệnh kiểm, ôm "Kiểm tra lại toàn bộ" |
| plan dòng 13 đến 17 (Global Constraints) | Mã | Giữ | Đúng AGENTS.md: mã lỗi có sẵn, tên tệp viết thường, không commit mà dừng để Nam đọc diff; `src/utils/` chưa có hàm xếp nên tạo `sort.js` là đúng | `ls src/utils` → date.js, http.js, input.js |
