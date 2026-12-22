# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Xét list `[75, 129, 99, 149, 199]` (`len(prices) = 5`) với mã gốc (`range(5)` và phép `>=`):

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | `75 >= 129` | `False` (`count = 0`) |
| 1 | `129 >= 99` | `True` (`count = 1`) |
| 2 | `99 >= 149` | `False` (`count = 1`) |
| 3 | `149 >= 199` | `False` (`count = 1`) |
| 4 | `199 >= prices[5]` | **Lỗi `IndexError: list index out of range`** |

## 2. Lỗi với giá bằng nhau

- Mã gốc dùng `if prices[k] >= prices[k + 1]:` nên hai giá bằng nhau liên tiếp vẫn bị tính là một cặp lệch.
- Ví dụ với `[75, 99, 99, 129]`: cặp `(99, 99)` cho kết quả `99 >= 99` là `True` → `count_out_of_order` trả về `1` thay vì `0`, kéo theo `choose_algorithm` gợi ý nhầm sang `"Gần xếp xong: Insertion sort"` thay vì `"Đã xếp: không cần xếp"`.
- Với `[5, 5, 5]`: cả 2 cặp bằng nhau đều bị đếm → `bad = 2 == len(prices) - 1`, bị nhận nhầm là `"Xếp ngược: đảo list"`.
- **Cách sửa:** đổi `>=` thành `>`.

## 3. Lỗi với list một phần tử

- Với `prices = [120]` (`len(prices) = 1`):
  - **Trong `count_out_of_order`:** vòng `range(1)` chạy `k = 0`, truy cập `prices[1]` → gặp lỗi `IndexError`.
  - **Trong `choose_algorithm`:** sau khi sửa `range(len(prices) - 1)`, `bad` trả về `0`, nhưng `len(prices) - 1` cũng bằng `0`. Do `if bad == len(prices) - 1:` đứng **trước** `if bad == 0:`, hàm trả về nhầm `"Xếp ngược: đảo list"` thay vì `"Đã xếp: không cần xếp"`.
- **Cách sửa:** đưa `if bad == 0:` lên kiểm tra **trước** `if bad == len(prices) - 1:`.

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Vòng lặp vượt chỉ số (`range(len(prices))` truy cập `prices[k + 1]`) | `for k in range(len(prices)):` | Mọi list khác rỗng, ví dụ `[75, 129, 99, 149, 199]`, `[120]` |
| Đếm nhầm cặp bằng nhau (`>=` thay vì `>`) | `if prices[k] >= prices[k + 1]:` | `[75, 99, 99, 129]`, `[5, 5, 5]`, `[20, 20]` |
| Kiểm tra xếp ngược trước kiểm tra `bad == 0` | `if bad == len(prices) - 1:` | `[120]` (list 1 phần tử) |

## 5. List xếp ngược

- Khi một list có `n >= 2` phần tử giảm dần nghiêm ngặt (ví dụ `[459, 389, 259, 149, 99]` hoặc `[20, 10]`), **mọi** cặp kề nhau đều có `prices[k] > prices[k + 1]`.
- Vì có `n - 1` cặp kề nhau nên `bad = n - 1 = len(prices) - 1`.
- Sau khi kiểm tra `bad == 0` trước, nhánh `if bad == len(prices) - 1:` nhận diện đúng trường hợp này và gợi ý `"Xếp ngược: đảo list"` (chỉ cần đảo ngược tại chỗ bằng `prices.reverse()` trong $O(n)$, không cần chạy thuật toán sắp xếp $O(n^2)$ hay $O(n \log n)$).

## 6. Chi phí đo trước

- Hàm `count_out_of_order(prices)` duyệt tuần tự 1 lượt qua `n - 1` cặp kề nhau, mỗi cặp thực hiện 1 phép so sánh và 1 phép cộng nếu lệch.
- **Độ phức tạp:** thời gian **$O(n)$**, không gian phụ **$O(1)$**.
- Chi phí đo trước này rất nhẹ và giúp chọn đúng hướng xử lý: tránh sắp xếp lại list đã xếp xong, đảo ngược list xếp ngược chỉ trong $O(n)$, hoặc dùng Insertion sort cho list gần xếp xong.

## 7. Một cặp lệch mà vẫn tốn nhiều

- Số cặp kề nhau sai thứ tự `bad = 1` **không** đảm bảo list chỉ cần 1 bước để xếp lại.
- Ví dụ: `[10, 20, 30, 40, 50, 5]`: chỉ có duy nhất 1 cặp kề nhau lệch là `(50, 5)` nên `count_out_of_order` trả về `1`, nhưng phần tử `5` ở cuối phải dịch chuyển qua toàn bộ `n - 1` phần tử đứng trước để về đầu list.
- Tương tự, một list gồm nhiều đoạn tăng dần nối tiếp bị đẩy lệch nhau vẫn có `bad` nhỏ nhưng số **cặp nghịch thế (inversions)** rất lớn, khiến Insertion sort vẫn tốn gần $O(n^2)$ phép dịch chuyển.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[75, 129, 99, 149, 199]` | `1` \| `"Gần xếp xong: Insertion sort"` | `1` \| `"Gần xếp xong: Insertion sort"` |
| `[459, 389, 259, 149, 99]` | `4` \| `"Xếp ngược: đảo list"` | `4` \| `"Xếp ngược: đảo list"` |
| `[259, 99, 149, 389, 129, 459]` | `2` \| `"Gần xếp xong: Insertion sort"` | `2` \| `"Gần xếp xong: Insertion sort"` |
| `[75, 99, 99, 129]` | `0` \| `"Đã xếp: không cần xếp"` | `0` \| `"Đã xếp: không cần xếp"` |
| `[5, 5, 5]` | `0` \| `"Đã xếp: không cần xếp"` | `0` \| `"Đã xếp: không cần xếp"` |
| `[120]` và `[]` | `0` \| `"Đã xếp: không cần xếp"` | `0` \| `"Đã xếp: không cần xếp"` |
| `[9, 1, 8, 2, 7, 3]` | `3` \| `"Xáo trộn: sorted()"` | `3` \| `"Xáo trộn: sorted()"` |
| `[10, 20]`, `[20, 10]`, `[20, 20]` | `"Đã xếp"`, `"Xếp ngược"`, `"Đã xếp"` | Khớp toàn bộ bài test `pytest` |