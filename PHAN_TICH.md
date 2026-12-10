# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau lần `enqueue("TK101")`:

```text
head, tail
    |
  [TK101] -> None
```

Sau lần `enqueue("TK102")`, `tail` vẫn trỏ tới TK101:

```text
head, tail
    |
  [TK101] -> [TK102] -> None
```

Sau lần `enqueue("TK103")`, lệnh `tail.next = node` ghi đè liên kết từ TK101 tới TK102:

```text
head, tail
    |
  [TK101] -> [TK103] -> None

  [TK102] -> None
```

`head` và `tail` vẫn cùng trỏ tới TK101; TK102 bị tách khỏi chuỗi bắt đầu từ `head`. `_size` vẫn là 3 nhưng chỉ còn hai node có thể duyệt từ `head`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Trong `enqueue`, sau khi nối node mới vào cuối, phải cập nhật `self.tail = node`. Khi hàng rỗng, đặt `head` tới node mới; sau đó cũng cập nhật `tail` tới node mới.

Sau khi sửa `enqueue`, `tail` trỏ tới TK103. `peek()` hiện tại trả về `self.tail.value`, nên trả về TK103, trong khi đơn cần đóng gói tiếp theo nằm ở đầu hàng. Sửa `peek()` để trả về `self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi đã sửa `enqueue` và `peek`, nhưng chưa sửa `dequeue`, trạng thái lần lượt là:

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau 3 enqueue | TK101 | TK103 | TK101 -> TK102 -> TK103 -> None |
| Dequeue TK101 | TK102 | TK103 | TK102 -> TK103 -> None |
| Dequeue TK102 | TK103 | TK103 | TK103 -> None |
| Dequeue TK103 | None | TK103 | head rỗng, tail còn trỏ TK103 |
| Enqueue TK104 | None | TK104 | TK104 không truy cập được từ head |

Khi enqueue TK104, `tail` cũ vẫn khác None nên node mới được gắn vào sau TK103. Nhưng `head` đã là None, vì vậy TK104 không nằm trong chuỗi có thể đi tới từ `head`. TK105 sau đó cũng được nối vào chuỗi bị tách này.

## 4. Sửa dequeue; tail is None

Sau khi cập nhật `head = self.head.next` và giảm `_size`, nếu `head is None` thì phải cập nhật thêm `self.tail = None`.

`enqueue` dựa vào `tail is None` để nhận biết hàng rỗng vì khi hàng rỗng, cả `head` và `tail` phải cùng là None. Nếu `tail` còn giữ node cũ, đơn mới sẽ bị nối vào chuỗi không còn truy cập được từ `head`.

Test kiểm tra `q.tail is None` ngay sau khi lấy hết để xác nhận invariant của hàng đợi đã đúng, không chỉ xác nhận giá trị `dequeue()` trả về. Nếu tail chưa được đặt về None, lần enqueue tiếp theo có thể làm đơn mới bị mất khỏi đầu hàng.

## 5. Big-O; nếu không có tail

| Thao tác | Big-O | Lý do |
|---|---|---|
| `enqueue` | O(1) | Nối node sau `tail` và cập nhật `tail`, không duyệt chuỗi. |
| `dequeue` | O(1) | Lấy node tại `head` và cập nhật `head`. |
| `peek` | O(1) | Đọc giá trị tại `head`. |
| `size` | O(1) | Trả về thuộc tính `_size`. |

Nếu không có `tail`, `enqueue` phải đi từ `head` qua các node để tìm node cuối, nên tốn O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng có 1 đơn: enqueue A, peek, dequeue | `peek()` trả A; `dequeue()` trả A; hàng rỗng, `head` và `tail` là None | Đạt |
| Lấy hết rồi thêm lại: enqueue A, dequeue A, enqueue X và Y | `dequeue()` lần lượt trả X, Y; cuối cùng `head` và `tail` là None | Đạt |
| Peek khi rỗng | Báo `IndexError("hàng đợi rỗng")` | Đạt |
| Thêm xen kẽ lấy: enqueue A, enqueue B, dequeue, enqueue C | Lấy A trước; `peek()` là B; sau đó lấy B rồi C | Đạt |
