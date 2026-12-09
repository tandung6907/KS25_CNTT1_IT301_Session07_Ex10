# Phân tích và thiết kế: lịch sử "Nghe gần đây"

## 1. Input / Output

| Chức năng | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `record(code, title)` | `code`, `title`: chuỗi | Bài mới: `"Đã ghi: MÃ - TÊN"` | Chuẩn hóa mã viết hoa, bỏ khoảng trắng; nghe lại bài cũ: `"Đã đưa lên đầu: ..."`; bài đã ở đầu: `"Bài MÃ đang ở đầu lịch sử."`; vượt `limit`: thêm thông báo bỏ bài cũ nhất. |
| `remove_song(code)` | `code`: chuỗi | `"Đã xóa khỏi lịch sử: MÃ - TÊN"` | Không tìm thấy: `"Không tìm thấy bài MÃ trong lịch sử."`; mã được chuẩn hóa trước khi tìm. |
| `to_lines()` | Không có | List đánh số từ bài mới nhất đến cũ nhất | Rỗng: `["Chưa có lịch sử nghe."]`. |
| `to_lines_oldest_first()` | Không có | List đánh số từ bài cũ nhất đến mới nhất | Rỗng: `["Chưa có lịch sử nghe."]`. |

## 2. Giải pháp

Cách tổ chức mã để không lặp các đoạn sửa liên kết:

Hình vẽ bốn trường hợp gỡ node và các liên kết phải sửa:

| Trường hợp | Liên kết phải sửa |
|---|---|
| Node ở đầu: `head <-> X <-> B` | `head = B`, `B.prev = None`; bỏ `X.prev`, `X.next`. |
| Node ở giữa: `A <-> X <-> B` | `A.next = B`, `B.prev = A`; bỏ `X.prev`, `X.next`. |
| Node ở cuối: `A <-> X = tail` | `A.next = None`, `tail = A`; bỏ `X.prev`, `X.next`. |
| Node duy nhất: `head = tail = X` | `head = tail = None`; bỏ `X.prev`, `X.next`. |

Mỗi lần gỡ đều giảm `size` một lần. Cài đặt dùng `_detach(node)` cho cả `record` và `remove_song`; `_insert_front(node)` dùng chung cho bài mới và bài nghe lại.

## 3. Mã giả của record (đủ bốn nhánh)

1. Chuẩn hóa `code` thành chữ hoa, bỏ khoảng trắng hai đầu; bỏ khoảng trắng hai đầu của `title`. Tìm node theo mã.
2. **Đang ở đầu:** trả `"Bài MÃ đang ở đầu lịch sử."`, không đổi danh sách.
3. **Nghe lại node cũ:** tháo chính node đó, chèn lên đầu; trả `"Đã đưa lên đầu: ..."`; `size` giữ nguyên.
4. **Bài mới:** tạo node, chèn lên đầu. Nếu `size > limit`, tháo `tail` và trả thông báo có bài cũ nhất bị bỏ; nếu không, trả thông báo đã ghi.

## 4. Big-O thời gian (n là số bài trong lịch sử)

| Chức năng | Big-O | Lý do |
|---|---|---|
| `record` | O(n) | Tìm mã là O(n); tháo, chèn đầu và bỏ `tail` (nếu cần) đều O(1). |
| `remove_song` | O(n) | Tìm node O(n), tháo node O(1). |
| `to_lines` | O(n) | Duyệt từ `head` qua từng node. |
| `to_lines_oldest_first` | O(n) | Duyệt từ `tail` qua từng node. |

Trong `record`: bước O(n) là tìm node theo mã; các bước O(1) là tháo node, chèn đầu và bỏ node ở `tail`.
