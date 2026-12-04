# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
    Danh sách có 4 đơn,mà với điều kiện i < len(orders) -1 thì i<3,nên i chỉ chạy các giá trị là 0,1,2.Đơn cuối cùng không được xét
## 2. Bảng chạy tay lần tra DH0903


| Lượt | i | checked | Đơn đang xét | Ghi chú |
|------|---|---------|--------------|---------|
| 1    | 0 |  1      |   DH0901     |Ko khớp mã|
| 2    | 1 |  1      |   DH0902     |Ko khớp mã,đơn có trạng thái là "Đã hủy" nên chạy lệnh continue và bỏ qua code bên dưới,i lúc này vẫn là 1|
| 3    | 1 |  1      |  DH0902      |Lặp lại như lượt 2         |

Vì sao vòng lặp không dừng:
Vòng lặp không dừng vì khi gặp đơn DH0902,đơn này thỏa mãn if orders[i]["status"] == "Đã hủy" nên chạy tiếp lệnh continue,bỏ qua code bên dưới bao gồm dòng tăng i,nên biến i giữ giá trị cố định là 1,ko tăng lên được,gây vòng lặp vô hạn
## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh continue trong if orders[i]["status"] == "Đã hủy" làm bỏ qua lệnh i += 1.Khi gặp đơn hàng có trạng thái đã hủy,vòng lặp sẽ chạy vô hạn
## 4. Đơn đã hủy có được cộng vào checked không
Trong mã hiện tại,đơn đã hủy Không được cộng vào checked
## 5. Tra mã DH0902 phải trả về gì
Tra mã DH0902 trả về (none,2) vì theo yêu cầu thì đơn đã hủy thì coi như không có,ko tìm thấy thì trả về (None,số đơn đã xét)
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
- TH tốt nhất :1 đơn,khi điwn nằm đầu danh sách
- TH xấu nhất :n đơn,khi đơn nằm ở cuối danh sách hoặc đơn không tồn tại trong danh sách
## 7. Ba bộ dữ liệu thử

| Bộ           | Dữ liệu                   |Kết quả mong đợi| Kết quả sau khi sửa |
|---           |---                        |---             |---                  |
|Mã có         |find_order(week, "DH0903") |(2, 3)          |     Đạt             |
|Mã không có   |find_order(week, "DH0902") |(None, 3)       |     Đạt             |
|Danh sách rỗng|find_order([], "DH1001") | |(None, 0)       |     Đạt             |
