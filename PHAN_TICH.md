# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: `int` | đối tượng có deque rỗng, `maxlen = limit` | Bẫy 5: `0`, `-1`, `2.5`, `"3"` → `ValueError("Giới hạn phải là số nguyên dương")` |
| `view` | `product`: `str` | `None`; mã đã chuẩn hóa (`strip().upper()`) lên đầu danh sách | Bẫy 1: mã đã có thì chuyển lên đầu, không trùng, độ dài không đổi. Bẫy 2: `"sp01"` và `" SP01 "` cùng là `"SP01"`; `""` và `"   "` bị bỏ qua, danh sách không đổi. Bẫy 3: giới hạn 1 thì luôn chỉ còn sản phẩm vừa xem. Bẫy 5: 200.000 lượt xem, giới hạn 20, xong rất nhanh |
| `items` | không | `list[str]`, mới nhất trước; rỗng thì `[]` | Trả bản sao, bên ngoài sửa list không làm đổi lịch sử |
| `set_limit` | `limit`: `int` | `None`; danh sách giữ tối đa `limit` sản phẩm mới nhất | Bẫy 4: giảm 4 → 2 giữ hai sản phẩm mới nhất; tăng lên 3 rồi xem thêm thì dài ra tới 3. Bẫy 5: giá trị sai → `ValueError`, danh sách giữ nguyên |
| `clear` | không | `None`; danh sách rỗng | Giới hạn hiện tại giữ nguyên: xóa rồi xem tiếp thì bắt đầu lại từ đầu với giới hạn đó |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

Đầu **trái** của deque là sản phẩm mới nhất, thêm bằng `appendleft`. Khi deque đầy mà thêm vào một bên, `maxlen` tự bỏ phần tử ở đầu **đối diện**. Ta thêm ở trái nên phần tử bị bỏ là ở bên **phải**, và đó đúng là sản phẩm **cũ nhất**.

Nếu thêm nhầm phía (ví dụ `append` ở bên phải trong khi coi trái là mới nhất) thì `maxlen` sẽ bỏ ở bên trái, tức bỏ đúng sản phẩm **mới nhất** vừa xem. Đó là lỗi ở Lesson 04, mục 4.2. Cách chọn đầu trái còn giúp `items()` chỉ cần `list(deque)`, không phải đảo thứ tự.

## 3. Các bước của view; chạy tay

Các bước khi mã **đã có**:
1. Chuẩn hóa mã bằng `strip()` rồi `upper()`; rỗng thì dừng.
2. `remove(mã)` để gỡ mã khỏi vị trí cũ. Việc gỡ trước giúp deque chưa đầy, nên `maxlen` không bỏ nhầm sản phẩm khác.
3. `appendleft(mã)` đưa mã lên đầu. Không có mã trùng, độ dài không đổi.

Chạy tay ví dụ 2.3 (giới hạn 3, trái = mới nhất):

| Lượt xem | Danh sách sau lượt |
|---|---|
| `SP01` | `['SP01']` |
| `sp02` | `['SP02', 'SP01']` |
| `' SP03 '` | `['SP03', 'SP02', 'SP01']` |
| `SP04` | thêm trái thành 4 phần tử > 3, `maxlen` bỏ `SP01` ở bên phải → `['SP04', 'SP03', 'SP02']` |
| `SP02` | đã có: gỡ `SP02` → `['SP04', 'SP03']`, rồi đưa lên đầu → `['SP02', 'SP04', 'SP03']` |

## 4. set_limit

`maxlen` của deque không đổi được sau khi tạo, nên `set_limit` làm như sau:
1. Kiểm tra `limit` trước (cùng quy tắc với hàm tạo). Sai thì ném `ValueError` ngay, chưa đụng vào danh sách nên danh sách giữ nguyên.
2. Lấy `limit` phần tử đầu của danh sách hiện tại: `list(self._items)[:limit]`. Vì mới nhất ở trái nên đó đúng là các sản phẩm mới nhất.
3. Tạo deque mới `deque(newest, maxlen=limit)` rồi gán lại cho `self._items`.

Giảm 4 → 2 thì giữ hai sản phẩm mới nhất. Tăng thì deque mới có `maxlen` lớn hơn nên các lần xem sau dài thêm tới giới hạn mới.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| Bẫy 1: giới hạn 3, xem A, B, C, A | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| Bẫy 2: giới hạn 3, xem `"sp01"`, `" SP01 "`, `"   "`, `""` | `['SP01']` | `['SP01']` |
| Bẫy 3: giới hạn 1, xem A rồi B | `['B']` | `['B']` |
| Bẫy 4: giới hạn 4, xem A, B, C, D; `set_limit(2)` | `['D', 'C']` | `['D', 'C']` |
| Bẫy 4: tiếp theo `set_limit(3)`, xem E, xem F | `['F', 'E', 'D']` | `['F', 'E', 'D']` |
| Bẫy 5: `RecentlyViewed(0)`, `(-1)`, `(2.5)`, `("3")` | `ValueError` cả bốn | `ValueError("Giới hạn phải là số nguyên dương")` cả bốn |
| Bẫy 5: giới hạn 3, xem A, rồi `set_limit(0)` | `ValueError`, danh sách vẫn `['A']` | `ValueError`, danh sách vẫn `['A']` |
| Bẫy 5: 200.000 lượt xem, giới hạn 20 | xong dưới 2 giây, hai phần tử đầu `['SP49', 'SP48']` | qua test `test_nhieu_luot_xem` (máy em ghi thời gian đo được: ......) |
| `clear`: xem A, `clear()`, xem B | `['B']` | `['B']` |

## 6. Độ phức tạp

N là giới hạn (số sản phẩm tối đa được giữ).

| Phương thức | Big-O thời gian | Lý do |
|---|---|---|
| `view` | O(N) | `in` và `remove` duyệt tối đa N phần tử; `appendleft` và việc `maxlen` bỏ phần tử đều O(1) |
| `items` | O(N) | sao chép N phần tử ra list |
| `set_limit` | O(N) | tạo list và deque mới từ tối đa N phần tử |

Kiểm tra "sản phẩm đã có" tốn tối đa N phép so sánh vì deque không tra cứu nhanh theo giá trị. Vì vậy test có sẵn dùng giới hạn 20 cho 200.000 lượt xem: khoảng 20 phép so sánh mỗi lượt, tổng cỡ 4 triệu phép, đủ nhanh. Chấp nhận được O(N) vì N là giới hạn của mục "xem gần đây" nên rất nhỏ (cỡ 5 đến 20), coi như hằng số nhỏ.

Với list và `insert(0, ...)`: mỗi lượt xem phải dịch toàn bộ phần tử nên tốn O(N) cho riêng thao tác thêm vào đầu, và `pop(0)` để bỏ phần tử cũ cũng O(N). Deque có `appendleft` và `pop` hai đầu đều O(1), `maxlen` lại tự bỏ phần tử cũ, nên code gọn và an toàn hơn. Đó là lý do Lesson 04 khuyên dùng deque.