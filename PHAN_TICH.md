# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

- `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`
- `prefix  = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`
- Với "ngày 3 đến 5", mã hiện tại tính `prefix[5] - prefix[3] = 266 - 131 = 135`.
- Thực chất nó cộng `revenue[3:5]` (ngày 4 và ngày 5: `60 + 75 = 135`), bỏ sót ngày 3 (`51`).

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` | `prefix[5] - prefix[2]` |
| ngày first_day đến last_day | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- Mã cũ tính `prefix[d] - prefix[d] = 0` nên mọi khoảng một ngày đều ra `0`.
- Sau khi sửa, `period_total(prefix, 1, 1)` tính `prefix[1] - prefix[0] = 42 - 0 = 42`.

## 4. Không truy cập ngoài mảng

- `prefix` có độ dài `n + 1` (chỉ số hợp lệ `0..n`).
- Với `1 <= first_day <= last_day <= n`, ta có `0 <= first_day - 1 <= n - 1` và `1 <= last_day <= n`, nên cả `prefix[last_day]` và `prefix[first_day - 1]` luôn nằm trong mảng.
- Khi `first_day = 1`, phần tử được trừ là `prefix[0] = 0`.

## 5. Vì sao chậm

- Dòng `prefix = build_prefix(revenue)` nằm **bên trong** vòng lặp `for first_day, last_day in queries:`.
- Với `n = 20.000` ngày và `q = 20.000` câu hỏi:
  - Trước khi sửa: khoảng `20.000 × 20.000 = 400.000.000` phép cộng.
  - Sau khi sửa (dựng `prefix` 1 lần trước vòng lặp): chỉ còn `20.000` phép cộng để dựng và `20.000` phép trừ để trả lời.

## 6. Khi dữ liệu thay đổi

- Nếu doanh thu của một ngày bị sửa sau khi đã dựng `prefix`, mọi phần tử `prefix[k]` từ ngày đó trở về sau sẽ lỗi thời và trả về kết quả sai cho tới khi dựng lại mảng cộng dồn.

## 7. Độ phức tạp trước và sau khi sửa

- Trước khi sửa: `O(q · n)`.
- Sau khi sửa: `O(n + q)` (dựng `O(n)`, mỗi câu hỏi `O(1)`).

## 8. Bộ dữ liệu thử

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu `(1, 1)` | `42` | `Ngày 1 đến 1: 42 triệu đồng` |
| Một ngày cuối `(10, 10)` | `63` | `Ngày 10 đến 10: 63 triệu đồng` |
| Cả kỳ `(1, 10)` | `550` | `Ngày 1 đến 10: 550 triệu đồng` |
| Hai ngày liền nhau `(3, 4)` | `51 + 60 = 111` | `Ngày 3 đến 4: 111 triệu đồng` |
| Danh sách câu hỏi rỗng `[]` | `[]` | `[]` |
