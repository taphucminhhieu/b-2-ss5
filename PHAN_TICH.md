# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi (số nguyên), lãi suất (chuỗi, dùng dấu phẩy hoặc dấu chấm) | Đã lưu: gửi 100.000.000đ, lãi 6.50%/năm. | Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000; Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân |
| 2. Số dư sau n tháng | n là số nguyên từ 1 đến 600 | Số tháng: 12; Sau 12 tháng: 106.697.178đ | Chưa nhập tiền gửi và lãi suất (chức năng 1). Lỗi: Số tháng phải là số nguyên từ 1 đến 600 |
| 3. Số tháng để đạt mục tiêu | Mục tiêu là số nguyên từ 1.000.000 đến 10.000.000.000 | Cần 34 tháng để đạt 120.000.000đ. | Chưa nhập dữ liệu như chức năng 2. Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu. Lỗi: Cần hơn 600 tháng để đạt mục tiêu |
| 4. Bảng số dư cuối mỗi năm | Số năm từ 1 đến 50 | Năm 1: ...; Năm 2: ...; Năm 3: ... (mỗi năm một dòng) | Chưa nhập dữ liệu như chức năng 2. Lỗi: Số năm phải là số nguyên từ 1 đến 50 |
| 5. Thoát | Không nhập | Cảm ơn quý khách đã sử dụng dịch vụ Techcombank! | Không có |
| Menu | Lựa chọn 1 đến 5 | In lại menu và chạy chức năng đã chọn | Lỗi: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

Bẫy 1: lãi suất 0% hoặc số dư quá nhỏ làm lãi một tháng bằng 0 thì báo không bao giờ đạt mục tiêu.
Bẫy 2: quá 600 tháng thì báo cần hơn 600 tháng, không để lỗi đệ quy.
Bẫy 3: mục tiêu không lớn hơn tiền gửi thì trả về 0 tháng.
Bẫy 4: nhập sai thì in Lỗi: ... rồi quay lại menu, dữ liệu cũ được giữ nguyên.

## 2. Luồng chương trình

1. Khởi tạo tiền gửi và lãi suất bằng None.
2. Lặp: in menu, đọc lựa chọn.
3. Nếu lựa chọn không phải 1 đến 5 thì in lỗi và lặp lại.
4. Nếu chọn 5 thì in lời cảm ơn và kết thúc.
5. Nếu chọn 1 thì đọc tiền gửi và lãi suất, kiểm tra hợp lệ rồi lưu và in xác nhận; nếu sai thì in lỗi và lặp lại.
6. Nếu chọn 2, 3 hoặc 4 mà chưa có dữ liệu thì in Chưa nhập tiền gửi và lãi suất (chức năng 1).
7. Nếu đã có dữ liệu thì đọc thêm tham số, gọi hàm nghiệp vụ và in kết quả.
8. Mọi lỗi ValueError đều được bắt, in Lỗi: ... và tiếp tục menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | months <= 0 thì trả về principal | Tính lãi một tháng rồi gọi lại với số dư mới và months - 1 | months giảm 1 sau mỗi lần gọi nên về 0; lãi bằng 0 vẫn dừng vì months vẫn giảm |
| months_to_reach | principal >= target thì trả về months; months >= 600 thì báo cần hơn 600 tháng; lãi một tháng bằng 0 thì báo không bao giờ đạt | Tính lãi một tháng rồi gọi lại với số dư mới và months + 1 | months tăng 1 sau mỗi lần gọi; hoặc đạt mục tiêu, hoặc chạm 600, hoặc gặp lãi bằng 0 nên luôn dừng |
| yearly_table | years <= 0 thì trả về danh sách rỗng | Tính số dư sau 12 tháng rồi ghép vào kết quả gọi lại với years - 1 | years giảm 1 sau mỗi lần gọi nên về 0; hàm balance_after bên trong cũng dừng sau 12 bước |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

balance_after sâu tối đa 601 tầng khi months bằng 600. months_to_reach sâu tối đa 601 tầng vì dừng ở months bằng 600 và báo lỗi, không gọi thêm. yearly_table sâu tối đa 51 tầng, mỗi tầng gọi balance_after sâu thêm 12 tầng. Python mặc định giới hạn khoảng 1000 tầng, nên 600 tháng vẫn an toàn, tránh RecursionError. Nếu không giới hạn, trường hợp cần rất nhiều tháng sẽ đệ quy quá sâu và gây lỗi.
