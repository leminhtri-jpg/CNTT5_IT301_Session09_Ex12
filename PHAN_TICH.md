# Phân tích và thiết kế sản phẩm đã xem gần đây

## 1. Đầu vào và đầu ra

| Phương thức | Đầu vào | Trả về và tác dụng |
|---|---|---|
| `RecentlyViewed(limit)` | `limit` là số nguyên dương | Tạo đối tượng có lịch sử rỗng. Giới hạn sai gây `ValueError("Giới hạn phải là số nguyên dương")`. Để dùng mức 20 của ứng dụng, gọi `RecentlyViewed(20)`. |
| `view(product)` | Mã sản phẩm kiểu `str` | Trả `None`. Bỏ khoảng trắng hai đầu, đổi chữ hoa. Mã trống được bỏ qua. Mã đã có được đưa lên đầu. Với giới hạn 1, chỉ còn mã hợp lệ vừa xem. |
| `items()` | Không có tham số ngoài `self` | Trả một `list[str]` mới, từ mới nhất đến cũ nhất. Lịch sử rỗng trả `[]`. Sửa list trả về không ảnh hưởng đến lịch sử. |
| `set_limit(limit)` | Giới hạn mới kiểu `int` dương | Trả `None`. Giảm giới hạn thì giữ các mã mới nhất. Tăng giới hạn thì giữ thứ tự hiện tại và có chỗ cho lượt sau. Giá trị sai gây cùng `ValueError` như khi khởi tạo, lịch sử và giới hạn cũ vẫn còn. |
| `clear()` | Không có tham số ngoài `self` | Trả `None`. Xóa hết mã và giữ giới hạn hiện tại, kể cả khi lịch sử đã rỗng. |

## 2. Đầu mới nhất và cách bỏ mã cũ

Đầu trái của deque chứa mã mới nhất, đầu phải chứa mã cũ nhất.
Khi deque đầy, `appendleft(code)` thêm vào trái và `maxlen` tự bỏ một mã ở phải.
Ví dụ, lịch sử giới hạn 3 đang là `[C, B, A]`. Xem D cho `[D, C, B]`, mã A rời lịch sử.

## 3. Các bước của view và chạy tay

1. Tính `code = product.strip().upper()`. Nếu kết quả rỗng thì dừng.
2. Nếu `code` đã có, xóa bản cũ bằng `remove(code)`. Lúc này đã có chỗ cho chính mã đó, nên việc xem lại không làm mất sản phẩm khác.
3. Dùng `appendleft(code)` để ghi lượt xem mới nhất.

| Lượt xem (giới hạn 3) | Lịch sử sau lượt, mới nhất ở trái |
|---|---|
| `"SP01"` | `[SP01]` |
| `"sp02"` | `[SP02, SP01]` |
| `" SP03 "` | `[SP03, SP02, SP01]` |
| `"SP04"` | `[SP04, SP03, SP02]` |
| `"SP02"` | `[SP02, SP04, SP03]` |
| `"   "` | `[SP02, SP04, SP03]` |

## 4. Đổi giới hạn

Kiểm tra giới hạn trước khi sửa dữ liệu. Điều kiện `type(limit) is int`
và `limit >= 1` cũng loại `True`. Nếu giới hạn bằng giá trị hiện tại thì dừng.

`maxlen` chỉ đọc. Hàm tạo deque mới với `maxlen=limit`.
`islice(self._items, limit)` đọc từ trái, lấy tối đa `limit` mã đầu theo đúng thứ tự.
Ví dụ, giảm `[D, C, B, A]` xuống 2 phải thu được `[D, C]`.
Nếu đưa cả bốn mã vào `deque(cũ, maxlen=2)`, deque sẽ giữ hai mã cuối là `[B, A]`.
Tăng giới hạn sau đó chỉ tạo thêm chỗ cho lượt xem mới.

## 5. Bộ dữ liệu thử

Các chữ A, B, C trong bảng là mã sản phẩm kiểu chuỗi. Mỗi dòng bắt đầu với một lịch sử mới.

| Dữ liệu và thao tác | Kết quả mong đợi | Kết quả chạy thật của bản tham khảo |
|---|---|---|
| Giới hạn 3, xem A, B, C, D | `[D, C, B]` | `[D, C, B]` |
| Giới hạn 3, xem A, B, C, A, A | `[A, C, B]` | `[A, C, B]` |
| Giới hạn 3, xem `"sp01"`, `" SP01 "`, `"   "`, `""` | `[SP01]` | `[SP01]` |
| Giới hạn 1, xem A, B, B | `[B]` | `[B]` |
| Giới hạn 4, xem A, B, C, D. Giảm còn 2, tăng lên 3, rồi xem E, F | `[D, C]` → `[D, C]` → `[F, E, D]` | `[D, C]` → `[D, C]` → `[F, E, D]` |
| Thử `0`, `-1`, `2.5`, `"3"`, `True` khi tạo và khi đổi. Bản dùng để đổi có giới hạn 2, đã xem A, B. Sau các lỗi, xem C | Cả 10 lần báo `ValueError` đúng thông báo mục 1. Trước khi xem C là `[B, A]`, sau đó là `[C, B]` | Đúng cả 10 lỗi và thông báo. `[B, A]` → `[C, B]` |
| Giới hạn 2, xem A, B, gọi `clear()`, rồi xem C, D, E | `[]` → `[E, D]` | `[]` → `[E, D]` |
| Giới hạn 2, xem A, B. Gọi `clear()` trên list do `items()` trả về, rồi đọc lại lịch sử | `[B, A]` | `[B, A]` |
| Giới hạn 20, xem `f"SP{k % 50}"` với `k` từ 0 đến 199.999 | 20 mã, hai mã đầu là `SP49`, `SP48`, dưới 2 giây | 20 mã, hai mã đầu là `SP49`, `SP48`, khoảng 0,087 giây |

Thời gian ở dòng cuối là một lần đo trên Python 3.12.16. Bộ kiểm thử gốc cho kết quả `8 passed`.

## 6. Độ phức tạp và so sánh với list

Gọi `m` là số mã đang lưu, `N` là giới hạn hiện tại và `L` là giới hạn mới.
Luôn có `m <= N`. Bảng coi độ dài mã là hằng số.
Nếu mã đầu vào dài `p` ký tự thì riêng bước chuẩn hóa mất O(p).

| Thao tác | Thời gian | Lý do |
|---|---|---|
| `view` | O(m) xấu nhất, tối đa O(N) | `in` có thể xét hết deque. Nếu đã có, `remove` tìm lại và xóa bản cũ. Thêm ở đầu trái là O(1). |
| `items` | O(m), tối đa O(N) | Chép m mã vào list kết quả, cần O(m) bộ nhớ cho list. |
| `set_limit` | O(m) xấu nhất, tối đa O(N). Nếu giới hạn bằng cũ thì O(1). | Deque mới nhận `min(m, L)` mã. Khi thay deque cũ, việc giải phóng nó có thể phải bỏ m tham chiếu. Bộ nhớ phụ cho deque mới là O(min(m, L)). |

Nếu mã ở vị trí thứ j tính từ 1, phép kiểm tra `in` xét j mã. Khi không thấy thì xét đủ m mã.
Với bản cài này, nếu tìm thấy, `remove` có thể xét lại j mã để xóa.

Trong test 200.000 lượt, 50 mã lặp theo vòng còn lịch sử chỉ giữ 20.
Khi một mã quay lại, mã đó đã rời lịch sử. Mỗi lượt do đó xét tối đa 20 mã,
cả đợt tối đa 4 triệu lượt so sánh để tìm mã.

Với list có m mã, `insert(0, code)` phải dịch m tham chiếu khi thêm mã mới.
Với deque, `appendleft` và bỏ mã cũ ở đầu đối diện đều O(1).
Cả hai cách vẫn có trường hợp O(N) để tìm mã trùng.
Deque tiết kiệm phần dịch ở đầu, và với N nhỏ, chi phí dò mã cũng nhỏ.