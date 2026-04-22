# BÍ KÍP 3: CÁC CÂU HỎI VẤN ĐÁP KHOAI NHẤT & CÁCH TRẢ LỜI ĐỂ LẤY ĐIỂM A

Dưới đây là những câu hỏi thầy giáo chuyên môn SOA (Kiến trúc phần mềm phân tán) rất hay "hỏi xoáy" sinh viên. Bạn hãy học thuộc logic trả lời nhé.

### Câu hỏi 1: "Tại sao nhóm em không dùng chung 1 database có 4 bảng (User, Menu, Restaurant, Order) rồi dùng lệnh SQL `JOIN` cho nhanh mà lại phải tách ra 4 file `.db` khác nhau?"
👉 **Cách trả lời ăn điểm:** 
> "Dạ thưa thầy, nguyên lý cốt lõi của Microservices và SOA là tính độc lập (Loose Coupling). Mô hình nhóm em đang áp dụng là **Database per Service**. Việc tách riêng DB giúp mỗi service làm chủ dữ liệu của mình. Giả sử sau này `user-service` cần scale lên lớn, tụi em có thể chuyển DB của nó sang MongoDB, trong khi `order-service` vẫn dùng SQL bình thường mà không ảnh hưởng gì nhau. Nếu xài chung 1 DB và dùng SQL JOIN, các service sẽ bị dính chặt vào nhau (Tightly Coupled), trái với nguyên lý SOA ạ."

### Câu hỏi 2: "Khi tạo đơn hàng, nếu `menu-service` bị sập (die container) thì chuyện gì xảy ra với `order-service`? Hệ thống có treo luôn không?"
👉 **Cách trả lời ăn điểm:**
> "Dạ, vì kiến trúc hiện tại của nhóm đang xài giao tiếp **Đồng bộ (Synchronous HTTP REST)**, nên khi `menu-service` chết, `order-service` gọi sang sẽ bị Timeout và quăng ra lỗi `500/400 Service Unavailable` khiến đơn hàng tạo thất bại. Tuy nhiên, điểm hay của Microservices là **Fail Isolation** (Cô lập lỗi): Lỗi chỉ xảy ra với tính năng Đặt hàng, còn tính năng Đăng nhập User hay tra cứu Nhà hàng ở các service khác vẫn chạy bình thường. \n*(Chém gió thêm)*: Nếu có nhiều thời gian hơn, nhóm em sẽ cài thêm kỹ thuật **Circuit Breaker** (Ngắt mạch) hoặc dùng **RabbitMQ / Async Queue** để giải quyết triệt để lỗi nghẽn đồng bộ này."

### Câu hỏi 3: "Tại sao ở `order-service`, lúc tính tiền (`total_price`), code lại không dùng giá `unit_price` mà Front-end gửi lên, mà lại mất công bắt Order Service chạy đi gọi `menu-service` để lấy giá?"
👉 **Cách trả lời ăn điểm:**
> "Dạ thưa thầy, đó là để áp dụng nguyên tắc **Single Source of Truth** (Nguồn chân lý duy nhất) và **Zero Trust** (Không tin tưởng Client). Dữ liệu gửi từ Frontend hoặc Client có thể bị can thiệp (ví dụ khách hàng dùng Postman đổi giá món ăn thành 0 đồng). Do đó, Task Service (`order-service`) KHÔNG BAO GIỜ được tin tưởng giá đó. Nó bắt buộc phải làm thao tác **Cross-validation** (Kiểm tra chéo): Gọi sang Entity Service (`menu-service`) để tra cứu giá trị gốc an toàn nhất trên server và tính tiền dựa trên giá gốc này."

### Câu hỏi 4: "Ứng viên Dịch vụ (Service Candidate) ở mục 2.3 khác gì với một Dịch vụ thật (Service)?"
👉 **Cách trả lời ăn điểm:**
> "Dạ, **Candidate (Ứng viên)** là khái niệm thuộc về pha Phân tích (Analysis - Part 2). Ở pha này, nó mới chỉ là các bản nháp, các đường khoanh vùng ý tưởng trên giấy để nhóm các hành động lại với nhau, chưa hề có định dạng công nghệ. Còn **Service thật** là khái niệm ở pha Thiết kế (Design - Part 3), lúc này nó đã được chuẩn hóa thành một 'Bản hợp đồng' (Contract) với URI rõ ràng, HTTP Method, kiểu dữ liệu JSON In/Out cụ thể."

### Câu hỏi 5: "Tôi thấy `user-service`, `menu-service` của em chả có code logic gì phức tạp, chỉ có mỗi 4 hàm Thêm-Sửa-Xóa-Đọc (CRUD). Làm vậy khác gì web bình thường đâu?"
👉 **Cách trả lời ăn điểm:**
> "Dạ, đó chính là đặc thù của **Entity Services** theo phương pháp luận SOA. Nhiệm vụ của Entity Service là 'Agnostic' (Trung lập), chúng bị cấm mang các logic kinh doanh phức tạp, chúng chỉ làm đúng nhiệm vụ bảo vệ và duy trì dữ liệu của thực thể (CRUD). Chính sự đơn giản này giúp chúng có thể được **tái sử dụng** ở vô số quy trình khác nhau sau này. Toàn bộ độ phức tạp của logic kinh doanh đã được tụi em đẩy hết lên tầng trên là tầng **Task Service** (như Order Service - nơi có logic kiểm tra chéo 3 vòng) rồi ạ."
