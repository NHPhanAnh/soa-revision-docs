# BÍ KÍP 2: GIẢI THÍCH CHI TIẾT TOÀN BỘ CODE PHẦN CỦA PHAN ANH

Phần của Phan Anh bao gồm: **API Gateway**, **Docker Compose (Hạ tầng)**, và **3 Entity Services (User, Menu, Restaurant)**. Dưới đây là giải phẫu chi tiết toàn bộ các ngóc ngách code để thầy hỏi đâu bạn cũng trả lời được.

---

## 1. DOCKER COMPOSE & HẠ TẦNG MẠNG (`docker-compose.yml`)

- **Cấu trúc chung:** File `docker-compose.yml` định nghĩa 5 container: 1 Gateway và 4 Services.
- **Mạng nội bộ (Internal Network):** Docker Compose tự động tạo một mạng ảo tên là `e02-mid-project-028090_default`. Nhờ mạng này, các service không cần IP tĩnh mà gọi nhau bằng **Tên Container** (vd: `http://user-service:8000`). Điều này đảm bảo tính "Security" trong Microservices.
- **Biến môi trường (Environment Variables):** Bạn chú ý biến môi trường được bơm vào `order-service`:
  ```yaml
  USER_SERVICE_URL: http://user-service:8000
  RESTAURANT_SERVICE_URL: http://restaurant-service:8000
  ```
  Nhờ các biến này, Order Service biết đường đi gọi 3 Entity Service của bạn để xác thực.
- **Volumes:** Các dòng `- user-service-data:/data` dùng để lưu trữ file `.db` cố định xuống ổ cứng. Tránh việc tắt Docker là mất sạch dữ liệu.

---

## 2. API GATEWAY (`gateway/nginx.conf` & Dockerfile)

- **Vai trò:** Gateway đóng vai trò "Utility Service" (Mục 2.7). Nó lắng nghe Port duy nhất là `8000`. Người dùng bên ngoài chỉ biết mỗi Gateway, không biết bên trong có bao nhiêu service.
- **Cơ chế Reverse Proxy:** Trong file cấu hình của Nginx, bạn sử dụng `proxy_pass`.
  - Có request vào `http://localhost:8000/users` -> Nginx hất về `http://user-service:8000`.
  - Có request vào `http://localhost:8000/menus` -> Nginx hất về `http://menu-service:8000`.
  - Cơ chế này giúp định tuyến (routing) cực nhanh và tập trung.

---

## 3. USER SERVICE (`services/user-service/app/main.py`)

Đây là Entity Service quản lý Khách hàng và Admin.
- **Database (SQLite):** Hàm `init_db()` tạo bảng `users`. Sử dụng file `/data/user.db`.
- **Hàm `seed_default_users()`:** 
  - Vòng lặp lấy data từ biến `DEFAULT_USERS`.
  - Logic: Dùng `SELECT` tìm email trong DB. Nếu `fetchone() is None` (chưa có) thì gọi `INSERT INTO` để tạo tài khoản "Khách Hàng Demo" và "Manager". Nhờ hàm này, bật app lên là có acc xài luôn, phục vụ auto-test cực tốt.
- **Bảo mật (Password Hash):**
  - Hàm `hash_password(password)`: Sử dụng thư viện `hashlib.sha256` của Python để băm mật khẩu thành chuỗi mã hóa trước khi lưu vào DB. Đảm bảo bảo mật.
- **Pydantic DTO (Data Transfer Object):**
  - Sử dụng thư viện Pydantic (ví dụ class `UserRegister`, `UserLogin`) kế thừa từ `BaseModel`.
  - Tác dụng: Tự động bắt lỗi dữ liệu. Ví dụ `phone: str = Field(min_length=10)`, nếu frontend gửi số điện thoại 9 số, Pydantic lập tức quăng lỗi 422 HTTP tự động mà không cần code `if/else`.
- **Logic Đăng ký (`/auth/register`):**
  - Cần kiểm tra kỹ: `normalize_email()` (chữ thường) và `normalize_phone()`. Check regex (`is_valid_email`). Check trùng lặp trong DB. Ghi dữ liệu tạo UUID mới.
- **Logic Đăng nhập (`/auth/login`):**
  - Lấy chuỗi mã hóa trong DB so sánh với chuỗi nhập vào được băm ra.

---

## 4. MENU SERVICE (`services/menu-service/app/main.py`)

Đây là Entity Service quản lý Món ăn. Tương tự User Service nhưng có điểm nhấn riêng.
- **Hàm `seed_menu_items()` (Điểm sáng tự động hóa):**
  - Lặp mảng `DEFAULT_MENU_ITEMS` (khoảng 16 món ăn mẫu).
  - Có logic `if/else`: Nếu chưa có thì `INSERT`. Nếu có rồi thì gọi `UPDATE`.
  - **Lý do có UPDATE:** Để mỗi khi bạn đổi giá tiền/sửa tên trong code rồi Restart Docker, Database sẽ tự update lại theo giá mới nhất trong code mà không cần thao tác tay.
- **Quản lý Tình trạng (Availability):**
  - Cột `available` (1 = Còn hàng, 0 = Hết hàng).
  - Có API `PATCH /menus/{id}/availability`. Cho phép Manager ấn 1 nút tắt món ăn đi nếu bếp hết nguyên liệu. Khi đó, Order Service gọi sang thấy `available == 0` sẽ chặn đơn hàng.

---

## 5. RESTAURANT SERVICE (`services/restaurant-service/app/main.py`)

Đây là Entity Service nhẹ nhất, quản lý Nhà hàng.
- **Database:** Bảng `restaurants` lưu tên, địa chỉ, số điện thoại.
- **Seed Data (`seed_db`):** 
  - Khởi tạo sẵn ID cố định là `"res-fastbite-1"` (Chi nhánh FastBite Hà Đông).
  - Tương tự cũng dùng cơ chế `INSERT` nếu chưa có và `UPDATE` nếu đã có.

---

## 6. LÝ THUYẾT ENTITY SERVICE TRONG CODE CỦA BẠN (CỰC KỲ QUAN TRỌNG)

Thầy có thể hỏi: *"Tại sao code của em (User, Menu, Restaurant) trông chả khác gì web CRUD bình thường? Tại sao User không gọi sang Menu?"*

**Câu trả lời chuẩn SOA:**
> "Dạ thưa thầy, theo nguyên lý SOA, 3 Service của em đảm nhận vai trò là **Entity Service** (Dịch vụ thực thể trung lập). Nguyên tắc tối thượng của nó là **Agnostic** (Không chứa logic nghiệp vụ đặc thù). Nhiệm vụ duy nhất của nó là bọc Database bằng API để bảo vệ dữ liệu (Single Source of Truth). 
> 
> Nó không được phép và không cần biết hệ thống đang làm nghiệp vụ gì (không gọi sang service khác). Việc gọi chéo, kiểm tra chéo, và xử lý luồng phức tạp đã được cô lập (Decoupled) và giao cho thằng **Task Service** (là Order Service do bạn Dũng phụ trách) làm nhiệm vụ Nhạc trưởng đi điều phối gọi API của em rồi ạ."
