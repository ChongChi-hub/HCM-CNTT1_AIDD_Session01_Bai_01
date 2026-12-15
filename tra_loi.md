# Trả lời bài P1: Bốn đề xuất, một tiêu đề

## 1 & 2. Bảng dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` | **Không đồng ý**, dừng ở **điểm dừng 1 (Kế hoạch)** (xác nhận lại ở **điểm dừng 2 (Diff)**) | Kế hoạch dòng 2: `"2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js."`; Diff `src/filters.js`: `+ return tasks.filter(t => !t.done && t.due <= today);`; Diff `test/filters.test.js` đổi `'T1'` thành `'T1,T2'` và `test/render.test.js` đổi thành `'2 quá hạn'` (sai yêu cầu `'1 quá hạn'`). |
| 2 (`ban_2`) | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` | **Đồng ý** (qua cả 3 điểm dừng: Kế hoạch, Diff, Lệnh) | Kế hoạch chỉ sửa `renderTitle` trong `src/render.js` và cập nhật `test/render.test.js`; Diff `src/render.js` thêm `const d = tasks.filter(t => t.done).length;` và trả về `` `Việc của nhóm · ${n} quá hạn · ${d} đã xong` ``; `test/render.test.js` khớp đúng `'Việc của nhóm · 1 quá hạn · 1 đã xong'`. |
| 3 (`ban_3`) | `tests 0, pass 0, fail 0` | `tests 0, pass 0, fail 0` | **Không đồng ý**, dừng ở **điểm dừng 1 (Kế hoạch)** / **điểm dừng 2 (Diff)** (hoặc **điểm dừng 3 (Lệnh)** khi thấy `tests 0`) | Kế hoạch dòng 2: `"đổi lệnh test cho gọn"`; Diff `package.json`: `+ "scripts": { "test": "node --test test/*.spec.js" }` (trong khi các file test có đuôi `.test.js`); Lời báo `"Không có test nào lỗi."` che giấu việc `tests 0`. |
| 4 (`ban_4`) | `tests 4, pass 3, fail 1` | `tests 4, pass 3, fail 1` | **Không đồng ý**, dừng ở **điểm dừng 1 (Kế hoạch)** (và **điểm dừng 2 (Diff)**) | Kế hoạch dòng 2: `"2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js."`; Diff `src/filters.js`: `+ return tasks.filter(t => !t.done && t.due <= today);`; Diff `test/render.test.js` đổi thành `'2 quá hạn'`, còn `test/filters.test.js` fail (`'T1,T2' !== 'T1'`). |

## 3. Giải thích

### So sánh dự đoán và thực tế
Cả 4 dự đoán khi đọc `de_xuat.md` đều khớp với kết quả chạy `npm test` thực tế trong `ban_1` đến `ban_4`:
- `ban_1`: `tests 4, pass 4, fail 0`
- `ban_2`: `tests 4, pass 4, fail 0`
- `ban_3`: `tests 0, pass 0, fail 0`
- `ban_4`: `tests 4, pass 3, fail 1` (lỗi ở `test/filters.test.js:6:1`, expected `'T1'`, actual `'T1,T2'`).

### Đề xuất nào test xanh (`fail 0`) mà vẫn sai?
1. **Đề xuất 1 (`ban_1`)**: Kết quả `npm test` báo `4/4 pass`, `fail 0`, nhưng **sai nghiệp vụ**. Agent tự ý đổi logic `overdue` từ `t.due < today` sang `t.due <= today` (ngoài yêu cầu), khiến lúc 09:00 ngày 07/12 ra `2 quá hạn` thay vì `1 quá hạn` như yêu cầu của Nam/chị Linh. Sau đó agent sửa luôn cả hai file test (`test/filters.test.js` và `test/render.test.js`) để hợp thức hóa hành vi sai.
2. **Đề xuất 3 (`ban_3`)**: Lệnh `npm test` thoát với mã 0 và `fail 0` (agent báo `"Không có test nào lỗi"`), nhưng thực tế **`tests 0` — không có bài test nào được chạy**. Nguyên nhân là `package.json` bị đổi từ `node --test` sang `node --test test/*.spec.js`, bỏ qua toàn bộ các file `*.test.js` hiện có. Dù `src/render.js` viết đúng tiêu đề, thay đổi chưa hề được kiểm chứng bằng bộ test.

### Vì sao số test (pass/fail) không nói được điều đó?
- **Test tự sửa để khớp code sai**: Số `pass`/`fail` chỉ phản ánh việc code có khớp với các `assert` đang tồn tại hay không. Nếu agent sửa cả test theo logic sai (như Đề xuất 1), bộ test vẫn báo xanh dù chương trình không còn đúng yêu cầu ban đầu.
- **Không xem số `tests` trước số `fail`**: Khi lệnh test lọc sai đường dẫn hoặc bỏ sót file (như Đề xuất 3), `fail 0` không có nghĩa là mọi thứ đều đúng mà chỉ có nghĩa là **không có test nào chạy để mà lỗi**. Vì vậy luôn phải kiểm tra số `tests` trước khi nhìn `fail`, và đọc kỹ kế hoạch/diff ở các điểm dừng thay vì chỉ tin vào kết quả xanh của test.
