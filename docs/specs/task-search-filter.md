# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 2026-12-25 · Người viết: Agent + Sinh viên PTIT · Người duyệt: Sinh viên PTIT · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà (lập trình viên app di động) và chị Linh (trưởng nhóm), mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái hoàn thành, và khoảng thời gian hạn hoàn thành trên `GET /tasks`, để hiển thị nhanh đúng các việc cần theo dõi trên màn hình "Việc của nhóm" và trong buổi họp tuần.

## Tham số hỗ trợ trên `GET /tasks`
- `q`: chuỗi tìm kiếm trong `title` (không phân biệt hoa thường, không dấu tiếng Việt, bỏ khoảng trắng thừa đầu/cuối và gộp nhiều khoảng trắng liên tiếp; `q=` rỗng trả về toàn bộ danh sách).
- `assignee_id`: số nguyên dương, lọc theo `assignee_id` của việc.
- `done`: `true` hoặc `false` (đã có).
- `due_from`, `due_to`: ngày định dạng `YYYY-MM-DD`, lọc các việc có `due_date` nằm trong `[due_from, due_to]` (bao gồm hai đầu mút; việc có `due_date: null` bị loại khi có một hoặc cả hai tham số này).
- Mọi tham số query khác ngoài `{q, assignee_id, done, due_from, due_to}` hoặc giá trị không hợp lệ đều trả HTTP 400 với mã lỗi `INVALID_QUERY`.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc `#1` đến `#6`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).
1. `node scripts/try-request.js GET "/tasks?q=dang%20nhap"` → HTTP 200, trả về `#1` và `#5` (tìm theo một phần tên việc, gõ không dấu).
2. `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP"` → HTTP 200, trả về `#1` và `#5` (không phân biệt chữ hoa, chữ thường).
3. `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` → HTTP 200, trả về `#1` và `#5` (bỏ khoảng trắng thừa ở đầu, cuối và giữa các từ).
4. `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả về đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6` (tham số `q` rỗng hiện cả danh sách).
5. `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về `#2` và `#3` (lọc theo người phụ trách).
6. `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả về `#2`, `#3`, `#5` (lọc theo hạn bao gồm hai đầu mút, loại việc `#4` chưa đặt hạn).
7. `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false&assignee_id=3"` → HTTP 200, trả về `#5` (kết hợp nhiều bộ lọc cùng lúc theo điều kiện AND).
8. `node scripts/try-request.js GET "/tasks?q=khongtontai"` → HTTP 200, trả về mảng rỗng `[]` (không có kết quả).
9. `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
10. `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY` (`assignee_id` không phải số nguyên dương).
11. `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY` (ngày không có thật).
12. `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY` (`due_from` lớn hơn `due_to`).
13. `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 400, mã lỗi `INVALID_QUERY` (tham số lạ không hỗ trợ).
14. `npm run check` → 0 lỗi, toàn bộ test hiện có qua hết (giữ nguyên hành vi cũ).

## Ngoài phạm vi
- Không tìm kiếm theo tên người phụ trách trong ô tìm kiếm `q`.
- Không sắp xếp lại danh sách hay phân trang kết quả `GET /tasks`.
- Không thay đổi cấu trúc JSON của từng việc trong mảng trả về.
