# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm `normalizeSearchText`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không (hàm độc lập)
- Produces: `normalizeSearchText(text)` xuất từ `src/utils/input.js` (trả về chuỗi thường, bỏ dấu tiếng Việt kể cả `đ`/`Đ`, bỏ khoảng trắng đầu/cuối và gộp nhiều khoảng trắng liên tiếp thành một dấu cách; trả về `""` nếu đầu vào rỗng hoặc toàn khoảng trắng).

- [ ] **Step 1:** Mở `src/utils/input.js`, thêm hàm `normalizeSearchText(text)` dùng `.normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/[đĐ]/g, 'd').toLowerCase().trim().replace(/\s+/g, ' ')`.
- [ ] **Step 2:** Xuất `normalizeSearchText` trong `module.exports` của `src/utils/input.js`.
- [ ] **Step 3:** Chạy kiểm tra nhanh bằng Node một dòng.

Run: `node -e "const {normalizeSearchText}=require('./src/utils/input'); console.log(JSON.stringify([normalizeSearchText('  ĐĂNG   Nhập  '), normalizeSearchText('   ')]))"`
Expected: In ra `["dang nhap",""]`, mã thoát `0`.

### Task 2: Thêm hàm kiểm tra tham số truy vấn `parseTaskQuery`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag`, `normalizeSearchText` (Task 1) từ `src/utils/input.js`; `isValidDate` từ `src/utils/date.js`
- Produces: `parseTaskQuery(query)` trong `src/routes/tasks.js` trả về `{ ok: true, filters }` hoặc `{ ok: false, message }` khi gặp tham số lạ ngoài `{q, assignee_id, done, due_from, due_to}` hoặc giá trị sai định dạng / `due_from > due_to`.

- [ ] **Step 1:** Trong `src/routes/tasks.js`, định nghĩa tập `ALLOWED_QUERY_PARAMS = new Set(['q', 'assignee_id', 'done', 'due_from', 'due_to'])`. Nếu `query.keys()` có bất kỳ khóa nào không thuộc tập này, trả về `{ ok: false, message: ... }`.
- [ ] **Step 2:** Kiểm tra từng tham số: `q` chuẩn hóa bằng `normalizeSearchText(query.get('q'))`; `assignee_id` bằng `parseId`; `done` bằng `parseFlag`; `due_from` và `due_to` bằng `isValidDate`; nếu cả hai ngày hợp lệ mà `due_from > due_to` thì trả về `{ ok: false, message: ... }`.
- [ ] **Step 3:** Kiểm tra cú pháp tệp và test hiện có chưa bị phá vỡ.

Run: `node --check src/routes/tasks.js && npm test`
Expected: Không có lỗi cú pháp, `6/6` test hiện có qua hết.

### Task 3: Cập nhật `handleListTasks` áp dụng tìm kiếm và lọc kết hợp

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText` (Task 1), `parseTaskQuery` (Task 2)
- Produces: `handleListTasks(req, res, params, query)` trả về HTTP 200 với mảng việc khớp tất cả điều kiện đang bật (giữ nguyên thứ tự và cấu trúc JSON) hoặc HTTP 400 `INVALID_QUERY` khi `parseTaskQuery` trả về `ok: false`.

- [ ] **Step 1:** Trong `handleListTasks`, gọi `parseTaskQuery(query)`; nếu `!parsed.ok`, gọi `sendError(res, 400, 'INVALID_QUERY', parsed.message)`.
- [ ] **Step 2:** Lọc `readTasks()` lần lượt theo `q` (so `normalizeSearchText(t.title).includes(filters.q)` khi `filters.q !== ''`), `assignee_id`, `done`, `due_from` (`t.due_date !== null && t.due_date >= filters.dueFrom`), `due_to` (`t.due_date !== null && t.due_date <= filters.dueTo`).
- [ ] **Step 3:** Chạy thử các trường hợp tìm kiếm, biên và lỗi bằng `scripts/try-request.js`.

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap" && node scripts/try-request.js GET "/tasks?q=DANG%20NHAP" && node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20" && node scripts/try-request.js GET "/tasks?q="`
Expected: Ba lệnh đầu trả về HTTP 200 với việc `#1` và `#5`; lệnh cuối (`q=`) trả về HTTP 200 với đủ 6 việc `#1` đến `#6`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false&assignee_id=3" && node scripts/try-request.js GET "/tasks?q=khongtontai"`
Expected: Lệnh 1 trả về HTTP 200 với `#2`, `#3`; lệnh 2 trả về HTTP 200 với `#2`, `#3`, `#5`; lệnh 3 trả về HTTP 200 với `#5`; lệnh 4 trả về HTTP 200 với `[]`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe" ; node scripts/try-request.js GET "/tasks?assignee_id=abc" ; node scripts/try-request.js GET "/tasks?due_from=2026-02-30" ; node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10" ; node scripts/try-request.js GET "/tasks?sort=title"`
Expected: Cả 5 lệnh trả về HTTP 400 với mã lỗi `INVALID_QUERY`.

### Task 4: Cập nhật tài liệu hợp đồng `docs/api.md`

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Danh sách tham số và mã lỗi đã chốt ở Task 2 và Task 3
- Produces: Dòng `GET /tasks` trong `docs/api.md` ghi đủ 5 tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1:** Cập nhật cột Trả về / mô tả của dòng `GET /tasks` trong `docs/api.md` để liệt kê đủ `q`, `assignee_id`, `done`, `due_from`, `due_to` và quy tắc tham số lạ trả `400 INVALID_QUERY`.
- [ ] **Step 2:** Kiểm tra nội dung `docs/api.md` còn giữ nguyên định dạng bảng.

Run: `node -e "const fs=require('fs'); const s=fs.readFileSync('docs/api.md','utf8'); console.log(['q','assignee_id','done','due_from','due_to','INVALID_QUERY'].every(k=>s.includes(k)))"`
Expected: In ra `true`, mã thoát `0`.

### Task 5: Viết test tự động và chạy kiểm toàn repo

**Files:**
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: `startApp` từ `test/test-helpers.js`; `handleListTasks` (Task 3)
- Produces: Bộ test mới trong `test/tasks-search-filter.test.js` phủ toàn bộ 14 tiêu chí của spec.

- [ ] **Step 1:** Tạo `test/tasks-search-filter.test.js` dùng `node:test`, `node:assert/strict` và `startApp` để kiểm thử đầy đủ tìm kiếm không dấu/hoa-thường/khoảng trắng/`q=`, lọc `assignee_id`, `done`, `due_from`/`due_to` (kể cả `due_date: null`), kết hợp nhiều bộ lọc, kết quả rỗng `[]`, và các trường hợp 400 `INVALID_QUERY` (bao gồm tham số lạ).
- [ ] **Step 2:** Chạy kiểm toàn bộ quy ước tên và toàn bộ test.

Run: `npm run check`
Expected: Kiểm tên `0 lỗi`, toàn bộ test (6 test cũ và các test mới) qua hết, mã thoát `0`.
