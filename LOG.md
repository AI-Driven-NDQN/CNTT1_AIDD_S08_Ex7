# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Sinh viên PTIT
- Lớp: CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-25

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm tìm trong trường nào và có cần hỗ trợ gõ không dấu, hoa thường, khoảng trắng thừa không? | Câu mở | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời chị Linh |
| 2 | Cần lọc theo những tiêu chí nào, và việc chưa có hạn (`due_date: null`) xử lý thế nào khi lọc theo hạn? | Câu mở | Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời Hà |
| 3 | Khi ô tìm kiếm rỗng, không có kết quả, hoặc gửi tham số lạ không hiểu thì API trả về gì? | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. Gửi tham số mà server không hiểu thì báo lỗi giúp mình. | Lời Hà |
| 4 | Tên tham số query nên đặt là `q`, `assignee_id`, `done`, `due_from`, `due_to` (snake_case khớp `docs/api.md`) và dùng mã lỗi `INVALID_QUERY` (400) khi giá trị sai hoặc tham số lạ? | Lựa chọn | Đồng ý đề xuất dùng `q`, `assignee_id`, `done`, `due_from`, `due_to` và mã lỗi 400 `INVALID_QUERY` vì khớp quy ước snake_case và bảng `docs/api.md`. | Đồng ý đề xuất |
| 5 | Nên tách hàm chuẩn hóa tiếng Việt không dấu thành helper trong `src/utils/input.js` (Cách 1) hay viết trực tiếp trong `handleListTasks` (Cách 2)? | Cách làm | Cách 1. Tách helper để dễ unit test và giữ `handleListTasks` gọn. | Mình quyết (tách helper dễ test và tái sử dụng) |
| 6 | Trình bày lại toàn bộ thiết kế: tham số, chuẩn hóa chuỗi, kết hợp lọc AND, các mã lỗi 400, giữ nguyên thứ tự và cấu trúc JSON trả về. Điều gì sai hoặc còn thiếu? | Trình bày lại | Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. Hà: Phản hồi giữ nguyên dạng như GET /tasks hiện nay. Đã đủ, bạn ghi spec vào `docs/specs/task-search-filter.md`. Chưa viết code, chỉ làm spec và plan. | Lời chị Linh |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Chỉ tìm kiếm trong trường `title`, tìm theo chuỗi con không phân biệt hoa thường, không dấu, bỏ khoảng trắng thừa ở đầu/cuối và gộp nhiều khoảng trắng giữa các từ (lời chị Linh, lời Hà).
- Đặt tên 5 tham số query cho `GET /tasks` là `q`, `assignee_id`, `done`, `due_from`, `due_to` theo quy ước snake_case và cập nhật `docs/api.md` khi cài đặt (đề xuất của agent mình đồng ý, lời Hà).
- Các bộ lọc kết hợp theo điều kiện AND; việc có `due_date: null` bị loại khi có `due_from` hoặc `due_to`; `due_from` và `due_to` tính bao gồm cả hai đầu mút (lời Hà, lời chị Linh, mình quyết).
- Khi `q=` rỗng thì coi như không lọc theo từ khóa; khi không có việc nào khớp thì trả về HTTP 200 cùng mảng rỗng `[]` (lời Hà).
- Khi có tham số lạ không nằm trong danh sách hỗ trợ, hoặc giá trị `done`, `assignee_id`, `due_from`, `due_to` không hợp lệ, hoặc `due_from > due_to`, trả về HTTP 400 với mã lỗi `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Giữ nguyên cấu trúc phần tử trả về và thứ tự danh sách hiện có, không sắp xếp hay phân trang trong đợt này (lời chị Linh, lời Hà).
- Tách hàm chuẩn hóa chuỗi tìm kiếm vào `src/utils/input.js` để dễ kiểm thử độc lập (mình quyết).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả 7/7 mục đạt (14 tiêu chí, đủ 7/7 loại trường hợp biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu `requester-notes.md` và `data/tasks.json`; kiểm tra từng ID việc trả về (`#1`..`#6`), bổ sung đầy đủ trường hợp `due_from > due_to`, `due_date: null`, và tham số lạ trả 400 `INVALID_QUERY`.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả 7/7 mục đạt (5 task, phủ 13/13 tiêu chí truy vấn của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Ban đầu cần đảm bảo mỗi task chỉ làm một việc nhỏ (tách `normalizeSearchText`, `parseTaskQuery`, `handleListTasks`, `docs/api.md`, và test) và mỗi tiêu chí trong spec đều có lệnh `try-request.js` kèm `Expected:` cụ thể, không dùng câu mơ hồ.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 1 | 0 | Không |
