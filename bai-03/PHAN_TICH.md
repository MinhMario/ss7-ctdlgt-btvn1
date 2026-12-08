# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Không cần nhập | In từng đơn `<i>. <mã> \| <trạng thái> \| <tiền>`, cuối cùng `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2. Nhận đơn | Mã đơn (`str`), số tiền (`str`) | `Đã nhận đơn <MÃ> (<tiền>).` | Mã sai dạng `PC` + 4 chữ số: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`; tiền sai: `Lỗi: Số tiền phải là số nguyên dương` (danh sách giữ nguyên) |
| 3. Hủy đơn | Mã đơn (`str`) | `Đã hủy <k> đơn.` (chuyển mọi đơn cùng mã đang `"MOI"` sang `"HUY"`) | Không có đơn đang chờ (không tồn tại hoặc đã hủy): `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4. Dọn danh sách | Lựa chọn menu phụ (`1`, `2`, `3`) | `1`: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`; `2`: `Đã gộp <k> đơn trùng. Còn <n> đơn.`; `3`: `Đã đảo thứ tự danh sách.` | Danh sách rỗng/1 đơn không báo lỗi; gộp chỉ gộp đơn trùng **liền nhau** (`A, B, A` giữ nguyên); 200.000 đơn xong dưới 2 giây; menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | Lựa chọn (`str`) | Thực hiện chức năng tương ứng; chọn `5` in `Đã chốt danh sách đơn. Tạm biệt!` và thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách 9 đơn mẫu bằng `orders = make_orders()`.
2. Lặp vô hạn hiển thị menu chính và đọc lựa chọn (`1`–`5`):
   - `1`: Gọi `show_orders(orders)` để in danh sách đơn hoặc `Chưa có đơn nào.`.
   - `2`: Nhập mã đơn và số tiền; gọi `add_order(orders, code, amount_text)` trong `try/except ValueError`.
   - `3`: Nhập mã đơn; gọi `cancel_order(orders, code)` trong `try/except ValueError`.
   - `4`: Gọi `clean_menu(orders)` hiển thị menu phụ (`1` `drop_cancelled`, `2` `merge_duplicates`, `3` `reverse_in_place`).
   - `5`: In `Đã chốt danh sách đơn. Tạm biệt!` và thoát vòng lặp.
   - Khác: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`

## 3. Chạy tay `compact` trên 9 đơn mẫu

Danh sách mẫu ban đầu:
`[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]`

| Chỉ số đọc (`read_idx`) | Đơn đọc | Chỉ số ghi (`write_idx`) sau bước | Danh sách mã sau bước | Tổng số lần gán |
|---|---|---|---|---|
| `0` | `PC1001` (MOI) | `1` (không đổi chỗ vì `read == write`) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `0` |
| `1` | `PC1002` (HUY) | `1` (bỏ qua) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `0` |
| `2` | `PC1003` (MOI) | `2` (đổi chỗ ô `1` và `2`) | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `2` |
| `3` | `PC1003` (MOI) | `3` (đổi chỗ ô `2` và `3`) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | `4` |
| `4` | `PC1004` (HUY) | `3` (bỏ qua) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | `4` |
| `5` | `PC1005` (MOI) | `4` (đổi chỗ ô `3` và `5`) | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` | `6` |
| `6` | `PC1005` (MOI) | `5` (đổi chỗ ô `4` và `6`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` | `8` |
| `7` | `PC1005` (MOI) | `6` (đổi chỗ ô `5` và `7`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` | `10` |
| `8` | `PC1006` (MOI) | `7` (đổi chỗ ô `6` và `8`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` | `12` |

Kết quả `compact(orders)` trả về **`(7, 12)`**: 7 đơn `"MOI"` ở đầu đúng thứ tự nhận, 2 đơn `"HUY"` (`PC1002`, `PC1004`) ở cuối, tổng 12 lần gán phần tử.

## 4. `remove` trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch (trên `n` đơn, `k` đơn hủy) | Big-O thời gian |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa ở giữa phải dịch toàn bộ phần tử phía sau sang trái (`O(n)`), lặp `k` lần -> khoảng `O(n * k)` (với `k = n/2` là `~ n^2 / 4`) | `O(n^2)` |
| Dồn tại chỗ (hai chỉ số) | Không dịch từng bước; mỗi đơn hợp lệ chỉ ghi đúng 1 lần -> tối đa `n` lần gán | `O(n)` |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được:**
- Vì phần bị cắt nằm **ở cuối danh sách**, Python **không phải dịch chuyển bất kỳ phần tử nào phía sau**, chỉ giảm độ dài list và giải phóng tham chiếu của `n - k` phần tử thừa đúng **một lần duy nhất** sau vòng lặp.
- Chi phí `O(n - k)` cộng với vòng duyệt `O(n)` vẫn giữ nguyên độ phức tạp tổng thể là **`O(n)`** (chạy 200.000 đơn trong vài chục mili-giây).
