# Phân tích và thiết kế chế độ “Phát ngược”

## 1. Đầu vào và đầu ra

| Hàm | Đầu vào | Trả về | Danh sách gốc sau khi gọi |
|---|---|---|---|
| `reversed_copy(playlist)` | Đối tượng `Playlist`. | Một `Playlist` mới chứa các bài theo thứ tự ngược. | Giữ nguyên thứ tự và các node. |
| `reverse_in_place(playlist)` | Đối tượng `Playlist`. | `None`. | Đổi thứ tự các node cũ. Cập nhật `head` và `tail`, giữ nguyên `size`. |

| Bẫy trong đề | `reversed_copy` | `reverse_in_place` |
|---|---|---|
| Bản xem trước bị dính vào bản gốc | Các node của bản xem trước được tạo riêng. Thêm bài vào danh sách nào thì chỉ danh sách đó thay đổi. | Đảo ngay trên danh sách đang dùng. |
| Đảo tại chỗ lại tạo node mới | Tạo một node mới cho mỗi bài để làm bản sao. | Dùng lại chính các node đang có và đổi liên kết `next`. |
| Quên cập nhật `tail` | Node chép đầu tiên là bài cuối của bản đảo. Thêm bài mới nối sau node này. | Node đầu cũ thành `tail` và có `next = None`. |
| Danh sách trống hoặc có một bài | Trả một danh sách trống mới hoặc một danh sách mới có đúng một node. | Danh sách trống vẫn có `head = tail = None`. Một bài thì `head` và `tail` cùng trỏ vào node đó. |
| Mất phần sau khi đổi liên kết | Duyệt bằng liên kết của danh sách gốc. | Lưu node kế tiếp trước khi đổi `next`. Đảo hai lần cho lại thứ tự cũ. |

## 2. Giải pháp 1 — Tạo bản đảo

Duyệt danh sách gốc từ đầu đến cuối. Với mỗi bài, tạo một node mới rồi đặt vào đầu bản sao. Node chép đầu tiên sẽ nằm cuối bản sao, còn mỗi node chép sau đứng trước các node đã chép.

```text
Gốc:     ZM001 → ZM002 → ZM003 → ZM004 → None

Chép ZM001: ZM001 → None
Chép ZM002: ZM002 → ZM001 → None
Chép ZM003: ZM003 → ZM002 → ZM001 → None
Chép ZM004: ZM004 → ZM003 → ZM002 → ZM001 → None
```

```text
Tạo bản đảo rỗng
Bắt đầu từ đầu danh sách gốc
Khi còn node để chép
    Tạo node mới mang mã bài của node đang đọc
    Cho node mới trỏ vào đầu bản đảo, rồi cập nhật đầu bản đảo
    Nếu đây là node mới đầu tiên thì đặt nó làm cuối bản đảo
    Tăng số bài của bản đảo
    Chuyển sang node kế tiếp trong danh sách gốc
Trả bản đảo
```

## 3. Giải pháp 2 — Đảo tại chỗ

Dùng `truoc` để nhớ phần đã đảo và `hien_tai` để chỉ node đang xử lý. Mỗi lượt lưu `ke_tiep` trước, rồi cho node hiện tại trỏ về node trước. Cuối cùng, node đầu cũ thành cuối mới và node cuối cũ thành đầu mới.

```text
Trước:          ZM001 → ZM002 → ZM003 → ZM004 → None
Sau lượt đầu:   ZM001 → None     ZM002 → ZM003 → ZM004 → None
Sau khi đảo:    ZM004 → ZM003 → ZM002 → ZM001 → None
                head                        tail
```

```text
Đặt truoc bằng None, hien_tai bằng đầu danh sách
Khi hien_tai còn trỏ vào một node
    Lưu node đứng sau vào ke_tiep
    Cho hien_tai.next trỏ vào truoc
    Chuyển truoc sang hien_tai
    Chuyển hien_tai sang ke_tiep
Đặt tail thành head cũ
Đặt head thành truoc
```

## 4. So sánh

| Tiêu chí | Tạo bản đảo | Đảo tại chỗ |
|---|---|---|
| Thời gian | `O(n)`, đọc mỗi node một lần. | `O(n)`, đổi liên kết của mỗi node một lần. |
| Bộ nhớ dùng thêm | `O(n)`, gồm các node của bản sao. | `O(1)`, chỉ dùng vài biến để giữ node. |
| Danh sách gốc | Giữ nguyên thứ tự và các node. | Đổi thứ tự của các node cũ. |
| Dễ đọc, dễ bảo trì | Chỉ đọc danh sách gốc. Cần cập nhật đúng đầu, cuối và số bài của bản sao. | Cần nhớ thứ tự lưu node kế tiếp rồi mới đổi liên kết. |
| Phù hợp bối cảnh | Cho phép xem thứ tự mới trước khi quyết định. | Phù hợp khi đã muốn đổi thứ tự và cần tiết kiệm bộ nhớ. |

- Nút **Xem trước** dùng `reversed_copy` vì người nghe có thể xem danh sách đảo mà danh sách đang phát vẫn giữ nguyên.
- Nút **Áp dụng** dùng `reverse_in_place` vì người nghe muốn đổi ngay danh sách đang phát, và cách này chỉ dùng vài biến dù danh sách dài.
- Với **10.000 bài**, cách tạo bản đảo tạo thêm **10.000 node**. Cách đảo tại chỗ tạo thêm **0 node**.

## 5. Chạy tay đảo tại chỗ

Trong bảng, A là ZM001, B là ZM002 và C là ZM003.

| Sau lượt | `truoc` | `hien_tai` | `ke_tiep` đã lưu | Liên kết hiện tại |
|---|---|---|---|---|
| Trước vòng lặp | `None` | A | Chưa gán | A → B → C → None |
| 1 | A | B | B | A → None và B → C → None |
| 2 | B | C | C | B → A → None và C → None |
| 3 | C | `None` | `None` | C → B → A → None |

Trong vòng lặp, `head` vẫn giữ A để dùng làm `tail` sau khi đảo. Khi vòng lặp kết thúc, đặt `tail` thành A rồi đặt `head` thành C. Danh sách vẫn có 3 bài.
