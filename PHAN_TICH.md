# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | 75, 129 | 75 >= 129: False, count = 0 |
| 1 | 129, 99 | 129 >= 99: True, count = 1 |
| 2 | 99, 149 | False, count = 1 |
| 3 | 149, 199 | False, count = 1 |
| 4 | 199, prices[5] | IndexError: list index out of range |

## 2. Lỗi với giá bằng nhau

Đề yêu cầu giá bằng nhau không tính là lệch, nhưng >= lại đếm cả cặp bằng nhau.
Sau khi sửa lỗi IndexError, [75, 99, 99, 129] cho kết quả 1 thay vì 0, và [5, 5, 5] cho 2 nên bị gợi ý "Xếp ngược".
Sửa thành > (chỉ đếm khi phần tử trước lớn hơn phần tử sau).

## 3. Lỗi với list một phần tử

Với [120]: len - 1 = 0 và bad = 0 nên bad == len(prices) - 1 đúng ngay, trả về "Xếp ngược: đảo list".
Đúng phải là "Đã xếp: không cần xếp". Cách sửa: kiểm tra bad == 0 trước, rồi mới kiểm tra xếp ngược.
List rỗng thì range rỗng nên không lỗi, nhưng nên giữ thứ tự kiểm tra mới này cho an toàn.

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Vòng lặp chạy quá một phần tử, prices[k + 1] ngoài list | for k in range(len(prices)) (sửa thành len(prices) - 1) | mọi list từ 1 phần tử trở lên, ví dụ [75, 129, 99, 149, 199]; chỉ [] không lỗi |
| Giá bằng nhau bị đếm là lệch | if prices[k] >= prices[k + 1] (sửa thành >) | [75, 99, 99, 129] đếm ra 1; [5, 5, 5] đếm ra 2 |
| Kiểm tra xếp ngược đặt trước kiểm tra đã xếp | if bad == len(prices) - 1 (đưa xuống sau bad == 0) | [120] bị báo "Xếp ngược" |

## 5. List xếp ngược

[459, 389, 259, 149, 99]: mọi cặp kề nhau đều lệch nên bad = 4 = len - 1, được gợi ý "Xếp ngược: đảo list".
Đảo list chỉ tốn O(n), rẻ hơn xếp lại bằng thuật toán so sánh.
Với list hai phần tử [20, 10]: bad = 1 = len - 1 nên cũng là "Xếp ngược", còn [20, 20] có bad = 0 nên là "Đã xếp".

## 6. Chi phí đo trước

Đếm số cặp lệch phải duyệt một lần, tốn n - 1 phép so sánh, tức O(n).
Chi phí này nhỏ so với O(n^2) của Insertion sort ở trường hợp xấu, nên đo trước để chọn cách xếp là đáng.
Nhưng với list đã xếp mà vẫn đi xếp thì chỉ thêm đúng một lần duyệt, và khi list đã xếp thì ta tiết kiệm được cả việc xếp.

## 7. Một cặp lệch mà vẫn tốn nhiều

Số cặp lệch kề nhau không bằng số lần Insertion sort phải dịch phần tử (số nghịch thế).
Ví dụ list [51, 52, ..., 100, 1, 2, ..., 50] chỉ có 1 cặp lệch kề nhau (100 > 1),
nên hàm gợi ý "Gần xếp xong: Insertion sort", nhưng có 2500 nghịch thế nên Insertion sort tốn cỡ n^2 / 4 bước dịch.
Ngược lại [2, 3, ..., 100, 1] cũng chỉ có 1 cặp lệch nhưng chỉ có 99 nghịch thế nên xếp rẻ.
Vì vậy số cặp lệch kề nhau chỉ là một dấu hiệu gần đúng.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [75, 99, 99, 129, 149] | Đã xếp: không cần xếp | Đã xếp: không cần xếp (bad = 0) |
| [75, 129, 99, 149, 199] | Gần xếp xong: Insertion sort | Gần xếp xong: Insertion sort (bad = 1) |
| [459, 389, 259, 149, 99] | Xếp ngược: đảo list | Xếp ngược: đảo list (bad = 4) |
| [259, 99, 149, 389, 129, 459] | bad = 2, Gần xếp xong | bad = 2, Gần xếp xong: Insertion sort |
| [9, 1, 8, 2, 7, 3] | Xáo trộn: sorted() | Xáo trộn: sorted() (bad = 3) |
| [5, 5, 5] | Đã xếp: không cần xếp | Đã xếp: không cần xếp (bad = 0) |
| [120] | Đã xếp: không cần xếp | Đã xếp: không cần xếp |
| [] | Đã xếp: không cần xếp | Đã xếp: không cần xếp |
| [10, 20] | Đã xếp: không cần xếp | Đã xếp: không cần xếp |
| [20, 10] | Xếp ngược: đảo list | Xếp ngược: đảo list |
| [20, 20] | Đã xếp: không cần xếp | Đã xếp: không cần xếp |
