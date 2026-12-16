# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Hoàng Thái Minh
- Lớp: CNTT4
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không dùng Antigravity; agent là Claude (Opus 5.5) trong ứng dụng Claude, đóng vai agent theo đúng lời giao starter/prompts/brainstorm.txt và plan.txt
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): không áp dụng (không có preset của Antigravity); Claude chỉ được dùng thư mục lab mà Minh cấp, chỉ ghi docs/specs/, docs/plans/, LOG.md
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc AGENTS.md, docs/api.md, src/routes/tasks.js, src/utils/, data/. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" (A màn hình có ô tìm và nút lọc; B báo cáo; C cả hai) | Câu mở | "A" | Mình quyết (chọn A; khớp lời Hà: màn hình "Việc của nhóm" có ô tìm và mấy nút lọc) |
| 2 | "Ô tìm tìm trong những gì, và khớp thế nào?" (A tên việc, một phần; B thêm tên người phụ trách; C đúng nguyên tên), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời Hà và chị Linh: chỉ tìm trong tên việc, gõ một phần là ra) |
| 3 | "Người dùng gõ vào ô tìm thế nào?" (A đúng từng ký tự; B không phân biệt hoa thường; C thêm không dấu, gộp khoảng trắng), khuyên C | Lựa chọn | "C" | Mình quyết (chọn C; khớp lời Hà: gõ không dấu, Caps Lock, thừa dấu cách) |
| 4 | "Ngoài ô tìm, các nút lọc gồm những gì?" (A người phụ trách, done, hạn từ đến; B bỏ hạn; C thêm nút quá hạn), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời Hà về ba nút lọc) |
| 5 | "Khi người dùng bật nhiều nút lọc cùng lúc, kết quả nên thế nào?" (A thỏa tất cả; B thỏa một; C một nút mỗi lần), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời Hà: phải thỏa hết các nút đang bật) |
| 6 | "Việc chưa đặt hạn thì sao khi lọc theo hạn?" (A không trả về; B luôn trả về; C tham số riêng), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời chị Linh: việc chưa đặt hạn không tính là có hạn trong tuần) |
| 7 | "Khi người dùng xoá hết chữ trong ô tìm, server xử lý thế nào?" (A như chưa tìm; B 400; C mảng rỗng), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời Hà: hiện cả danh sách như chưa tìm) |
| 8 | "Tham số server không hiểu hoặc giá trị sai thì sao?" (A 400 INVALID_QUERY; B lờ tham số lạ; C lờ hết), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời Hà: gửi tham số server không hiểu thì báo lỗi) |
| 9 | "Phản hồi và thứ tự các việc trả về nên thế nào?" (A giữ dạng mảng, thứ tự hiện nay, không có thì []; B bọc total và chia trang; C xếp theo độ khớp), khuyên A | Lựa chọn | "A" | Mình quyết (chọn A; khớp lời Hà về dạng phản hồi, lời chị Linh: chưa cần sắp xếp, chia trang) |
| 10 | Ba cách làm: (1) thêm q, assignee_id, due_from, due_to vào GET /tasks; (2) route mới /tasks/search; (3) app tự lọc. Đề xuất cách 1. Hỏi: "Bạn chọn cách nào?" | Cách làm | "cách 1" | Đồng ý đề xuất |
| 11 | Trình bày lại phần 1 (ô tìm q, bảng ví dụ dang nhap → #1, #5; dat → #4, #6; q= → cả 6). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "đủ rồi" | Đồng ý đề xuất |
| 12 | Trình bày lại phần 2 (bộ lọc, kết hợp, lỗi 400; đề xuất assignee_id không có trong nhóm trả []). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "đã đủ" | Đồng ý đề xuất |
| 13 | Trình bày lại phần 3 (phản hồi, phần cũ, ngoài phạm vi). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "đã đủ" | Đồng ý đề xuất |
| 14 | Báo đã ghi spec vào docs/specs/task-search-filter.md (22 tiêu chí), dừng, chưa lập plan; mời duyệt | Khác | "commit spec và plan rồi làm tiếp" | Mình quyết (Minh duyệt spec, nhờ commit và làm tiếp) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Chỉ tìm trong tên việc, gõ một phần là ra; tìm theo tên người phụ trách để lần sau (mình quyết, khớp lời chị Linh và lời Hà).
- Ô tìm không phân biệt hoa thường, không cần dấu, bỏ khoảng trắng hai đầu và gộp khoảng trắng giữa (mình quyết, khớp lời Hà).
- Ba bộ lọc: người phụ trách theo số thành viên, done như hiện có, hạn từ ngày đến ngày (mình quyết, khớp lời Hà).
- Nhiều bộ lọc cùng lúc thì việc phải thỏa hết (mình quyết, khớp lời Hà).
- Lọc theo hạn thì việc chưa đặt hạn không khớp (mình quyết, khớp lời chị Linh).
- Ô tìm rỗng thì như chưa tìm; không có kết quả thì trả [] (mình quyết, khớp lời Hà).
- Tham số lạ hoặc giá trị sai trả 400 INVALID_QUERY (mình quyết, khớp lời Hà; mã có sẵn).
- Phản hồi giữ dạng hiện nay, thứ tự theo số việc, chưa sắp xếp hay chia trang (mình quyết, khớp lời Hà và lời chị Linh).
- Cách 1: thêm q, assignee_id, due_from, due_to vào GET /tasks (đề xuất của agent mình đồng ý).
- assignee_id hợp lệ nhưng không có thành viên đó thì trả [] (đề xuất của agent mình đồng ý).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt. (22 tiêu chí, đủ 7 loại trường hợp biên)
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): chỉ đổi trạng thái "chờ duyệt" thành "đã duyệt" sau khi Minh nhắn "commit spec và plan rồi làm tiếp". Trước đó agent đã đếm lại 22 kết quả mong đợi trên data/tasks.json bằng một lệnh node -e mô phỏng cách lọc, khớp hết.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt. (6 task, 20/20 tiêu chí có lệnh try-request được phủ)
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): plan lập trong cùng hội thoại với brainstorm (không mở hội thoại mới), theo lời giao plan.txt. Mỗi tham số một task (q, assignee_id, due_from/due_to), tham số lạ và kết hợp ở Task 5, docs/api.md và phần cũ ở Task 6; tạo src/utils/text.js ở Task 1 trước khi tasks.js dùng. Không có khối mã thân hàm, không có bước commit (thay bằng dừng để Nam đọc diff theo AGENTS.md). Không phải sửa gì sau khi đọc.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 13 (9 câu chọn phương án, "cách 1", 3 câu xác nhận phần trình bày lại) | 0 | Không |
| Plan | 1 ("commit spec và plan rồi làm tiếp") | 0 | Không |
