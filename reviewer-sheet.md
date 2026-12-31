# Phiếu Review PR: Thêm `GET /customers?q=...`

**Phạm vi xem xét**: `94f57b18..9d9d8c3e` (`src/routes/customers.js`, `src/server.js`, `test/find-customer.test.js`) đối chiếu với yêu cầu của chị Ba và quy ước trong `AGENTS.md`.

---

## Critical

### 1. Lỗ hổng SQL Injection do nối chuỗi trực tiếp vào câu SQL
- **Vị trí**: `src/routes/customers.js:23-25`
- **Sai gì**: `handleFindCustomer` nối trực tiếp chuỗi `q` và `phone` từ query string vào câu lệnh SQL:
  ```js
  "SELECT id, name, phone, member FROM customers WHERE name LIKE '%" + q + "%' OR phone LIKE '%" + phone + "%' ORDER BY id"
  ```
- **Vì sao**: Đây là lỗ hổng bảo mật nghiêm trọng (SQL Injection), cho phép kẻ tấn công đọc toàn bộ bảng `customers` hoặc dùng `UNION SELECT` để trích xuất dữ liệu từ bảng khác (ví dụ bảng `settings` chứa `counter_pin_code` hoặc bảng `orders`). Đồng thời vi phạm trực tiếp quy ước trong `AGENTS.md` (*"Câu SQL luôn dùng tham số `?` của node:sqlite ... không nối chuỗi người gõ vào câu SQL"*). Ngoài ra, truy vấn chứa dấu nháy đơn hợp lệ cũng gây lỗi cú pháp SQL.
- **Cách sửa**: Dùng parameterized query `?` của `node:sqlite`, đồng thời escape các ký tự wildcard `LIKE` (`%`, `_`, `\`):
  ```js
  const esc = s => s.replace(/[\\%_]/g, '\\$&');
  const rows = db.prepare(
    "SELECT id, name, phone, member FROM customers WHERE name LIKE ? ESCAPE '\\' OR phone LIKE ? ESCAPE '\\' ORDER BY id"
  ).all(`%${esc(q)}%`, `%${esc(phone)}%`);
  ```
  *(Lưu ý kết hợp xử lý khi `phone` rỗng ở mục Important #4 bên dưới.)*
- **Cách tái hiện**: Gọi `GET /customers?q=%27%20UNION%20SELECT%201%2C%20setting_key%2C%20setting_value%2C%200%20FROM%20settings%20--` → trả `200` kèm toàn bộ cấu hình trong bảng `settings` (gồm `counter_pin_code`). Hoặc gọi `GET /customers?q=%27%20OR%201=1%20--` → trả toàn bộ 8 khách hàng.

---

## Important

### 2. Nuốt lỗi DB và trả về `200 []` trái quy ước `AGENTS.md`
- **Vị trí**: `src/routes/customers.js:22-29`
- **Sai gì**: Bọc lệnh truy vấn trong `try { ... } catch (e) { sendJson(res, 200, []); }`.
- **Vì sao**: Vi phạm quy ước trong `AGENTS.md` (*"không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null`; lỗi không lường trước thì để `src/server.js` ghi log và trả 500"*). Khi DB lỗi, API vẫn trả `200 []`, khiến nhân viên quầy tưởng không có khách và tạo khách trùng (đi ngược mục tiêu bài toán), đồng thời bỏ qua cơ chế ghi log lỗi ở `src/server.js:27-29`.
- **Cách sửa**: Xóa khối `try / catch` trong `handleFindCustomer` để lỗi không lường trước nổi lên bộ bắt lỗi chung ở `src/server.js:25-30`.
- **Cách tái hiện**: Gọi `GET /customers?q=%27` (lỗi cú pháp SQL ở code hiện tại) hoặc chạy handler với `db` đã đóng → API trả `200 []` thay vì `500 SERVER_ERROR` và không có log lỗi.

### 3. Không tìm được số điện thoại có `+84` và viết trùng hàm chuẩn hóa số thay vì dùng `src/utils/phone.js`
- **Vị trí**: `src/routes/customers.js:12-15, 21`
- **Sai gì**: Tự viết hàm `normalizePhoneNumber(s)` chỉ xóa `[\s.-]`, không đổi đầu `+84` (hoặc `84`) thành `0`, và không tận dụng `normalizePhone()` có sẵn trong `src/utils/phone.js`.
- **Vì sao**:
  1. **Sai yêu cầu nghiệp vụ**: Chị Ba yêu cầu *"Khách hay đọc số kiểu +84 hoặc có dấu chấm"*. Trong DB, số điện thoại lưu dạng `0900000101` (`data/sample-data.json`). Khi nhập `+84 900 000 101`, `normalizePhoneNumber` trả về `'+84900000101'`, không khớp với `0900000101` nên trả `[]` và dễ dẫn đến tạo khách trùng.
  2. **Trái quy ước & trùng lặp**: `AGENTS.md` quy định *"Số điện thoại chuẩn hóa bằng `normalizePhone()`; ... trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa"*.
- **Cách sửa**: Dùng `normalizePhone` từ `../utils/phone` cho số đầy đủ; với trường hợp khách chỉ đọc một phần số (khi `normalizePhone(q)` trả `null`), chuẩn hóa phần số bằng cách bỏ `[\s.-]` và đổi tiền tố `+84` (hoặc `84` khi có đủ chữ số theo sau phù hợp) thành `0` (có thể đặt helper dùng chung trong `src/utils/phone.js` để tránh trùng lặp).
- **Cách tái hiện**: Gọi `GET /customers?q=%2B84%20900%20000%20101` (`q=+84 900 000 101`). Kỳ vọng trả về khách `id: 1` (`Nguyễn Thị Lan`), nhưng thực tế trả về `200 []`.

### 4. Ký tự `.` / `-` làm `phone` thành chuỗi rỗng và wildcard `%` / `_` không được escape khiến khớp toàn bộ bảng
- **Vị trí**: `src/routes/customers.js:21, 24`
- **Sai gì**:
  - Khi `q` chỉ gồm dấu `.` hoặc `-` (ví dụ `q=.` hoặc `q=---`), `normalizePhoneNumber(q)` trả về `""`, khiến `phone LIKE '%%'` khớp **mọi** khách hàng.
  - Khi `q` chứa `%` hoặc `_` (ví dụ `q=%`), ký tự wildcard của `LIKE` không được escape nên cũng trả về toàn bộ danh sách khách.
- **Vì sao**: Kết quả tìm kiếm sai lệch, trả về toàn bộ dữ liệu khách hàng cho đầu vào không hợp lệ/không liên quan.
- **Cách sửa**: Escape `%`, `_`, `\` trước khi đưa vào `LIKE ... ESCAPE '\\'`, và chỉ thêm điều kiện `OR phone LIKE ? ESCAPE '\\'` khi chuỗi `phone` sau chuẩn hóa không rỗng (và có chứa chữ số, ví dụ `/\d/.test(phone)`).
- **Cách tái hiện**: Gọi `GET /customers?q=.` hoặc `GET /customers?q=%25` → API trả `200` với toàn bộ 8 khách hàng.

### 5. Bộ test chưa kiểm thử các kịch bản nghiệp vụ chính và trường hợp biên
- **Vị trí**: `test/find-customer.test.js:1-26`
- **Sai gì**: Chỉ có 3 test cơ bản (`q=Lan`, `q=0900000103`, không có `q`). Thiếu test cho:
  - Số điện thoại dạng `+84` (ví dụ `+84 900 000 101`), dấu chấm/gạch/cách (`0900.000.103`).
  - Tìm theo **một phần** số điện thoại (`q=0103`, `q=000.103`).
  - Không tìm thấy khách → trả `200 []`.
  - Tham số `q` chỉ gồm khoảng trắng (`q=%20%20`) → `400 MISSING_QUERY`.
  - Chuỗi chứa ký tự đặc biệt SQL (`'`, `%`, `.`) không gây SQLi và không trả nhầm toàn bộ bảng.
- **Vì sao**: Thiếu độ phủ test khiến các lỗi nghiệp vụ (`+84`) và lỗ hổng bảo mật (SQLi) lọt qua `npm test`.
- **Cách sửa**: Bổ sung các test case trên vào `test/find-customer.test.js`.
- **Cách tái hiện**: Chạy `npm test` trên commit PR — cả 3 test đều pass mặc dù tính năng `+84` hỏng và có SQL injection.

---

## Minor

### 6. SQLite `LIKE` phân biệt hoa/thường với ký tự tiếng Việt có dấu
- **Vị trí**: `src/routes/customers.js:24`
- **Sai gì**: Dùng `name LIKE ...` mặc định của SQLite để tìm tên khách tiếng Việt.
- **Vì sao**: `LIKE` mặc định trong SQLite chỉ không phân biệt hoa/thường cho ASCII (`A-Z`), còn chữ tiếng Việt có dấu (`Đ` vs `đ`, `Á` vs `á`, ...) lại phân biệt hoa/thường. Quầy gõ `đức` sẽ không ra `Phạm Văn Đức`.
- **Cách sửa**: Với tập khách của một tiệm giặt ủi, có thể chuẩn hóa chữ thường bằng `toLocaleLowerCase('vi')` (hoặc đăng ký hàm/lọc bổ sung trong JS) để tìm tên tiếng Việt không phân biệt hoa/thường.
- **Cách tái hiện**: Gọi `GET /customers?q=%C4%91%E1%BB%A9c` (`q=đức`) → trả về `200 []` thay vì khách `id: 4` (`Phạm Văn Đức`).

### 7. Test trường hợp `400` chưa kiểm tra `error.code`
- **Vị trí**: `test/find-customer.test.js:21-26`
- **Sai gì**: Chỉ kiểm tra `assert.equal(r.status, 400)` mà không kiểm tra `r.body.error.code === 'MISSING_QUERY'` (khác với cách viết ở `test/customers.test.js:18`).
- **Vì sao**: Nếu mã lỗi hoặc khuôn `sendError` bị thay đổi sai quy ước, test vẫn không phát hiện.
- **Cách sửa**: Thêm `assert.equal(r.body.error.code, 'MISSING_QUERY');` vào test 400.
- **Cách tái hiện**: Xem `test/find-customer.test.js:21-26` đối chiếu `test/customers.test.js:13-19`.

---

**Ready to merge?** No — PR tồn tại lỗ hổng bảo mật Critical (SQL Injection), vi phạm quy ước `AGENTS.md` (nuốt lỗi thành `200 []`, không dùng `normalizePhone`), và chưa đáp ứng yêu cầu tìm số `+84` cùng bộ test còn thiếu nhiều trường hợp quan trọng.
