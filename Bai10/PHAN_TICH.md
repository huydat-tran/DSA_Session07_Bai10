# Phân tích và thiết kế: chốt ca KiotViet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem danh mục | Không | Mã hàng, tên, tồn đầu ca | Không có |
| Ghi giao dịch | Mã hàng (str), số lượng (str) | Đã ghi giao dịch thành công | Lỗi: Mã hàng phải gồm 4 chữ số; Lỗi: Số lượng phải là số nguyên dương |
| Chốt ca | Không | Tồn cuối từng mặt hàng, giao dịch bị từ chối | Không có |
| Benchmark | Không | Thời gian bản cũ và bản mới | Không có |
| Thoát | Không | Đã chốt sổ. Tạm biệt! | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Phân tích close_slow

| Nội dung | Kết quả theo n, m | Lý do |
|---|---|---|
| Số lần so sánh mã | n × m | Mỗi giao dịch duyệt toàn bộ danh mục |
| Big-O thời gian | O(n × m) | Hai vòng lặp lồng nhau |
| Bộ nhớ phụ | O(n + m) | Lưu tồn kho và danh sách giao dịch bị từ chối |

## 3. Thiết kế close_fast và số đo

Dựa vào điều gì của mã hàng:

- Mã hàng là số nguyên trong khoảng 0–9999.
- Dùng danh sách 10.000 phần tử để ánh xạ trực tiếp mã hàng đến tồn kho.
- Đánh dấu mã không tồn tại bằng `-1`.
- Thời gian: O(10.000 + n + m).
- Bộ nhớ phụ: O(10.000).

Phiên bản Python, máy đo:

- Python: (điền kết quả `python --version`)
- Máy: Dell Precision 7520, Windows 10 Pro.

| n | Bản cũ (ms) | Bản mới (ms) |
|---|---|---|
| 500 | 48.270 | 0.410 |
| 1.000 | 178.110 | 0.560 |
| 2.000 | 922.140 | 2.040 |

## Nghiên cứu mở rộng

**Địa chỉ trực tiếp dùng được khi:**

- Miền giá trị khóa nhỏ, xác định trước.
- Khóa có thể dùng trực tiếp làm chỉ số mảng.
- Chấp nhận dành bộ nhớ cho toàn bộ miền giá trị.

**Mã vạch 13 chữ số cần bao nhiêu bộ nhớ:**

- Có 10¹³ giá trị mã khác nhau.
- Nếu mỗi vị trí dùng 8 byte: cần khoảng 80 TB bộ nhớ (chưa tính chi phí phụ).

**Ý tưởng bảng băm:**

- Dùng hàm băm chuyển mã hàng thành chỉ số.
- Chỉ lưu những mã thực sự tồn tại.
- Xử lý va chạm bằng cách lưu nhiều phần tử tại cùng một vị trí hoặc dò vị trí khác.

**Kết quả nghien_cuu.py:**

- `[-1] * 10**4`: đo bằng `sys.getsizeof`.
- `[-1] * 10**6`: đo bằng `sys.getsizeof`.
- Ước lượng bộ nhớ cho `10**13` phần tử.
- Thử 6 mã vạch với phép chia lấy dư cho 10.007 để quan sát va chạm.

**Nguồn đã đọc:**

1. Python Documentation – Data Structures.
2. Python Documentation – `sys.getsizeof()`.