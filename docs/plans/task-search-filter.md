**Spec:** `docs/specs/task-search-filter.md`

# Plan: tìm kiếm và lọc GET /tasks

> Lập từ spec đã duyệt. Làm xong một task thì dừng để Nam đọc diff và tự commit (AGENTS.md: agent không git commit), chưa sang task sau. Số tiêu chí ghi trong ngoặc là số trong spec.

**Global Constraints**
- Tham số snake_case: `q`, `assignee_id`, `due_from`, `due_to`, `done`.
- Lỗi qua `sendError(res, 400, 'INVALID_QUERY', ...)`; không thêm mã lỗi mới.
- Dùng lại `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`); chỉ viết mới hàm bỏ dấu vì `src/utils/` chưa có.
- Không sửa `data/`, test có sẵn, `scripts/`, `package.json`, `tools/`; không cài gói npm; chạy thử bằng `scripts/try-request.js`.

### Task 1: Hàm chuẩn hoá chữ để so khi tìm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: không có.
- Produces: `foldText(text) -> string`: chữ thường, bỏ dấu (`normalize('NFD')` rồi bỏ dấu kết hợp, `đ`/`Đ` thành `d`), bỏ khoảng trắng hai đầu, gộp khoảng trắng giữa thành một dấu cách.

- [ ] **Step 1: Viết `foldText` trong `src/utils/text.js`, xuất bằng `module.exports = { foldText }`**
- [ ] **Step 2: Kiểm tra**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify(foldText('  ĐĂNG   Nhập ')), JSON.stringify(foldText('Đặt phòng họp tầng 3')))"`
Expected: `"dang nhap" "dat phong hop tang 3"`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `# pass 6`, `# fail 0`

### Task 2: Tham số q tìm trong tên việc

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `foldText` (Task 1).
- Produces: `GET /tasks?q=...`: giữ việc có `foldText(title)` chứa `foldText(q)`; `foldText(q)` rỗng thì không lọc.

- [ ] **Step 1: Trong `handleListTasks`, sau phần `done`, lọc theo `q` như trên**
- [ ] **Step 2: Kiểm tiêu chí 1 đến 7**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: `HTTP 200`, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: `HTTP 200`, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=DANG NHAP"`
Expected: `HTTP 200`, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: `HTTP 200`, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=dat"`
Expected: `HTTP 200`, việc #4, #6

Run: `node scripts/try-request.js GET "/tasks?q=khong co"`
Expected: `HTTP 200`, `[]`

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: `HTTP 200`, việc #1, #2, #3, #4, #5, #6

### Task 3: Tham số assignee_id

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: nhánh lọc trong `handleListTasks` của Task 2.
- Produces: `GET /tasks?assignee_id=<số>`: `parseId` trả `null` thì 400 `INVALID_QUERY`; số hợp lệ thì giữ việc có `assignee_id` bằng số đó (không có thì `[]`).

- [ ] **Step 1: Thêm nhánh `assignee_id` vào `handleListTasks`, dùng `parseId`**
- [ ] **Step 2: Kiểm tiêu chí 8, 9, 17**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: `HTTP 200`, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: `HTTP 200`, `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

### Task 4: Tham số due_from, due_to

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: nhánh lọc trong `handleListTasks` của Task 3.
- Produces: `GET /tasks?due_from=...&due_to=...`: mỗi ngày phải qua `isValidDate`, `due_from` sau `due_to` thì 400 `INVALID_QUERY`; giữ việc có `due_date` khác `null` và nằm trong khoảng, tính cả hai đầu (so chuỗi `YYYY-MM-DD`).

- [ ] **Step 1: Thêm nhánh `due_from`, `due_to` vào `handleListTasks`, dùng `isValidDate`**
- [ ] **Step 2: Kiểm tiêu chí 10, 11, 18, 19**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, việc #3, #6

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: `HTTP 200`, việc #1, #2

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-13-01"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-14"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

### Task 5: Báo lỗi tham số lạ, kiểm kết hợp nhiều bộ lọc

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: các nhánh `q` (Task 2), `assignee_id` (Task 3), `due_from`, `due_to` (Task 4).
- Produces: ở đầu `handleListTasks`, tên tham số nằm ngoài `q`, `assignee_id`, `due_from`, `due_to`, `done` trả 400 `INVALID_QUERY`.

- [ ] **Step 1: Thêm kiểm tên tham số ở đầu `handleListTasks`**
- [ ] **Step 2: Kiểm tiêu chí 16 và 12 đến 15**

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, việc #3

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: `HTTP 200`, việc #5

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=2"`
Expected: `HTTP 200`, `[]`

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, việc #3

### Task 6: Ghi docs/api.md và kiểm phần cũ

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `GET /tasks` với năm tham số của Task 2 đến Task 5.
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi `q`, `assignee_id`, `due_from`, `due_to`, `done` và lỗi 400 `INVALID_QUERY`.

- [ ] **Step 1: Sửa dòng `GET /tasks` trong `docs/api.md`**
- [ ] **Step 2: Kiểm tiêu chí 20, 21, 22**

Run: `grep -c "due_from" docs/api.md`
Expected: `1`

Run: `node scripts/try-request.js GET /tasks`
Expected: `HTTP 200`, việc #1, #2, #3, #4, #5, #6

Run: `node scripts/try-request.js GET "/tasks?done=false"`
Expected: `HTTP 200`, việc #2, #3, #4, #5, #6

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `# fail 0`

Run: `git status --short data/`
Expected: không in gì
