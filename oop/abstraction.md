### Tính đóng gói (Encapsulation) trong lập trình hướng đối tượng (OOP) là việc gom dữ liệu (thuộc tính) và các hàm xử lý dữ liệu đó (phương thức) vào chung một lớp (class), đồng thời ẩn đi phần cài đặt bên trong và chỉ cho phép tương tác qua các cổng công khai (public). 

Cách hoạt động

+ Gộp chung một khối: Dữ liệu và hành vi liên quan nằm gọn trong một class thay vì rải rác khắp nơi.
+ Che giấu dữ liệu (data hiding): Các biến nhạy cảm thường để ở dạng private để ngăn mã bên ngoài sửa trực tiếp bừa bãi.
+ Kiểm soát qua phương thức: Muốn đọc hoặc đổi giá trị, bên ngoài gọi các hàm public (như getter, setter hoặc các hàm nghiệp vụ như deposit()), nơi có thể kiểm tra tính hợp lệ trước khi áp dụng.

Ví dụ nhanh

Trong một lớp BankAccount (tài khoản ngân hàng):
+ Thuộc tính balance (số dư) đặt là private để không ai tự gán số dư âm trực tiếp.
+ Phương thức deposit(amount) đặt là public để kiểm tra amount > 0 rồi mới cộng vào số dư.

Lợi ích chính

+ An toàn dữ liệu: Tránh gán giá trị sai hoặc làm hỏng trạng thái nội bộ của đối tượng.
+ Dễ bảo trì & nâng cấp: Có thể đổi cách tính toán hoặc cấu trúc bên trong lớp mà không làm vỡ code ở các chỗ khác đang dùng lớp đó.
+ Gọn gàng, dễ dùng: Người dùng chỉ cần biết cách gọi hàm chứ không cần quan tâm chi tiết bên trong vận hành ra sao.

### Trừu tượng hóa (Abstraction) trong lập trình hướng đối tượng (OOP) là cách giấu đi chi tiết cài đặt phức tạp bên trong và chỉ lộ ra những gì cần thiết để sử dụng. Nó giúp bạn tập trung vào "làm cái gì" thay vì "làm như thế nào".

Ví dụ đời thường & trong code

+ Đời thường: Khi lái xe, bạn chỉ cần đạp ga hoặc phanh mà không cần biết bên trong động cơ đốt nhiên liệu hoạt động ra sao.
+ Trong code: Khi gọi hàm gửi thông báo send(), code gọi chỉ cần biết có phương thức gửi, còn bên trong gửi bằng Email, SMS hay push notification thì lớp con tự xử lý.

Cách triển khai phổ biến

+ Abstract class (Lớp trừu tượng): Khung sườn chung có thể chứa cả phương thức chưa cài đặt và phương thức đã có sẵn logic; không thể tạo đối tượng trực tiếp từ nó.
+ Interface (Giao diện): Bản hợp đồng quy định các hành vi bắt buộc phải có ở các lớp triển khai.

Lợi ích chính

+ Giảm độ phức tạp: Che giấu phần xử lý rắc rối khỏi người dùng hoặc module khác.
+ Dễ mở rộng & bảo trì: Thêm kênh mới hoặc đổi cách xử lý bên trong ít làm ảnh hưởng phần còn lại của hệ thống.
+ Phân biệt nhanh với đóng gói (Encapsulation): Trừu tượng hóa tập trung vào thiết kế giao diện và che giấu độ phức tạp, còn đóng gói tập trung vào bảo vệ dữ liệu và trạng thái khỏi bị sửa sai trực tiếp. 

