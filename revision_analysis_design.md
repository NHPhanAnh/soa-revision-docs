# BÍ KÍP 1: GIẢI THÍCH ĐẦY ĐỦ 100% TÀI LIỆU ANALYSIS & DESIGN (SOA)

Dưới đây là giải thích chi tiết cho **tất cả** các mục có trong file `analysis-and-design.md`, đi theo đúng chuẩn sách của Thomas Erl. Thầy hỏi đến mục nào, bạn nhìn vào đây để trả lời mục đó.

---

## PART 1: ANALYSIS PREPARATION (CHUẨN BỊ PHÂN TÍCH)
Phần này làm rõ phạm vi bài toán trước khi bắt tay vào thiết kế.

### 1.1. Business Process Definition (Định nghĩa quy trình nghiệp vụ)
- **Mục đích:** Xác định rõ mình đang giải quyết bài toán gì.
- **Giải thích:** SOA không thiết kế "Cả một trang web", mà nó tự động hóa "Từng quy trình nghiệp vụ". Ở đây, ta chỉ bám sát đúng 1 quy trình là **Process Order (Xử lý Đơn Hàng)**. Sơ đồ ở phần này (Process Diagram) vẽ ra logic nghiệp vụ lý tưởng: Bắt đầu -> Kiểm tra User -> Kiểm tra Nhà hàng -> Kiểm tra Món -> Lưu DB -> Kết thúc. 

### 1.2. Existing Automation Systems (Hệ thống tự động hóa hiện tại)
- **Mục đích:** So sánh với cách làm thủ công/cũ.
- **Giải thích:** Hệ thống cũ là "Ghi chép thủ công qua điện thoại" (Manual Phone Call). Việc đưa ra hệ thống cũ giúp ta có cớ để chuyển đổi sang kiến trúc Microservices mới tự động hóa hoàn toàn.

### 1.3. Non-Functional Requirements (Yêu cầu phi chức năng)
- **Mục đích:** Đặt ra các tiêu chuẩn kỹ thuật (không phải là tính năng người dùng).
- **Giải thích:** Bao gồm Hiệu năng (<500ms), Bảo mật (Cô lập mạng nội bộ), Khả năng mở rộng (Scale độc lập), Độ sẵn sàng (Cô lập lỗi). Phần này rất quan trọng vì nó là **tiền đề** để sinh ra API Gateway ở bước 2.7.

---

## PART 2: REST/MICROSERVICES MODELING (MÔ HÌNH HÓA DỊCH VỤ)
Phần này là "linh hồn" của môn học, giải thích quá trình "đẻ" ra các Microservices.

### 2.1. Decompose Business Process (Phân rã quy trình)
- **Làm gì:** Chẻ nhỏ cái sơ đồ ở bước 1.1 thành các "Hành động" (Actions) siêu nhỏ (vd: Tiếp nhận yêu cầu, Kiểm tra tài khoản, Kiểm tra nhà hàng...).
- **Action là gì?** Là một bước công việc đơn lẻ.

### 2.2. Filter Unsuitable Actions (Lọc thao tác không phù hợp)
- **Làm gì:** Lọc bỏ các Action con người làm (Nấu ăn) hoặc UI làm (Hiển thị giỏ hàng). 
- **Tại sao?** Vì dịch vụ Backend (SOA) chỉ có thể đóng gói (encapsulate) các logic lập trình được. Ta đánh dấu (❌) để loại bỏ chúng, chỉ giữ lại các bước (✅) để làm Backend.

### 2.3. Entity Service Candidates (Ứng viên Dịch vụ Thực thể)
- **Làm gì:** Nhóm các hành động thao tác với Thực thể (Entity).
- **Agnostic Actions là gì?** "Agnostic" nghĩa là *Trung lập / Tái sử dụng cao*. Các thao tác Thêm-Sửa-Xóa Người Dùng/Nhà Hàng/Món Ăn không dính dáng đến riêng nghiệp vụ Đặt hàng, mà có thể xài cho mọi nghiệp vụ khác (Khuyến mãi, Vận chuyển...). Do đó, ta sinh ra 3 "Ứng viên": `User Service`, `Restaurant Service`, `Menu Service`.

### 2.4. Task Service Candidate (Ứng viên Dịch vụ Điều phối)
- **Làm gì:** Xử lý các hành động mang tính đặc thù.
- **Non-Agnostic Actions là gì?** Là thao tác *Chỉ dành riêng cho 1 quy trình*. Việc "Kiểm tra chéo giá tiền rồi lưu đơn hàng" chỉ tồn tại trong quy trình Đặt hàng. Do tính đặc thù này, ta nhóm nó thành 1 Task Service tên là `Order Service`. Nó đóng vai trò Orchestrator (Nhạc trưởng) đi điều phối 3 thằng ở 2.3.

### 2.5. Identify Resources (Nhận diện Tài nguyên REST)
- **Làm gì:** Chuyển các "Thực thể" thành các đường dẫn mạng (URI). Vd: Thực thể User -> URI `/users`. Thực thể Menu -> URI `/menus`.

### 2.6. Associate Capabilities với Resources and Methods (Gắn kết năng lực với REST Method)
- **Làm gì:** Chốt lại các URI ở 2.5 sẽ dùng phương thức HTTP nào (GET để đọc, POST để tạo mới) và do Service nào phụ trách.

### 2.7. Utility Service & Microservice Candidates (Ứng viên Dịch vụ Tiện ích)
- **Làm gì:** Dựa vào mục 1.3 (Yêu cầu phi chức năng), ta thấy cần bảo mật và quy về 1 cổng. Nên ta đẻ ra một Utility Service là **API Gateway**.
- **Utility Service là gì?** Là dịch vụ kỹ thuật đơn thuần, không chứa logic kinh doanh (vd như Nginx).

### 2.8. Service Composition Candidates (Tổ hợp dịch vụ)
- **Làm gì:** Vẽ sơ đồ Sequence Diagram để xem chúng nó "nói chuyện" với nhau ra sao.
- **Giải thích:** Bước này chứng minh **Luồng Điều Phối (Orchestration)**. Client gọi `Order Service`. Rồi `Order Service` tự động lần lượt gọi Đồng bộ (Synchronous HTTP GET) sang `User`, `Restaurant`, `Menu` để lấy dữ liệu.

---

## PART 3: SERVICE-ORIENTED DESIGN (THIẾT KẾ DỊCH VỤ THỰC TẾ)
Ở phần 2, mọi thứ mới gọi là "Candidate" (Ứng viên nháp trên giấy). Sang phần 3, ta chốt hạ bản thiết kế thật.

### 3.1. Uniform Contract Design (Thiết kế Hợp đồng đồng nhất)
- **Làm gì:** Thiết kế "Hợp đồng API" (Service Contract). 
- **Giải thích:** Khai báo rõ ràng từng Service sẽ có Endpoint nào, Method gì, nhận JSON và trả về mã HTTP Code nào (200, 201, 400, 404). Các service bắt buộc phải code đúng theo hợp đồng này.

### 3.2. Service Logic Design (Thiết kế logic bên trong Dịch vụ)
- **Làm gì:** Đi sâu vào thuật toán của cái Service khó nhất (`Order Service`).
- **Giải thích:** Vẽ Flowchart mô tả logic nhánh (if/else) của `Order Service`: Nếu User không tồn tại -> Trả 400. Nếu Menu sai giá -> Trả 400. Nếu mọi thứ đúng -> Lưu DB -> Trả 201. Đây chính là logic mà code thực tế đang chạy.
