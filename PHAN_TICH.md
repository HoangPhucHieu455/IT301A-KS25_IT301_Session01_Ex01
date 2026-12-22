# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách 4 đơn hôm nay (`len(orders) = 4`), biểu thức `len(orders) - 1` bằng `3`, nên điều kiện `while i < 3:` chỉ cho biến `i` nhận các giá trị **`0, 1, 2`**.
- Đơn đứng ở cuối danh sách (vị trí chỉ số **`i = 3`**, mã `DH1004`) **không bao giờ được xét** vì khi `i` tăng lên `3`, điều kiện `3 < 3` thành `False` và vòng lặp kết thúc ngay.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` có `len(week) = 3` (`len(week) - 1 = 2`):
- `week[0] = {"code": "DH0901", "status": "Đã giao"}`
- `week[1] = {"code": "DH0902", "status": "Đã hủy"}`
- `week[2] = {"code": "DH0903", "status": "Đang giao"}`

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | `0 -> 1` | `0 -> 1` | `DH0901` (`Đã giao`) | Mã khác `DH0903`, thực hiện `i += 1` lên `1` |
| 2 | `1` (không đổi) | `1` (không đổi) | `DH0902` (`Đã hủy`) | Gặp `status == "Đã hủy"` → chạy `continue`, nhảy về đầu `while` |
| 3 | `1` (không đổi) | `1` (không đổi) | `DH0902` (`Đã hủy`) | Lại gặp `status == "Đã hủy"` → chạy `continue` tiếp |
| 4... | `1` (mãi mãi) | `1` (mãi mãi) | `DH0902` (`Đã hủy`) | Lặp vô hạn ở `i = 1` |

Vì sao vòng lặp không dừng:
- Từ **lượt thứ 2 trở đi**, giá trị của `i` đứng yên mãi ở **`1`** không bao giờ thay đổi. Điều kiện `i < len(orders) - 1` (`1 < 2`) luôn đúng ở mọi lượt sau đó, vi phạm tính dừng của thuật toán nên vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là lệnh **`continue`** bên trong nhánh `if orders[i]["status"] == "Đã hủy":` (vì `i += 1` đặt ở cuối thân `while`, sau lệnh `continue`).
- Cách viết lại phần thân vòng lặp để ở mọi lượt (nếu chưa `return`) `checked` đều được đếm và `i` đều tăng:

```python
while i < len(orders):
    current_order = orders[i]
    checked += 1
    if current_order["status"] != "Đã hủy" and current_order["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

- Theo quy ước nghiệp vụ: *"Số đơn đã xét: mỗi đơn được đọc tính là 1, kể cả đơn bị bỏ qua"*, nên đơn `"Đã hủy"` **phải được cộng vào `checked`** vì chương trình đã đọc trạng thái của đơn đó.
- Trong mã cũ, lệnh `continue` nằm **trước** dòng `checked += 1`, nên đơn `"Đã hủy"` **không được cộng** vào `checked` (đây là lỗi sai số liệu nhật ký).

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` (đơn ở vị trí `1` có trạng thái `"Đã hủy"`) trên danh sách `week` phải trả về **`(None, 3)`**.
- Không được trả về vị trí `1` vì quy tắc nghiệp vụ quy định đơn có trạng thái `"Đã hủy"` coi như không tồn tại đối với tra cứu đơn đang hoạt động; hàm phải bỏ qua đơn `1`, xét nốt đơn cuối ở vị trí `2` (tổng cộng đọc đủ `3` đơn) rồi trả về `None` theo chuẩn toàn hệ thống (thay vì `-1`).

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có `n` đơn (`n >= 1`):
- **Trường hợp tốt nhất:** Xét **`1` đơn** — xảy ra khi đơn cần tìm nằm ngay ở đầu danh sách (`i = 0`) và không bị hủy.
- **Trường hợp xấu nhất:** Xét **`n` đơn** — xảy ra khi:
  1. Đơn cần tìm nằm ở **cuối danh sách** (`i = n - 1`, trạng thái hợp lệ); hoặc
  2. Mã cần tìm **không có** trong danh sách; hoặc
  3. Mã trùng với một đơn trong danh sách nhưng đơn đó có trạng thái **`"Đã hủy"`** (và không có đơn hợp lệ nào khác mang mã đó), buộc thuật toán phải duyệt hết cả `n` đơn.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(today, "DH1004")` (đơn nằm ở cuối danh sách 4 đơn) và `find_order(week, "DH0903")` (đơn nằm sau đơn đã hủy) | `(3, 4)` và `(2, 3)` | `(3, 4)` và `(2, 3)` (Đạt) |
| Mã không có | `find_order(today, "DH9999")` (mã lạ) và `find_order(week, "DH0902")` (mã của đơn đã hủy) | `(None, 4)` và `(None, 3)` | `(None, 4)` và `(None, 3)` (Đạt) |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` (Đạt) |
