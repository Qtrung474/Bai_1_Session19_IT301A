# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

Ban đầu gán `result = schedules[0]` tức là `['05:30', '09:15', '22:00']` (bến Miền Đông).
Với 3 bến, `len(schedules) = 3` nên `range(1, 3 - 1)` là `range(1, 2)`, vòng lặp chỉ chạy đúng 1 lần với `k = 1`:

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
| 1 | `['05:30', '09:15', '22:00']` và `['06:00', '13:00']` | `['05:30', '06:00', '09:15', '13:00', '22:00']` |

Bến không bao giờ được trộn là bến cuối cùng (`schedules[2]`, tức văn phòng An Sương `['07:00', '10:30', '23:00']`). Lý do là `range(1, len(schedules) - 1)` dừng trước giá trị `len(schedules) - 1`, nên chỉ số cuối cùng luôn bị bỏ qua.

## 2. Các giá trị k theo số bến

Với `range(1, len(schedules) - 1)`:

- 1 bến (`len = 1`): `range(1, 0)` không có giá trị `k` nào (vòng lặp không chạy).
- 2 bến (`len = 2`): `range(1, 1)` không có giá trị `k` nào (vòng lặp không chạy).
- 3 bến (`len = 3`): `range(1, 2)` thì `k` nhận giá trị `1`.
- 4 bến (`len = 4`): `range(1, 3)` thì `k` nhận các giá trị `1, 2`.

## 3. Lỗi làm đổi lịch gốc

Khi chỉ có 1 bến, dòng `result = schedules[0]` chỉ gán biến `result` trỏ chung tới chính list của bến đó (`only`), không tạo ra list mới. Sau đó vòng `for` không chạy lần nào nên hàm trả về luôn `only`. Lúc bảng điện tử gọi `board.append("21:00")` thì list gốc `only` cũng bị thêm `"21:00"`.

Khi có từ 2 bến trở lên (nếu vòng lặp có chạy gọi `merge`), hàm `merge` luôn tạo một list mới để chứa kết quả rồi trả về, không đụng vào hai list đầu vào, nên lịch gốc của các bến không bị đổi.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng gây ra `IndexError` vào ngày nghỉ lễ (`schedules = []`) là dòng `result = schedules[0]`, vì list rỗng không có phần tử ở vị trí 0.

Giá trị khởi đầu đúng cho `result` là list rỗng `[]`, và duyệt qua toàn bộ các bến trong `schedules` để trộn dần (`for schedule in schedules: result = merge(result, schedule)`). Làm vậy cả ba lỗi cùng hết vì:

- Khi `schedules` rỗng, vòng lặp không chạy và hàm trả về `[]`, không bị `IndexError`.
- Khi chỉ có 1 bến, `merge([], only)` vẫn chạy và tạo ra một list mới chứa các phần tử của `only`, không bị trỏ chung list gốc.
- Khi có nhiều bến, vòng lặp duyệt từ bến đầu tới hết bến cuối nên không bỏ sót bến nào.

## 5. Các lần gọi merge sau khi sửa

Với ba bến trong kịch bản (`mien_dong = ['05:30', '09:15', '22:00']`, `mien_tay = ['06:00', '13:00']`, `an_suong = ['07:00', '10:30', '23:00']`):

- Lần 1: `merge([], ['05:30', '09:15', '22:00'])`
  - Kết quả: `['05:30', '09:15', '22:00']`
  - Số phép so sánh: 0 (vì list bên trái rỗng, vòng `while` không chạy).
- Lần 2: `merge(['05:30', '09:15', '22:00'], ['06:00', '13:00'])`
  - Kết quả: `['05:30', '06:00', '09:15', '13:00', '22:00']`
  - Số phép so sánh: 4 (`05:30 <= 06:00`, `09:15 <= 06:00`, `09:15 <= 13:00`, `22:00 <= 13:00`).
- Lần 3: `merge(['05:30', '06:00', '09:15', '13:00', '22:00'], ['07:00', '10:30', '23:00'])`
  - Kết quả: `['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00']`
  - Số phép so sánh: 7 (`05:30 <= 07:00`, `06:00 <= 07:00`, `09:15 <= 07:00`, `09:15 <= 10:30`, `13:00 <= 10:30`, `13:00 <= 23:00`, `22:00 <= 23:00`).

Tổng cộng qua 3 lần gọi `merge` là 11 phép so sánh.

## 6. Số phép so sánh của trộn lần lượt

Khi trộn hai list có độ dài `a` và `b` (cả hai khác rỗng), vòng `while` tốn nhiều nhất `a + b - 1` phép so sánh.

Với `k` bến, mỗi bến `m` chuyến:

- Trộn `[]` với bến 1 (`m` chuyến): 0 phép so sánh.
- Trộn `result` (`m` chuyến) với bến 2 (`m` chuyến): nhiều nhất `2m - 1` phép so sánh.
- Trộn `result` (`2m` chuyến) với bến 3 (`m` chuyến): nhiều nhất `3m - 1` phép so sánh.
- Cứ như vậy tới bến thứ `k`: nhiều nhất `km - 1` phép so sánh.

Tổng số phép so sánh nhiều nhất là:
`(2m - 1) + (3m - 1) + ... + (km - 1) = m * (k * (k + 1) / 2 - 1) - (k - 1)` (độ phức tạp O(k^2 * m)).

Thay số:

- Với `k = 3, m = 50`: `(2*50 - 1) + (3*50 - 1) = 99 + 149 = 248` phép so sánh.
- Với `k = 30, m = 50`: `50 * (30 * 31 / 2 - 1) - (30 - 1) = 50 * 464 - 29 = 23171` phép so sánh.

## 7. So với nối rồi Merge sort

Đặt tổng số chuyến của tất cả các bến là `n = k * m`.

- Bước nối mọi list thành một list chung dài `n` tốn O(n).
- Bước gọi Merge sort trên list dài `n` tốn O(n log n).
- Tổng độ phức tạp của cách này là O(n log n), tức O(km log(km)).

So với trộn lần lượt tốn O(k * n) = O(k^2 * m):

- Khi số bến `k` nhỏ (như `k = 2` hay `k = 3`), trộn lần lượt ít phép so sánh hơn vì tận dụng sẵn việc từng bến đã được xếp tăng dần (ví dụ `k = 3, m = 50` trộn lần lượt tối đa 248 phép so sánh, ít hơn nhiều so với Merge sort cả 150 chuyến).
- Khi số bến `k` lớn (lớn hơn nhiều so với log2(km), ví dụ từ vài chục bến trở lên như `k = 30, m = 50`), trộn lần lượt phải duyệt đi duyệt lại phần đầu `result` ngày càng dài nên tốn tăng theo k^2, lúc này nối hết lại rồi dùng Merge sort sẽ nhanh hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` (không bến) | `[]` | `[]` |
| `[['08:00', '20:00']]` (một bến) | `['08:00', '20:00']` | `['08:00', '20:00']` |
| `[['06:00', '12:00'], ['05:00', '09:00']]` (hai bến) | `['05:00', '06:00', '09:00', '12:00']` | `['05:00', '06:00', '09:00', '12:00']` |
| `[['05:30', '09:00'], [], ['07:00', '10:00']]` (có bến rỗng ở giữa) | `['05:30', '07:00', '09:00', '10:00']` | `['05:30', '07:00', '09:00', '10:00']` |
