# Phân tích và thiết kế: tốc độ bốc dỡ Gemadept

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Không có | Từng tàu: `<mã> \| <số container> container` | Chưa có tàu: `Lỗi: Chưa có tàu nào` |
| 2. Thêm tàu | `code` (str), `count_text` (str) | `Đã thêm <mã>` | Sai định dạng mã: `Lỗi: Mã tàu phải có dạng GMD và 2 chữ số`<br>Trùng mã: `Lỗi: Mã tàu đã có: <mã>`<br>Container không nguyên 1..5000: `Lỗi: Số container phải là số nguyên từ 1 đến 5000` |
| 3. Chọn giải pháp | `which` (str: `"1"` hoặc `"2"`) | `Đang dùng giải pháp <1\|2>` | Khác `"1"`, `"2"`: `Lỗi: Giải pháp phải là 1 hoặc 2` |
| 4. Tìm tốc độ nhỏ nhất | `hours_text` (str) | Giờ từng tàu + `Tốc độ nhỏ nhất: <s> container/giờ, tổng <h>/<T> giờ` + `Giải pháp <g>: <k> lần kiểm tra` | Sai số giờ (1..10000): `Lỗi: Số giờ phải là số nguyên từ 1 đến 10000`<br>Chưa có tàu: `Lỗi: Chưa có tàu nào`<br>`T < số tàu`: `Lỗi: Không thể xong <n> tàu trong <T> giờ` |
| 5. Đo so sánh | Không có | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| kiểm tra 1 \| kiểm tra 2` với `n = 100, 200, 400` | Không có |
| 6. Thoát | Không có | `Tạm biệt!` rồi dừng | Chọn menu ngoài 1..6: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `ships = make_ships()`, mặc định `solver = min_speed_v2` (giải pháp 2).
2. Lặp vô hạn: in menu -> đọc lựa chọn -> rẽ nhánh `1..6`.
3. Mọi thao tác kiểm tra hợp lệ đều bọc trong `try ... except ValueError`, in `Lỗi: <thông báo>` và quay lại menu (không sập chương trình).
4. Chọn `6`: in `Tạm biệt!` và thoát vòng lặp.

## 3. Hai giải pháp: ý tưởng, tính đơn điệu, mã giả

- **Đoạn tìm kiếm `[1, max_container]`**:
  - Tốc độ nhỏ nhất có nghĩa là `1` container/giờ.
  - Ở tốc độ `s = max_container` (tàu lớn nhất), mọi tàu đều làm xong trong đúng `1` giờ nên tổng giờ = số tàu (nhỏ nhất có thể). Tăng `s` hơn nữa không giảm thêm số giờ.
- **Tính đơn điệu** trên dữ liệu mẫu `[340, 125, 610, 90, 455]`: khi tốc độ `s` tăng, `hours_needed(ships, s)` **giảm dần (không tăng)**:

| Tốc độ `s` | 1 | 50 | 89 | 90 | 100 | 610 |
|---|---|---|---|---|---|---|
| `hours_needed` | 1620 | 35 | 21 | 20 | 19 | 5 |

- **Giải pháp 1 (`min_speed_v1` — Thử lần lượt)**: thử `s = 1, 2, 3, ...` đến khi `hours_needed(ships, s) <= hours`.
  ```text
  kiem_tra_kha_thi(ships, hours)
  s = 1
  trong khi hours_needed(ships, s) > hours:
      s = s + 1
  trả về s
  ```
- **Giải pháp 2 (`min_speed_v2` — Tìm nhị phân trên đáp án)**: nhờ tính đơn điệu, tìm giá trị `s` nhỏ nhất thỏa `hours_needed(ships, s) <= hours` trên `[1, M]` (`M = max container`).
  ```text
  kiem_tra_kha_thi(ships, hours)
  lo = 1; hi = max_container(ships); best = hi
  trong khi lo <= hi:
      mid = (lo + hi) // 2
      nếu hours_needed(ships, mid) <= hours:
          best = mid
          hi = mid - 1   # thử tìm tốc độ nhỏ hơn nữa
      ngược lại:
          lo = mid + 1   # mid quá chậm, tăng tốc độ
  trả về best
  ```

## 4. Giải pháp 2: bất biến, chạy tay 20 giờ

- **Bất biến của `best`**: Tại mọi thời điểm, `best` luôn là tốc độ **nhỏ nhất từng gặp** đã kiểm tra kịp (`hours_needed(ships, best) <= hours`), và mọi tốc độ nhỏ hơn `lo` đều **không kịp**. Khi `lo > hi`, `best` chính là đáp án nhỏ nhất.
- **Chạy tay với `hours = 20`** (`lo = 1, hi = 610, best = 610`):

| Bước | `lo` | `hi` | `mid` | `hours_needed` | Kịp (`<= 20`)? | `best` |
|---|---|---|---|---|---|---|
| 1 | 1 | 610 | 305 | 8 | Có | 305 |
| 2 | 1 | 304 | 152 | 13 | Có | 152 |
| 3 | 1 | 151 | 76 | 24 | Không | 152 |
| 4 | 77 | 151 | 114 | 16 | Có | 114 |
| 5 | 77 | 113 | 95 | 19 | Có | 95 |
| 6 | 77 | 94 | 85 | 22 | Không | 95 |
| 7 | 86 | 94 | 90 | 20 | Có | 90 |
| 8 | 86 | 89 | 87 | 22 | Không | 90 |
| 9 | 88 | 89 | 88 | 21 | Không | 90 |
| 10 | 89 | 89 | 89 | 21 | Không | 90 |

Kết thúc: `lo = 90 > hi = 89` -> trả về **`90` container/giờ**, `10` lần kiểm tra.

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 (Thử tuần tự) | Giải pháp 2 (Tìm nhị phân) |
|---|---|---|
| Tốc độ | Chậm: `O(n * M)` | Rất nhanh: `O(n * log M)` |
| Bộ nhớ | `O(1)` biến phụ | `O(1)` biến phụ |
| Độ dễ đọc | Rất trực quan, 5 dòng | Ngắn gọn, cần hiểu tính đơn điệu |
| Dễ bảo trì | Dễ sửa điều kiện dừng | Cần giữ đúng bất biến `lo, hi, best` |
| Phù hợp bối cảnh | Chỉ hợp dữ liệu nhỏ | Đáp ứng tốt hàng trăm nghìn tàu, `<= 13` lần kiểm tra |

Phiên bản Python, máy đo: `Python 3.15.2` (Windows, đo trực tiếp qua `benchmark()`):

| `n` | Giải pháp 1 (ms) | Giải pháp 2 (ms) | Kiểm tra 1 | Kiểm tra 2 |
|---|---|---|---|---|
| 100 | 13.3 | 0.2 | 894 | 13 |
| 200 | 25.9 | 0.3 | 934 | 12 |
| 400 | 116.8 | 10.3 | 962 | 12 |

## 6. Lựa chọn

Chọn **Giải pháp 2 (Tìm nhị phân trên tốc độ)** làm giải pháp mặc định vì cho cùng kết quả chính xác nhưng số lần quét danh sách giảm từ hàng trăm/nghìn lần xuống tối đa `ceil(log2(5000)) = 13` lần (xử lý 100.000 tàu dưới 3 giây dễ dàng).
