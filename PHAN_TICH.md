# PHÂN TÍCH VÀ THIẾT KẾ — PHARMACITY ORDER CLEANUP CLI

## 1. Input / Output của từng chức năng & các bẫy dữ liệu

Mỗi đơn hàng có cấu trúc `[mã_đơn, trạng_thái, số_tiền]`, với `mã_đơn` dạng `PCxxxx` (4 chữ số), `trạng_thái` thuộc `{"MOI", "HUY"}`, `số_tiền` là số nguyên dương (`int > 0`).

### 1.1. Chức năng 1 — Xem danh sách đơn (`show_orders(orders)`)

- **Input:** Danh sách `orders` hiện tại.
- **Trường hợp thường:** In từng dòng theo định dạng `<i>. <mã> | <trạng thái> | <tiền>` (với `<tiền>` định dạng bởi `money()`, ví dụ `120.000đ`), sau đó in `Tổng: <n> đơn`.
- **Bẫy 3 (Danh sách rỗng):** In `Chưa có đơn nào.` (và kết thúc hàm, không in thừa dòng tổng nếu rỗng).

### 1.2. Chức năng 2 — Nhận đơn (`add_order(orders, code, amount_text)`)

- **Input:** `orders`, chuỗi `code` (nhập từ CLI có thể có khoảng trắng hoặc chữ thường), chuỗi `amount_text`.
- **Trường hợp thường:** Chuẩn hóa `code` (`strip().upper()`) và `amount_text` (`strip()`), tạo đơn `[code, "MOI", int(amount_text)]`, nối vào cuối `orders`, trả về đơn vừa thêm.
- **Bẫy 5 (Nhập sai):**
  - `code` không khớp `PC` + 4 chữ số (ví dụ `PC12`, `AB1234`, `PC12345`, rỗng) -> báo `ValueError("Mã đơn phải có dạng PC và 4 chữ số")`, CLI in `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`.
  - `amount_text` không phải số nguyên dương (ví dụ `0`, `-500`, `abc`, `12.5`) -> báo `ValueError("Số tiền phải là số nguyên dương")`, CLI in `Lỗi: Số tiền phải là số nguyên dương`.

### 1.3. Chức năng 3 — Hủy đơn (`cancel_order(orders, code)`)

- **Input:** `orders`, chuỗi `code`.
- **Trường hợp thường:** Chuẩn hóa `code` (`strip().upper()`), duyệt toàn bộ danh sách và đổi trạng thái `"MOI"` thành `"HUY"` cho mọi đơn trùng mã; trả về số đơn đã chuyển trạng thái.
- **Bẫy 5 (Đơn không tồn tại hoặc đã hủy/không còn đơn `"MOI"`):** Nếu số đơn chuyển trạng thái bằng `0`, báo `ValueError("Không có đơn <MÃ> đang chờ")`, CLI in `Lỗi: Không có đơn <MÃ> đang chờ`.

### 1.4. Chức năng 4 — Dọn danh sách (`clean_menu(orders)`)

- **Thao tác 1 — Bỏ đơn hủy (`drop_cancelled(orders)`):**
  - **Trường hợp thường:** Gọi `compact(orders)` để dồn đơn `"MOI"` lên đầu và cắt phần đuôi `"HUY"` một lần bằng `del orders[kept:]`. CLI in `Đã bỏ <k> đơn hủy. Còn <n> đơn.`.
  - **Bẫy 1 (Giữ thứ tự):** Các đơn `"MOI"` giữ nguyên thứ tự nhận ban đầu.
  - **Bẫy 3 (Rỗng / 1 đơn):** Trả về `0`, không lỗi.
  - **Bẫy 4 (200.000 đơn):** Chạy một lượt dồn + một lần cắt đuôi, hoàn thành nhanh trong less than 2 giây.
- **Thao tác 2 — Gộp đơn trùng liền nhau (`merge_duplicates(orders)`):**
  - **Trường hợp thường:** Giữ đơn đầu tiên của mỗi nhóm có cùng mã đơn nằm cạnh nhau; ghi đè tại chỗ, cắt phần dư ở cuối, trả về số đơn đã loại bỏ. CLI in `Đã gộp <k> đơn trùng. Còn <n> đơn.`.
  - **Bẫy 2 (Chỉ gộp đơn liền nhau):** Dãy `["A", "B", "A"]` không có hai phần tử trùng kề nhau nên trả về `0` và giữ nguyên `["A", "B", "A"]`.
  - **Bẫy 3 (Rỗng / 1 đơn):** Trả về `0`, không lỗi.
- **Thao tác 3 — Đảo thứ tự (`reverse_in_place(orders)`):**
  - **Trường hợp thường:** Dùng hai chỉ số `left_idx` (tăng từ `0`) và `right_idx` (giảm từ `len(orders) - 1`) hoán đổi tại chỗ cho đến khi `left_idx >= right_idx`. CLI in `Đã đảo thứ tự danh sách.`.
  - **Bẫy 3 (Rỗng / 1 đơn):** Danh sách 0 hoặc 1 phần tử giữ nguyên, không lỗi.

### 1.5. Menu & Chức năng 5 — Thoát

- **Bẫy 5 (Menu phụ sai):** In `Lựa chọn không hợp lệ.` và quay lại menu chính.
- **Bẫy 5 (Menu chính sai):** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.
- **Chức năng 5:** In `Đã chốt danh sách đơn. Tạm biệt!` và thoát vòng lặp.

---

## 2. Luồng chương trình (Mã giả)

```text
Hàm main():
    orders <- make_orders()
    Lặp vô hạn:
        Gọi show_menu()
        choice <- đọc và strip chuỗi từ input("Chọn chức năng (1-5): ")
        Nếu choice == "1":
            Gọi show_orders(orders)
        Ngược lại nếu choice == "2":
            code <- input("Mã đơn: ")
            amount_text <- input("Số tiền: ")
            Thử:
                Gọi add_order(orders, code, amount_text)
            Bắt ValueError err:
                In "Lỗi: " + str(err)
        Ngược lại nếu choice == "3":
            code <- input("Mã đơn: ")
            Thử:
                count <- Gọi cancel_order(orders, code)
                In "Đã hủy " + count + " đơn."
            Bắt ValueError err:
                In "Lỗi: " + str(err)
        Ngược lại nếu choice == "4":
            Gọi clean_menu(orders)
        Ngược lại nếu choice == "5":
            In "Đã chốt danh sách đơn. Tạm biệt!"
            Thoát vòng lặp
        Ngược lại:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```
