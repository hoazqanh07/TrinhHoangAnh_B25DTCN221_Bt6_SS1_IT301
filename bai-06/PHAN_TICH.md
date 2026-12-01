# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
- Phép batch / 2 trong Python luôn trả về kiểu số thực float.
- Biểu thức chia đôi làm tròn lên chỉ dùng phép chia lấy nguyên: (batch + 1) // 2
- Kiểm tra với 625 đơn: (625 + 1) // 2 = 626 // 2 = 313 (nửa lớn hơn nhận 313 đơn, nửa còn lại nhận 312 đơn, tổng đủ 625 đơn).
## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000 | 1000 >= 500 (Đúng) | 500 |
| 2 | 500 | 500 >= 500 (Đúng) | 250 |
| 3 | 250 | 250 >= 500 (Sai — dừng) | 250 |
Cách sửa điều kiện: Đổi while batch >= capacity: thành while batch > capacity:

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch |
|---|---|
| 1 | 100 |
| 2 | 50 |
| 3 | 25 |
| ... | ... |
| 7 | 1 |
| 8+ | 1 (hoặc 0 nếu dùng // 2) |

Kiểm tra cần thêm trước vòng lặp:
if capacity <= 0:
        return None

## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

Khi n tăng 10 lần, số lần chia tăng thêm khoảng 3 đến 4 lần (log_2(10) xấp xỉ 3,32)
## 5. Vì sao là O(log n)
Là O(log n) thay vì O(n): Ở mỗi lượt lặp, số đơn batch giảm đi một nửa thay vì giảm đi 1, nên số bước lặp chỉ bằng số lần chia đôi n theo cơ số 2
## 6. Ước lượng với 8.000.000 đơn
Ước lượng: 1.000.000 đơn cần 11 lần chia; 8.000.000 gấp 8 lần nên cần thêm đúng 3 lần chia đôi, ước lượng 11 + 3 = 14 lần.