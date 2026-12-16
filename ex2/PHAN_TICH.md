# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. matches của mã hiện tại; viết lại

Mã cũ chỉ kiểm tra riêng ký tự mở có nằm trong nhóm mở và ký tự đóng có nằm trong nhóm đóng, không kiểm tra đúng cặp. Vì vậy matches("{", "]") trả về True.

matches chỉ nên trả về True cho ba cặp: (), [] và {}. Có thể kiểm tra cặp (open_ch, close_ch) thuộc tập ba cặp hợp lệ.

## 2. Chạy tay mẫu thiếu dấu đóng

| Ký tự | Ngăn xếp sau ký tự |
|---|---|
| ( | ( |
| { | (, { |
| } | ( |


## 3. Chạy tay mẫu đóng thừa; cách sửa

Với "Hoàn tiền) cho đơn {ma_don}", khi gặp dấu ) đầu tiên, stack đang rỗng. Lệnh stack.pop() của mã cũ gây IndexError và dừng chương trình trước khi kiểm tra các mẫu tiếp theo. Trước khi pop, kiểm tra stack rỗng; nếu rỗng thì trả False.

## 4. Ba kiểu sai và ba dòng xử lý

| Kiểu sai | Dòng xử lý |
|---|---|
| Lệch cặp | Pop dấu mở gần nhất rồi nếu not matches(top, ch) thì trả False. |
| Đóng thừa | Trước pop, nếu not stack thì trả False. |
| Mở thừa | Sau khi duyệt hết chuỗi, trả not stack; stack còn dấu mở thì False. |

## 5. Số lần push, pop; Big-O

Với chuỗi dài n ký tự, mỗi ký tự ngoặc mở được push tối đa một lần và mỗi ký tự ngoặc đóng được pop tối đa một lần. Vì vậy số lần push không quá n, số lần pop không quá n. Thời gian O(n); bộ nhớ phụ O(n) trong trường hợp tất cả ký tự đều là ngoặc mở.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chuỗi rỗng | Hợp lệ, True | True |
| ([)] | Sai thứ tự lồng/cặp | False |
| )( | Đóng thừa ngay ký tự đầu | False |
| ({[]}) | Ngoặc lồng đúng ba kiểu | True |
| ((( | Còn dấu mở chưa đóng | False |

Chỉ đếm số dấu mở và đóng là không đủ: mẫu ([)] có hai dấu mở và hai dấu đóng nhưng các cặp bị lồng sai, nên phải trả False.
