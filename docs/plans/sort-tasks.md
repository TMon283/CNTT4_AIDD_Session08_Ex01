# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa hai hàm so sánh (theo hạn, theo tên); `handleListTasks` đọc `sort`, lọc `done` như hiện nay rồi xếp danh sách trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn, việc chưa đặt hạn ở cuối

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b) -> number`: âm nếu việc `a` có hạn trước việc `b`; việc có `due_date` là `null` luôn đứng sau việc có hạn.

- [ ] **Step 1: Viết `compareByDue(a, b)` trong `src/utils/sort.js`**

Hai việc đều có hạn: so hai chuỗi `YYYY-MM-DD` bằng `localeCompare`. Một bên `null`: bên `null` đứng sau. Cả hai `null`: trả 0 (sort của Node 22 giữ thứ tự cũ, tức theo số việc).

- [ ] **Step 2: Kiểm trên đủ sáu việc, kể cả việc #4 chưa đặt hạn**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); console.log([...require('./data/tasks.json')].sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: GET /tasks nhận sort=due_date và sort=-due_date

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue` (Task 1).
- Produces: `GET /tasks?sort=due_date`, `GET /tasks?sort=-due_date`.

- [ ] **Step 1: Trong `handleListTasks`, sau phần lọc `done`, xếp khi `sort` là `due_date` hoặc `-due_date`**

`-due_date`: xếp các việc có hạn theo `compareByDue` rồi đảo, việc chưa đặt hạn vẫn nối ở cuối (không đảo cả mảng). Chưa xử lý giá trị khác ở task này.

- [ ] **Step 2: Kiểm tiêu chí 1, 2, 4 của spec**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: `HTTP 200`, các `id` theo thứ tự 1, 2, 5, 3, 6, 4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: `HTTP 200`, các `id` theo thứ tự 6, 3, 5, 2, 1, 4

Run: `node scripts/try-request.js GET /tasks`
Expected: `HTTP 200`, các `id` theo thứ tự 1, 2, 3, 4, 5, 6

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Xếp theo tên theo bảng chữ cái tiếng Việt

**Files:**
- Modify: `src/utils/sort.js`
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `handleListTasks` có nhánh `sort` (Task 2).
- Produces: `compareByTitle(a, b) -> number` dùng `a.title.localeCompare(b.title, 'vi')`; `GET /tasks?sort=title`.

- [ ] **Step 1: Thêm `compareByTitle` vào `src/utils/sort.js`, nối vào nhánh `sort` khi giá trị là `title`**

- [ ] **Step 2: Kiểm tiêu chí 3 của spec**

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: `HTTP 200`, các `id` theo thứ tự 2, 1, 4, 3, 5, 6 (việc #4 "Đặt phòng họp tầng 3" đứng sau #1 "Duyệt...", không ở cuối)

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 4: Báo lỗi khi giá trị sort không hỗ trợ

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: nhánh `sort` với ba giá trị của Task 2 và Task 3.
- Produces: `query.has('sort')` với giá trị khác `due_date`, `-due_date`, `title` trả `sendError(res, 400, 'INVALID_QUERY', ...)`.

- [ ] **Step 1: Kiểm `sort` trước khi lọc và xếp, cùng chỗ với kiểm `done`; dùng mã có sẵn `INVALID_QUERY`**

- [ ] **Step 2: Kiểm tiêu chí 7, 8, 9, 10 của spec**

Run: `node scripts/try-request.js GET "/tasks?sort=deadline"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?sort=Title"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?sort=due_date&done=maybe"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 5: Kết hợp sort với done, ghi docs/api.md, kiểm phần cũ

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` của Task 2, Task 3, Task 4.
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi tham số `sort` và ba giá trị.

- [ ] **Step 1: Thêm `?sort=due_date`, `-due_date`, `title` vào dòng `GET /tasks` của `docs/api.md`**

- [ ] **Step 2: Kiểm tiêu chí 5, 6 của spec (lọc rồi xếp)**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"`
Expected: `HTTP 200`, các `id` theo thứ tự 2, 5, 3, 6, 4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date&done=true"`
Expected: `HTTP 200`, chỉ có `id` 1

- [ ] **Step 3: Kiểm tiêu chí 11 của spec**

Run: `grep -c "sort" docs/api.md`
Expected: `1`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `fail 0`

Run: `git status --short data/`
Expected: không in gì

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)
