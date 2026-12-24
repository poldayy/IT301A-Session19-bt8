# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến

## 1. Chạy tay mã hiện tại

`range(len(ranking))` cho k từ 0 đến n − 1.

| Bảng | k | Cặp được so | Kết quả |
|---|---|---|---|
| Máy chủ A (n = 4) | 0 | (05:30, 250, FT101) và (09:15, 250, FT103) | `250 >= 250` là True, trả `Sai ở vị trí 1: FT101 đứng trước FT103` (báo sai nhầm). Hàm dừng, không xét k = 1, 2, 3 |
| Tuyến một chuyến (n = 1) | 0 | (07:00, 310, FT102) và `ranking[1]` (không tồn tại) | `IndexError: list index out of range` |

## 2. Lỗi báo sai bảng đúng

Dòng `if a[1] >= b[1]:`.

Đặc tả bị hiểu sai ở hai điểm:

- **Cùng giá không phải là vi phạm.** Khi cùng giá phải xét tiếp giờ, giờ sớm đứng trước là đúng.
- **Cùng giá cùng giờ là hợp lệ** (hai xe chạy song song, thứ tự bất kỳ). Chỉ khi chuyến trước *lớn hơn* chuyến sau mới là sai.

## 3. Lỗi IndexError

Dòng `a, b = ranking[k], ranking[k + 1]`, do dòng `for k in range(len(ranking)):` lặp thừa một lần. n chuyến chỉ có n − 1 cặp kề nhau, nên ở k = n − 1 thì `ranking[k + 1]` nằm ngoài list.

Máy chủ B và C không gặp lỗi Python vì hàm `return` trước khi tới k = n − 1: B trả về ở k = 0, C trả về ở k = 1. Lỗi vẫn nằm đó, chỉ chưa bị chạy tới.

## 4. Điều kiện còn thiếu

**Nếu chỉ đổi `>=` thành `>`** (giữ nguyên vòng lặp), chạy trên máy chủ B:

| k | Phép so | Kết quả |
|---|---|---|
| 0 | `250 > 250` | False, bỏ qua cặp sai giờ |
| 1 | `250 > 275` | False |
| 2 | đọc `ranking[3]` | `IndexError` |

Máy chủ B **không còn bị phát hiện** vì điều kiện chỉ so giá, không nhìn tới giờ. Với vòng lặp cũ, hàm dừng bằng `IndexError` (máy chủ A cũng vậy). Nếu sửa cả vòng lặp mà vẫn chỉ so giá, máy chủ B sẽ nhận `Đúng thứ tự`, tức là bảng sai lọt qua.

Điều kiện còn thiếu: **giá bằng nhau và giờ của chuyến trước muộn hơn giờ của chuyến sau** (`a[1] == b[1] and a[0] > b[0]`).

## 5. Điều kiện đúng hai cách

**Cách 1: so sánh tuple** (dùng trong bản sửa)

```python
if (a[1], a[0]) > (b[1], b[0]):
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

**Cách 2: if lồng nhau**

```python
if a[1] > b[1]:
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
if a[1] == b[1]:
    if a[0] > b[0]:
        return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

Chạy tay trên máy chủ B, k = 0, a = (09:15, 250, FT103), b = (05:30, 250, FT101):

| Cách | Các bước | Kết quả |
|---|---|---|
| Tuple | `(250, "09:15") > (250, "05:30")`: giá bằng nhau, xét giờ, `"09:15" > "05:30"` là True | `Sai ở vị trí 1: FT103 đứng trước FT101` |
| If lồng | `250 > 250` False; `250 == 250` True; `"09:15" > "05:30"` True | `Sai ở vị trí 1: FT103 đứng trước FT101` |

Giờ là chuỗi nhưng so sánh đúng vì luôn có dạng `HH:MM` đủ hai chữ số. Nếu máy chủ nào trả `"9:15"` thì phép so chuỗi sẽ sai.

Không so cả tuple `a > b`, vì như vậy giờ thành tiêu chí chính và mã chuyến cũng bị đem so.

## 6. Lỗi và loại bảng bị ảnh hưởng

Bảng này xét từng lỗi trong mã hiện tại. "Thiếu điều kiện giờ" bị `>=` che đi và chỉ lộ ra khi đổi thành `>`.

| Lỗi | Bảng đúng | Bảng sai giờ | Bảng sai giá | Bảng rỗng | Bảng một chuyến |
|---|---|---|---|---|---|
| `>=` | Báo sai nhầm nếu có hai chuyến kề nhau cùng giá | Có báo sai, nhưng sai lý do; vị trí có thể lệch nếu trước đó có cặp cùng giá hợp lệ | Vẫn phát hiện; có thể dừng sớm ở cặp cùng giá hợp lệ | Không | Không |
| Vòng lặp thừa | `IndexError` nếu không cặp nào làm hàm trả về trước | Không lộ ra khi `>=` còn đó (cặp sai giờ cũng cùng giá) | Không lộ ra (hàm trả về trước) | Không (`range(0)` không lặp) | `IndexError` |
| Thiếu điều kiện giờ (sau khi đổi `>`) | Không | Bỏ lọt | Không | Không | Không |

## 7. Độ phức tạp, so với xếp lại

Bảng n chuyến cần nhiều nhất **n − 1** phép so sánh cặp (0 phép nếu bảng rỗng), xảy ra khi bảng đúng hoặc cặp sai nằm ở cuối.

| Cách | Thời gian | Bộ nhớ phụ | Ghi chú |
|---|---|---|---|
| Xét cặp kề nhau | O(n), dừng sớm khi gặp cặp sai | O(1) | Chỉ ra ngay vị trí và hai mã chuyến |
| `sorted` rồi so hai list | O(n log n) trong trường hợp xấu nhất; O(n) nếu bảng vốn đã đúng | O(n) cho list mới | Muốn biết vị trí sai phải duyệt thêm; vị trí lệch đầu tiên có thể không khớp đặc tả |

Nếu dùng `sorted` thì khóa phải là `(giá, giờ)`, không gồm mã chuyến, để hai xe song song giữ nguyên thứ tự.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng rỗng: `[]` | `Đúng thứ tự` | `Đúng thứ tự` |
| Trùng giá và giờ: `[("07:00",310,"FT102"), ("07:00",310,"FT112")]` | `Đúng thứ tự` | `Đúng thứ tự` |
| Sai ở cuối: `[("05:30",250,"FT101"), ("10:00",275,"FT110"), ("09:00",275,"FT111")]` | `Sai ở vị trí 2: FT110 đứng trước FT111` | `Sai ở vị trí 2: FT110 đứng trước FT111` |
| Sai ở đầu: `[("09:15",250,"FT103"), ("05:30",250,"FT101"), ("10:00",275,"FT110")]` | `Sai ở vị trí 1: FT103 đứng trước FT101` | `Sai ở vị trí 1: FT103 đứng trước FT101` |

Chạy `pytest -q`: trước khi sửa 3 test lỗi, 2 test đạt; sau khi sửa cả 5 test đạt.
