# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1| |
| 2 | ZM002| 2| |
| 3 | ZM003| 3| |

Vòng lặp dừng khi current ở node nào? Node đó đã được đếm chưa?

## 2. Điều kiện đúng của vòng while trong count
- Đổi while current.next is not None thành while current is not None

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?
- Danh sách rỗng có head = None, nên current = None. Điều kiện cũ phải đọc current.next, tức là None.next, nên báo AttributeError

- Sau khi đổi điều kiện, lỗi không còn: current is not None sai ngay từ đầu, vòng lặp không chạy và hàm trả về 0

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?
- self.head bị dời sau mỗi vòng lặp. Sau find("ZM003"), head trỏ tới node ZM003

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?
- Trong chương trình này, không còn tham chiếu nào tới ZM001: head đã bỏ qua nó, tail chỉ giữ ZM004, và danh sách liên kết đơn không đi ngược được. Vì vậy không còn cách nào đi tới ZM001, ZM002

- ZM002 chỉ được ZM001 trỏ tới, mà ZM001 không còn ai giữ. Với CPython, bộ đếm tham chiếu sẽ giải phóng hai node này gần như ngay lập tức. Ngôn ngữ Python nói chung không bảo đảm thời điểm thu hồi

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?
- Sau lần tìm trước, danh sách chỉ còn ZM003 và ZM004. Lần tìm ZM999 duyệt qua 2 node này, position tăng lên 2, head thành None, rồi hàm chạy return position

- Khi không tìm thấy, find phải trả về None

## 7. Vòng lặp của find viết lại với biến current
position = 0
current = self.head
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None

## 8. Big-O thời gian của count và find, kèm lý do
- count: O(n), luôn phải đi qua đủ n node.
find: O(n) trong trường hợp xấu nhất (bài ở cuối hoặc không có). Tốt nhất là O(1) khi bài ở đầu.

Cả hai chỉ dùng thêm O(1) bộ nhớ