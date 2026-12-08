Trừu tượng hóa (Abstraction) trong lập trình hướng đối tượng (OOP) là cách giấu đi chi tiết cài đặt phức tạp bên trong và chỉ lộ ra những gì cần thiết để sử dụng. Nó giúp bạn tập trung vào "làm cái gì" thay vì "làm như thế nào".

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

