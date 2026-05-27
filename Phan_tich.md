Phần 1 - Phân tích logic
Phân tích các thách thức kiểm thử khi hệ thống có nhiều service giao tiếp với nhau. Giải thích tại sao chỉ sử dụng Unit
Test là chưa đủ để đảm bảo chất lượng hệ thống và nêu vai trò của Integration Test, API Test và End-to-End Test.

-> Unit Test (kiểm thử đơn vị) tập trung vào từng thành phần nhỏ nhất (hàm, lớp) trong cô lập. Tuy nhiên, trong hệ thống
Microservices (UserService, BookingService, NotificationService) giao tiếp qua API REST, Unit Test có những hạn chế
nghiêm trọng:

Không kiểm tra được sự tương tác (Integration): Unit Test thường dùng Mock để giả lập các service khác. Do đó, bạn không
bao giờ thực sự kiểm tra xem BookingService có gọi đúng endpoint của NotificationService hay không, hoặc cấu trúc JSON
có khớp nhau không.

Không phát hiện lỗi cấu hình: Lỗi về network, timeout, hoặc cấu hình sai trong các file application.yml giữa các service
không thể bị phát hiện bởi Unit Test.

Phần 2 - Thiết kế chiến lược kiểm thử

1. Mô hình Test Pyramid
Unit Test (: Kiểm thử logic hàm, service đơn lẻ. Sử dụng JUnit 5 và Mockito
Integration/API Test (Thân kim tự tháp - Tỷ lệ 20%): Kiểm thử tương tác giữa Service và DB, hoặc giữa các API. Sử dụng
@DataJpaTest, @WebMvcTest và REST Assured

2. Công cụ hỗ trợ
JUnit 5: Framework kiểm thử chính
Mockito: Giả lập các dependencies trong Unit Test
AssertJ: Viết các câu lệnh assert dễ đọc, tự nhiên
Spring Boot Test: Cung cấp context cho Integration Test
JaCoCo: Công cụ đo lường độ phủ code (Coverage report)

3. Chiến lược đo lường với JaCoCo
Thiết lập ngưỡng (threshold) trong build tool (Maven/Gradle)
Kiểm soát các "cung đường" khó (nhánh điều kiện) để đảm bảo không đạt 80% Line Coverage bằng cách chỉ test luồng thành
công

4. Kiểm thử giao tiếp API
Sử dụng REST Assured để validate phản hồi của các REST API
Sử dụng Contract Testing (nếu cần mở rộng) để đảm bảo các Service hiểu đúng giao thức của nhau

5. Tự động hóa trong CI/CD
Tích hợp bộ test vào pipeline
Fail build nếu không đạt ngưỡng Coverage đã đặt ra (ví dụ 80% line, 70% branch)