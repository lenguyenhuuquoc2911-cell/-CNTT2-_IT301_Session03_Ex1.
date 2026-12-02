# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không nhập từ bàn phím, dùng trực tiếp danh sách đơn hiện có (list) | In lần lượt từng đơn kèm số thứ tự và dòng tổng ở cuối: Tổng: <số đơn> đơn, thu hộ <tổng tiền> | Nếu danh sách đang rỗng thì in: Danh sách đơn đang trống. |
| 2 | Nhập 4 chuỗi (str): mã đơn, người nhận, quận, tiền thu hộ (số nguyên không âm) | Bỏ khoảng trắng hai đầu, đổi mã sang chữ hoa, thêm vào cuối danh sách và in: Đã thêm đơn <MÃ>. Hiện có <n> đơn. | Danh sách giữ nguyên và in Lỗi: <thông báo> tương ứng: Mã đơn không được để trống; Mã đơn <MÃ> đã tồn tại (kể cả nhập chữ thường); Người nhận không được để trống; Quận không được để trống; Tiền thu hộ phải là số nguyên không âm (khi nhập số âm, số thập phân hoặc chữ) |
| 3 | Nhập mã đơn cần tìm (str) | Bỏ khoảng trắng hai đầu, đổi sang chữ hoa rồi dò từ đầu danh sách; gặp là dừng và in: Tìm thấy: <thông tin đơn> (đã so sánh <k> mã). | Mã gõ thừa dấu cách hoặc chữ thường vẫn tìm bình thường; nếu không có trong danh sách thì dò hết và in: Không tìm thấy đơn <MÃ> (đã so sánh <n> mã). |
| 4 | Nhập tên quận cần đếm (str) | Bỏ khoảng trắng hai đầu, so sánh không phân biệt hoa thường và in: Quận <tên quận> có <k> đơn. | Nếu để trống hoặc chỉ gõ dấu cách thì in: Lỗi: Quận không được để trống |
| Menu | Nhập lựa chọn chức năng từ 1 đến 5 (str) | Chạy chức năng 1 đến 4 tương ứng rồi quay lại menu; chọn 5 thì in: Đã lưu ca làm việc. Tạm biệt! và dừng chương trình | Nhập chữ, số ngoài khoảng 1-5, số thập phân hoặc bấm Enter trống thì in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi cho nhập lại |

## 2. Luồng chương trình

- Bước 1: Khi bắt đầu chạy, chương trình gọi hàm make_orders() để lấy bản sao danh sách 5 đơn mẫu ban đầu.
- Bước 2: Vào vòng lặp chính, in bảng menu 5 chức năng ra màn hình và chờ người dùng nhập lựa chọn (cắt bỏ khoảng trắng thừa hai đầu).
- Bước 3: Kiểm tra giá trị vừa nhập để rẽ nhánh:
  - Chọn 1: Gọi show_orders(orders). Nếu danh sách trống thì báo trống, ngược lại duyệt in từng đơn kèm số thứ tự và gọi total_cod(orders) để in tổng số đơn cùng tổng tiền thu hộ.
  - Chọn 2: Gọi add_menu(orders), lần lượt hỏi mã đơn, người nhận, quận và tiền thu hộ. Gọi add_order(...) trong khối try...except ValueError; nếu hợp lệ thì thêm vào cuối danh sách và báo thành công, nếu sai dữ liệu thì bắt lỗi và in thông báo lỗi.
  - Chọn 3: Gọi find_menu(orders), nhận mã đơn từ bàn phím, chuyển về chữ hoa gọn khoảng trắng rồi gọi find_order(...). Dựa vào kết quả trả về để in dòng tìm thấy hoặc không tìm thấy kèm số lần đã so sánh.
  - Chọn 4: Gọi district_menu(orders), nhận tên quận và cắt khoảng trắng hai đầu. Nếu rỗng thì báo lỗi ngay, còn có chữ thì gọi count_by_district(...) và in ra số đơn của quận đó.
  - Chọn 5: In câu chào tạm biệt và dùng break thoát khỏi vòng lặp để kết thúc chương trình.
  - Nhập khác 1 đến 5: In thông báo lựa chọn không hợp lệ và quay lại Bước 2.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 | 1 (tốt nhất) |
| Mã ở cuối | 5 | n (xấu nhất) |
| Mã không có | 5 | n (xấu nhất; nếu danh sách rỗng là 0) |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng thu hộ | O(n) | Phải đi qua toàn bộ n đơn trong danh sách một lượt để in từng dòng và cộng dồn tiền thu hộ. |
| 2. Thêm đơn mới | O(n) | Thao tác chèn vào cuối danh sách chỉ mất O(1), nhưng trước đó hàm phải duyệt tối đa n đơn hiện có để kiểm tra xem mã đơn đã tồn tại hay chưa. |
| 3. Tra cứu đơn theo mã | O(n) | Tìm tuần tự từ đầu danh sách; nếu mã nằm ngay đầu thì mất O(1), nhưng trường hợp xấu nhất mã ở cuối hoặc không có phải so sánh cả n phần tử. |
| 4. Đếm đơn theo quận | O(n) | Bắt buộc duyệt qua toàn bộ n đơn để lấy tên quận của từng đơn ra đối chiếu. |