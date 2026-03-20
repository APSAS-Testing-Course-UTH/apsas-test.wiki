## 📋 Mục Lục

1. [Khởi động Docker Infrastructure](#khởi-động-docker-infrastructure)
2. [Cách 1: Chạy bằng Terminal + Gradle](#cách-1-chạy-bằng-terminal--gradle)
3. [Cách 2: Chạy bằng IntelliJ IDEA + Spring Boot Plugin](#cách-2-chạy-bằng-intellij-idea--spring-boot-plugin)
4. [Thứ Tự Khởi Động Services](#thứ-tự-khởi-động-services)
5. [Seed Data Có Sẵn](#seed-data-có-sẵn)

## 🐳 Khởi Động Docker Infrastructure

### Bước 1: Kiểm Tra Cấu Hình

Đảm bảo Docker và Docker Compose đã được cài đặt:

```shell script
docker --version
docker-compose --version
```

### Bước 2: Khởi Động Docker Services

Từ thư mục project root, chạy lệnh:

```shell script
docker-compose -f docker-compose.dev.yaml up -d
```

Lệnh này sẽ khởi động:

- **PostgreSQL** (Port: 5432) - Database chính
- **RabbitMQ** (Port: 5672, Management: 15672) - Message broker
- **Redis** (Port: 6379) - Cache store
- **Mailpit** (Port: 1025, UI: 8025) - Email testing

### Bước 3: Kiểm Tra Trạng Thái

```shell script
docker-compose -f docker-compose.dev.yaml ps
```

Tất cả các services phải có trạng thái **Up**.

### Dừng Infrastructure

```shell script
docker-compose -f docker-compose.dev.yaml down
```

## 🚀 Cách 1: Chạy bằng Terminal + Gradle

### Bước 1: Build Project

```shell script
./gradlew build -x test
```

### Bước 2: Khởi Động Services Theo Thứ Tự

#### **Phase 1: Infrastructure Services** (mở terminal riêng)

```shell script
# Terminal 1: Service Registry
./gradlew :service-registry:bootRun

# Terminal 2: Config Server (chờ Service Registry UP)
./gradlew :config-server:bootRun

# Terminal 3: API Gateway (chờ Config Server UP)
./gradlew :gateway:bootRun
```

#### **Phase 2: Functional Services** (mở terminal riêng cho mỗi service)

```shell script
# Terminal 4: Identity Service
./gradlew :services:identity-service:bootRun

# Terminal 5: Content Service
./gradlew :services:content-service:bootRun

# Terminal 6: Submission Service
./gradlew :services:submission-service:bootRun

# Terminal 7: Evaluation Service
./gradlew :services:evaluation-service:bootRun

# Terminal 8: Support Service
./gradlew :services:support-service:bootRun

# Terminal 9: Notification Service
./gradlew :services:notification-service:bootRun
```

### Bước 3: Kiểm Tra Các Services Đã Up

Truy cập **Service Registry**: http://localhost:8761

Tất cả các services (trừ admin-portal) phải có trạng thái **UP**.

### Kiểm Tra API Gateway

```shell script
curl http://localhost:8080/actuator/health
```

## 🎯 Cách 2: Chạy bằng IntelliJ IDEA + Spring Boot Plugin

### Bước 1: Cài Đặt Spring Boot Plugin

1. **File** → **Settings** → **Plugins**
2. Tìm **Spring Boot** plugin
3. Click **Install** (nếu chưa cài)
4. Restart IntelliJ

### Bước 2: Tạo Run Configuration cho Từng Service

#### Cách 2a: Sử dụng Run Configuration có sẵn

1. Click dropdown **Run Configuration** (góc trên phải)
2. Chọn service muốn chạy
3. Click **Run** (Shift + F10) hoặc **Debug** (Shift + F9)

#### Cách 2b: Tạo Run Configuration Manual

1. **Run** → **Edit Configurations...**
2. Click **+** → **Spring Boot**
3. Điền thông tin:
    - **Name**: ví dụ "Service Registry"
    - **Main class**: `com.apsas.ServiceRegistryApplication` (hoặc tương tự)
    - **Environment variables**: Để trống (dùng default)
4. Click **Apply** → **OK**

### Bước 3: Khởi Động Services Theo Thứ Tự

**Mở 9 Run Tabs trong IntelliJ** (hoặc sử dụng Services panel):

1. **Service Registry** (8761)
    - Chọn run config "service-registry"
    - Click Run

2. **Config Server** (8888) - Chờ Service Registry UP
    - Chọn run config "config-server"
    - Click Run

3. **API Gateway** (8080) - Chờ Config Server UP
    - Chọn run config "gateway"
    - Click Run

4. **Identity Service** (8081)
    - Chọn run config "identity-service"
    - Click Run

5. **Content Service** (8082)
    - Chọn run config "content-service"
    - Click Run

6. **Submission Service** (8083)
    - Chọn run config "submission-service"
    - Click Run

7. **Evaluation Service** (8084)
    - Chọn run config "evaluation-service"
    - Click Run

8. **Support Service** (8085)
    - Chọn run config "support-service"
    - Click Run

9. **Notification Service** (8086)
    - Chọn run config "notification-service"
    - Click Run

### Bước 4: Kiểm Tra trong IntelliJ

- Mở **View** → **Tool Windows** → **Services**
- Xem trạng thái các services theo thời gian thực

## 📊 Thứ Tự Khởi Động Services

```
┌─────────────────────────────────────┐
│      Docker Infrastructure          │
│ (PostgreSQL, RabbitMQ, Redis, ...)  │
└──────────────┬──────────────────────┘
               ↓
┌──────────────────────────────────┐
│    Service Registry (Eureka)     │
│         Port: 8761               │
└──────────┬───────────────────────┘
           ↓
┌──────────────────────────────────┐
│       Config Server              │
│         Port: 8888               │
└──────────┬───────────────────────┘
           ↓
┌──────────────────────────────────┐
│       API Gateway                │
│         Port: 8080               │
└──────────┬───────────────────────┘
           ↓
    ┌──────┴──────┬─────────┬──────────┬─────────┬──────────┐
    ↓             ↓         ↓          ↓         ↓          ↓
┌────────┐  ┌────────┐  ┌──────────┐  ┌──────┐  ┌──────┐  ┌──────────┐
│Identity│  │Content │  │Submission│  │Evaluation│Support│Notification
│Service │  │Service │  │Service   │  │Service  │Service│ Service
│8081    │  │8082    │  │8083      │  │8084      │8085   │8086
└────────┘  └────────┘  └──────────┘  └──────┘  └──────┘  └──────────┘
```

**Ghi Chú:**

- Services ở mục **Docker Infrastructure** phải UP trước
- **Service Registry** phải UP trước **Config Server** và **API Gateway**
- **Config Server** phải UP trước các **Functional Services**
- Các **Functional Services** có thể khởi động song song sau khi **API Gateway** UP
- **Admin Portal** không cần khởi động cho development

## 📝 Seed Data Có Sẵn

Hệ thống đã được cấu hình với seed data (dữ liệu khởi tạo) tự động được nhập vào database khi các
services khởi động.

### 👥 Người Dùng (Identity Service)

#### Instructors (Giảng Viên)

| Email             | Password           | Tên         | Role       |
|-------------------|--------------------|-------------|------------|
| instructor1@apsas | SecurePassword123! | Tuấn Nguyễn | INSTRUCTOR |
| instructor2@apsas | SecurePassword123! | Hương Vũ    | INSTRUCTOR |
| instructor3@apsas | SecurePassword123! | Vinh Trần   | INSTRUCTOR |

#### Content Providers (Nhà Cung Cấp Nội Dung)

| Email                  | Password           | Tên     | Role             |
|------------------------|--------------------|---------|------------------|
| contentprovider1@apsas | SecurePassword123! | Minh Lê | CONTENT_PROVIDER |
| contentprovider2@apsas | SecurePassword123! | Lan Đỗ  | CONTENT_PROVIDER |

#### Students (Sinh Viên)

| Email           | Password           | Tên         | Role    |
|-----------------|--------------------|-------------|---------|
| student1@apsas  | SecurePassword123! | An Trần     | STUDENT |
| student2@apsas  | SecurePassword123! | Quâng Phạm  | STUDENT |
| student3@apsas  | SecurePassword123! | Bình Ngô    | STUDENT |
| student4@apsas  | SecurePassword123! | Duy Lâm     | STUDENT |
| student5@apsas  | SecurePassword123! | Hải Phan    | STUDENT |
| student6@apsas  | SecurePassword123! | Linh Võ     | STUDENT |
| student7@apsas  | SecurePassword123! | Nam Bùi     | STUDENT |
| student8@apsas  | SecurePassword123! | Phúc Đặng   | STUDENT |
| student9@apsas  | SecurePassword123! | Quỳnh Trịnh | STUDENT |
| student10@apsas | SecurePassword123! | Thảo Hoàng  | STUDENT |

### 📚 Bài Tập (Content Service)

Hệ thống có sẵn **5 bài tập lập trình** cơ bản:

| # | Tiêu Đề                     | Độ Khó | Nhà Cung Cấp           | Điểm Tối Đa | Mô Tả                 |
|---|-----------------------------|--------|------------------------|-------------|-----------------------|
| 1 | Hello World                 | EASY   | contentprovider1@apsas | 10          | In ra "Hello, World!" |
| 2 | Tính Tổng Hai Số            | EASY   | contentprovider2@apsas | 15          | Đọc 2 số, in ra tổng  |
| 3 | Kiểm Tra Số Chẵn Hay Lẻ     | EASY   | contentprovider1@apsas | 15          | Kiểm tra chẵn/lẻ      |
| 4 | Tìm Số Lớn Nhất Trong Ba Số | EASY   | contentprovider2@apsas | 20          | Tìm max của 3 số      |
| 5 | Tính Giai Thừa (Factorial)  | MEDIUM | contentprovider1@apsas | 25          | Tính n!               |

**Chi tiết các bài tập:**

- Mỗi bài tập có **12 test cases** (6 công khai + 6 ẩn)
- Hỗ trợ các ngôn ngữ: C, C++, Java, Kotlin, JavaScript, TypeScript
- Mỗi test case có timeout (2000ms) và memory limit (256MB)

### 🎓 Kỹ Năng Lập Trình (Skills)

Hệ thống có sẵn **8 kỹ năng** được ánh xạ với các bài tập:

1. **Basic Output** - In ra dữ liệu
2. **Basic Input** - Đọc dữ liệu
3. **Arithmetic Operations** - Phép toán cơ bản
4. **Conditional Logic** - Lệnh if/else
5. **Loops and Iteration** - Vòng lặp
6. **Recursion** - Hàm đệ quy
7. **Variables and Data Types** - Biến và kiểu dữ liệu
8. **Mathematical Calculation** - Tính toán toán học

### 📖 Hướng Dẫn (Tutorials)

Hệ thống có sẵn **8 hướng dẫn chi tiết** bằng Markdown:

1. **Hướng Dẫn In Ra Dữ Liệu** - Giới thiệu print/printf/cout
2. **Hướng Dẫn Đọc Dữ Liệu** - Giới thiệu input/scanf/cin
3. **Hướng Dẫn Phép Toán Cơ Bản** - Các phép +, -, *, /, %
4. **Hướng Dẫn Điều Kiện** - If/else và toán tử so sánh
5. **Hướng Dẫn Vòng Lặp** - For/while/do-while
6. **Hướng Dẫn Hàm Đệ Quy** - Recursion và base case
7. **Hướng Dẫn Biến và Kiểu Dữ Liệu** - Variables declaration
8. **Hướng Dẫn Tính Toán Toán Học** - Math library functions

### 📊 Bài Nộp (Submissions)

Hệ thống có sẵn **10 bài nộp ví dụ** từ các sinh viên khác nhau:

- **6 bài PASSED** (100% test cases)
- **1 bài PARTIAL** (91.7% test cases - timeout issue)
- **1 bài FAILED** (0% test cases - missing I/O)
- Các bài nộp bằng **nhiều ngôn ngữ khác nhau** (Python, C, C++, Java, JavaScript, Kotlin)

**Hữu ích để:**

- Tham khảo cách triển khai khác nhau
- Kiểm tra công cụ chấm điểm (Evaluation Service)
- Kiểm tra giao diện hiển thị kết quả

## ✅ Kiểm Tra Lúc Startup

### 1. Kiểm Tra Docker

```shell script
curl http://localhost:5432  # PostgreSQL
curl http://localhost:5672  # RabbitMQ
curl http://localhost:6379  # Redis
curl http://localhost:8025  # Mailpit
```

### 2. Kiểm Tra Services

```shell script
# Service Registry
curl http://localhost:8761/eureka/apps

# API Gateway Health
curl http://localhost:8080/actuator/health

# Các Services
curl http://localhost:8081/actuator/health  # Identity
curl http://localhost:8082/actuator/health  # Content
curl http://localhost:8083/actuator/health  # Submission
curl http://localhost:8084/actuator/health  # Evaluation
curl http://localhost:8085/actuator/health  # Support
curl http://localhost:8086/actuator/health  # Notification
```

### 3. Kiểm Tra Seed Data

```shell script
# Login với một user
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"student1@apsas","password":"SecurePassword123!"}'

# Lấy danh sách bài tập
curl http://localhost:8080/api/assignments \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>"
```

## 🆘 Troubleshooting

| Vấn Đề                               | Nguyên Nhân                       | Giải Pháp                                           |
|--------------------------------------|-----------------------------------|-----------------------------------------------------|
| Docker service không khởi động       | Docker daemon chưa chạy           | `docker-compose -f docker-compose.dev.yaml up -d`   |
| Service Registry không nhận services | Services chưa register            | Chờ 30-60 giây, refresh http://localhost:8761       |
| Config Server lỗi                    | Service Registry chưa UP          | Khởi động Service Registry trước                    |
| API Gateway lỗi 503                  | Microservices chưa UP             | Kiểm tra lại thứ tự khởi động                       |
| Database connection error            | PostgreSQL chưa UP                | Kiểm tra `docker ps` và chạy `docker-compose up -d` |
| Seed data không tồn tại              | Database initialization chưa xong | Chờ service up hoàn toàn (1-2 phút)                 |
