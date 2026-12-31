# Bài 8: So sánh với agent reviewer (PR 1)

Mức AI: AI-2 khi chạy agent reviewer ở hội thoại mới; AI-0 khi kiểm từng góp ý của reviewer.

- Họ tên: Nguyễn Việt Nam
- Lớp: CNTT4
- Nguồn phiếu reviewer (chạy thật, hoặc phiếu minh họa `ai-code-review/sample-reviewer-sheet.md`): chạy thật (`reviewer-sheet.md`); kiểm thêm góp ý #2 từ phiếu minh họa (`ai-code-review/sample-reviewer-sheet.md`) vì reviewer thật không có góp ý sai nào.
- BASE_SHA: `94f57b18bdf4a514fa426a091313d5a00ab78216`
- HEAD_SHA: `9d9d8c3ee00abc27cb32e97a7e27f8192aa33e3a`
- Lượt gửi cho agent: 1 lượt gửi `starter/prompts/reviewer.txt` đã điền 4 chỗ trống cho agent reviewer độc lập ở hội thoại mới; chỉ chạy lệnh chỉ đọc (`git diff`, `git show`, đọc tệp), không sửa tệp, không commit, không chuyển nhánh (`git status --short` sạch sau lượt chạy).

Mỗi góp ý của reviewer một dòng. Cột "Lệnh kiểm" ghi lệnh em chạy để cho lỗi xảy ra (trong dấu backtick). Cột "Quyết định": Nhận (lỗi xảy ra thật) hoặc Bác (lệnh cho thấy không xảy ra; ghi lý do kèm dòng mã).

| Góp ý của reviewer (file:dòng) | Mức reviewer ghi | Lệnh kiểm | Kết quả chạy | Quyết định | Lý do |
|---|---|---|---|---|---|
| [Chạy thật] Lỗ hổng SQL Injection do nối chuỗi `q` và `phone` trực tiếp vào SQL (`src/routes/customers.js:23-25`) | Critical | `node scripts/try-api.js GET "/customers?q=%27%20UNION%20SELECT%201%2C%20setting_key%2C%20setting_value%2C%200%20FROM%20settings%20--"` | Trả `200`, lộ toàn bộ bảng `settings` gồm `counter_pin_code: DEMO_0000` (và `' OR 1=1 --` trả cả 8 khách). | Nhận | Lỗi bảo mật xảy ra thật và trái quy ước dùng tham số `?` trong `AGENTS.md`. |
| [Chạy thật] Nuốt lỗi DB trong `try/catch` và trả về `200 []` (`src/routes/customers.js:22-29`) | Important | `node scripts/try-api.js GET "/customers?q=%27"` | Trả `200 []`, không trả `500 SERVER_ERROR` và không ghi log lỗi. | Nhận | Lỗi cú pháp SQL bị `catch (e)` ở `src/routes/customers.js:27-29` nuốt thành mảng rỗng, trái quy ước `AGENTS.md`. |
| [Chạy thật] Không tìm được số `+84` và viết trùng hàm chuẩn hóa số thay vì dùng `src/utils/phone.js` (`src/routes/customers.js:12-15`) | Important | `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` | Trả `200 []` thay vì khách `id: 1` (`Nguyễn Thị Lan`, `0900000101`). | Nhận | `normalizePhoneNumber` ở `src/routes/customers.js:13-15` không đổi `+84` thành `0`, sai yêu cầu của chị Ba và lặp lại `src/utils/phone.js`. |
| [Chạy thật] Ký tự `.`/`-` làm `phone` rỗng (`LIKE '%%'`) và không escape wildcard `%`/`_` (`src/routes/customers.js:21`) | Important | `node scripts/try-api.js GET "/customers?q=."` và `node scripts/try-api.js GET "/customers?q=%25"` | Cả hai lệnh đều trả `200` với toàn bộ 8 khách hàng trong bảng. | Nhận | Lỗi xảy ra thật: `normalizePhoneNumber('.')` trả `""` khiến `phone LIKE '%%'` khớp mọi bản ghi, còn `%` không được escape. |
| [Chạy thật] Bộ test thiếu kiểm thử `+84`, SQLi, tìm một phần số và đầu vào biên (`test/find-customer.test.js:1-26`) | Important | `npm test` | `tests 12, pass 12, fail 0` dù SQLi và tìm `+84` đều hỏng. | Nhận | 3 test hiện có chỉ đi đường đúng, để lọt cả lỗi bảo mật lẫn lỗi nghiệp vụ `+84`. |
| [Chạy thật] SQLite `LIKE` phân biệt hoa/thường với tiếng Việt có dấu (`src/routes/customers.js:24`) | Minor | `node scripts/try-api.js GET "/customers?q=%C4%91%E1%BB%A9c"` | Trả `200 []` thay vì khách `id: 4` (`Phạm Văn Đức`). | Nhận | Lỗi xảy ra thật do `LIKE` mặc định của SQLite chỉ không phân biệt hoa/thường với ASCII, phân biệt `Đ` và `đ`. |
| [Chạy thật] Test 400 chưa kiểm tra `error.code === 'MISSING_QUERY'` (`test/find-customer.test.js:21-26`) | Minor | `git show pr-1-find-customer:test/find-customer.test.js` | Dòng 25 chỉ có `assert.equal(r.status, 400)`, không kiểm tra `r.body.error.code`. | Nhận | Đúng như reviewer nêu; khác với cách kiểm `error.code` trong `test/customers.test.js`. |
| [Phiếu minh họa] `normalizePhoneNumber(q)` gặp `q` là `undefined` hoặc toàn dấu cách làm ném `TypeError` và sập máy chủ (`src/routes/customers.js:21`) | Critical | `node scripts/try-api.js GET /customers` và `node scripts/try-api.js GET "/customers?q=%20%20%20"` | Cả hai đều trả `400` với `{"error":{"code":"MISSING_QUERY","message":"Cần tham số q"}}`, máy chủ không sập. | Bác | Ở `src/routes/customers.js:19`, `q` đã được chuẩn hóa bằng `(url.searchParams.get('q') || '').trim()` nên không bao giờ là `undefined`; ở dòng 20, `if (!q) return sendError(...)` đã chặn và trả 400 trước khi chạy tới dòng 21. |

- Một câu rút ra: Mọi góp ý của agent reviewer — kể cả gắn nhãn Critical — đều chỉ là giả thuyết và phải được kiểm chứng bằng lệnh chạy thực tế đối chiếu trực tiếp với dòng mã trước khi nhận hay bác.
