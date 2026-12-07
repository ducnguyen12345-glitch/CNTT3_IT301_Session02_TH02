# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | | Danh sách sách và tổng số đầu sách, số cuốn, giá trị tồn | Kho sách đang trống |
| 2 | Mã, tên, giá, số lượng : str | thêm sách mới thành công | Mã trống, mã trùng, tên trống, giá hoặc số lượng không hợp lệ |
| 3 | Mã sách, số lượng : str | Thông báo bán thành công và số lượng còn lại | Mã không tồn tại, số lượng không hợp lệ, hết sách |
| 4 | | Danh sách tối đa 3 sách tồn kho nhiều nhất | Kho sách đang trống |
| Menu | Lựa chọn: str | Gọi chức năng tương ứng từ 1 đến 5 | Lựa chọn không hợp lệ, chọn lại số từ 1 đến 5 |

## 2. Luồng chương trình
Bước 1: Khởi tạo kho sách
- Gọi make_books() để tạo danh sách sách mẫu.
Bước 2: Hiển thị menu
- In menu gồm 5 lựa chọn.
- Nhập lựa chọn của người dùng.
Bước 3: Xử lý theo lựa chọn bằng match-case
- Case 1 Xem kho: Gọi show_books() để hiển thị từng sách và tổng số đầu sách, số cuốn, giá trị tồn kho.
- Case 2 Nhập sách: Gọi receive_menu(). Nếu mã đã có thì cộng số lượng vào sách cũ; nếu mã mới thì thêm sách mới vào kho.
- Case 3 Bán sách: Gọi sell_menu(). Kiểm tra mã sách và số lượng tồn, nếu hợp lệ thì trừ số lượng đã bán.
- Case 4 Top 3: Gọi top_menu() để hiển thị 3 sách có số lượng tồn nhiều nhất.
- Case 5 Thoát: In thông báo Đã đóng sổ kho. Hẹn gặp lại! và dùng break để kết thúc vòng lặp.
- Trường hợp khác: In thông báo lựa chọn không hợp lệ.
Bước 4: Lặp lại quay lại menu


## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
Không sắp xếp trực tiếp books vì sẽ làm thay đổi thứ tự sách ban đầu trong kho. Tạo một danh sách phụ để sắp xếp và lấy Top 3.
Bộ nhớ phụ: O(n), vì danh sách phụ chứa tối đa n đầu sách.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| stock_summary() | O(n) | Lặp toàn bộ danh sách sách để tính tổng |
| find_book() |	O(n) | Có thể phải duyệt hết kho để tìm mã sách |
| add_stock() |	O(n) | Chỉ kiểm tra và cộng số lượng cho một đầu sách |
| add_book() | O(n) | Tìm mã trùng trong kho trước khi thêm sách |
| sell_book() |	O(n) | Tìm mã sách trước khi trừ số lượng tồn |
| top_stock() | O(n log n) | Sao chép và sắp xếp danh sách sách theo số lượng tồn |
