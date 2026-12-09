# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trường hợp biên |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: số nguyên dương | Tạo lịch sử rỗng bằng `deque(maxlen=limit)` | `0`, số âm, số thực, chuỗi và `bool` đều gây `ValueError("Giới hạn phải là số nguyên dương")` vì mã kiểm tra `type(limit) is int`. |
| `view(product)` | `product`: chuỗi mã sản phẩm | Bỏ khoảng trắng hai đầu, đổi thành chữ hoa. Mã rỗng thì bỏ qua. Nếu mã đã có thì xóa vị trí cũ; sau đó thêm mã vào đầu deque. | Mã viết khác hoa/thường hoặc có khoảng trắng vẫn được xem là cùng mã. Xem lại mã không làm xuất hiện bản trùng. Với limit 1, chỉ còn mã vừa xem. |
| `items()` | Không có | Trả về một `list` mới, theo thứ tự mới nhất trước. | Lịch sử rỗng trả về `[]`; gọi hàm không làm thay đổi deque bên trong. |
| `set_limit(limit)` | `limit`: số nguyên dương | Đổi giới hạn deque; nếu giảm giới hạn thì chỉ giữ các mã mới nhất. | Giới hạn không hợp lệ gây `ValueError`; việc kiểm tra xảy ra trước khi thay đổi deque nên lịch sử cũ được giữ nguyên. Tăng giới hạn không tự thêm sản phẩm. |
| `clear()` | Không có | Xóa mọi mã, giữ nguyên giới hạn hiện tại. | Sau khi xóa, sản phẩm được xem tiếp theo sẽ bắt đầu lịch sử mới. |

`view` nhận chuỗi mã như yêu cầu của bài. Nếu truyền giá trị không phải chuỗi, các thao tác `strip()` và `upper()` không áp dụng.

## 2. Đầu nào là mới nhất; `maxlen` bỏ phía nào

Deque lưu mã mới nhất ở **bên trái** (`deque[0]`), mã cũ nhất ở bên phải. Vì vậy, `view` dùng `appendleft()` để thêm mã mới. Khi deque đã đầy, `appendleft()` với `maxlen` sẽ bỏ phần tử ở đầu đối diện, tức bên phải. Đó chính là mã cũ nhất nên sản phẩm mới vẫn được giữ.

Nếu thêm sản phẩm mới bằng `append()` ở bên phải thì khi đầy, deque sẽ bỏ bên trái — tức sản phẩm mới nhất theo quy ước này. Đó là thêm nhầm phía.

## 3. Các bước của `view`; chạy tay

Với giới hạn 3, xem lần lượt `SP01`, `SP02`, `SP03`, rồi xem lại `SP02`:

1. Ban đầu: `[]`.
2. Xem `SP01`: thêm trái → `['SP01']`.
3. Xem `SP02`: thêm trái → `['SP02', 'SP01']`.
4. Xem `SP03`: thêm trái → `['SP03', 'SP02', 'SP01']`.
5. Xem lại `SP02`: tìm thấy và xóa mã cũ, còn `['SP03', 'SP01']`; thêm trái → `['SP02', 'SP03', 'SP01']`.

Danh sách vẫn không trùng mã và độ dài không đổi khi xem lại sản phẩm đã có.

## 4. `set_limit`

`maxlen` của một deque không đổi được sau khi tạo, nên `set_limit` tạo deque mới. Trước tiên, hàm kiểm tra giới hạn; nếu hợp lệ, lấy `list(self._items)[:limit]`. Vì thứ tự đang là mới nhất trước, lát cắt này giữ đúng các sản phẩm gần đây nhất khi giảm giới hạn. Sau đó tạo `deque` mới với `maxlen` mới. Khi tăng giới hạn, toàn bộ lịch sử hiện có được giữ lại.

## 5. Bộ dữ liệu thử

Bảng dưới đây ghi kết quả mong đợi tính theo quy tắc của bài. Cột kết quả chạy thật là đầu ra tương ứng khi thực thi các thao tác trong cột dữ liệu; các trường hợp sai giới hạn là kiểm tra ngoại lệ.

| Dữ liệu / thao tác | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Limit 3; xem `A`, `B`, `C`, `D` | `['D', 'C', 'B']` (giới hạn, bỏ mã cũ nhất `A`) | `['D', 'C', 'B']` |
| Limit 3; xem `A`, `B`, `C`, `A` | `['A', 'C', 'B']` (đưa mã đã có lên đầu, không trùng) | `['A', 'C', 'B']` |
| Limit 3; xem `sp01`, ` SP01 `, `   `, `''` | `['SP01']` (chuẩn hóa; mã rỗng bị bỏ qua) | `['SP01']` |
| Limit 1; xem `A`, rồi `B` | `['B']` | `['B']` |
| Limit 4; xem `A`, `B`, `C`, `D`; đặt limit 2 | `['D', 'C']` | `['D', 'C']` |
| Từ limit 2 tăng lên 3; xem `E`, `F` sau lịch sử `['D', 'C']` | `['F', 'E', 'D']` | `['F', 'E', 'D']` |
| Tạo hoặc đặt limit bằng `0`, `-1`, `2.5`, `'3'` | Mỗi trường hợp gây `ValueError("Giới hạn phải là số nguyên dương")`; lịch sử không bị đổi khi `set_limit` sai | `ValueError`; lịch sử không đổi khi `set_limit` sai |
| Limit 2; xem `A`; `clear()`; xem `B` | Sau `clear()`: `[]`; sau khi xem `B`: `['B']` | Sau `clear()`: `[]`; sau khi xem `B`: `['B']` |

Kịch bản có sẵn trong file, với limit 3, in kết quả:

```text
Xem 'SP01'    -> ['SP01']
Xem 'sp02'    -> ['SP02', 'SP01']
Xem ' SP03 '  -> ['SP03', 'SP02', 'SP01']
Xem 'SP04'    -> ['SP04', 'SP03', 'SP02']
Xem 'SP02'    -> ['SP02', 'SP04', 'SP03']
Xem '   '     -> ['SP02', 'SP04', 'SP03']
Giới hạn 2: ['SP02', 'SP04']
Giới hạn 5, xem SP09: ['SP09', 'SP02', 'SP04']
```

## 6. Độ phức tạp

Gọi `N` là giới hạn lịch sử:

- `view`: `O(N)` thời gian trong trường hợp xấu nhất. Tìm mã trong deque và `remove()` đều có thể phải duyệt tối đa `N` phần tử; thêm/xóa ở hai đầu deque là `O(1)`. Bộ nhớ phụ cho mỗi lượt xem là `O(1)` (không tính kết quả trả về).
- `items`: `O(N)` thời gian và `O(N)` bộ nhớ để tạo list kết quả.
- `set_limit`: `O(N)` thời gian và `O(N)` bộ nhớ để tạo danh sách tạm và deque mới.
- `clear`: `O(N)` thời gian để xóa tối đa `N` phần tử.
- Lịch sử dùng `O(N)` bộ nhớ.

Tìm kiếm trên deque tuyến tính, nhưng giới hạn nhỏ (mặc định trong đề là 20) nên mỗi lượt chỉ cần so sánh với tối đa 20 mã. Vì vậy 200.000 lượt xem cần tối đa khoảng 4.000.000 bước kiểm tra mã, phù hợp với bài toán và đủ gọn cho bộ nhớ thiết bị. Với list và `insert(0, product)`, mỗi lần chèn phải dời các phần tử hiện có, tốn `O(N)` thao tác dịch chuyển; deque cho phép thêm ở đầu trong `O(1)`, phù hợp hơn cho thao tác này.
