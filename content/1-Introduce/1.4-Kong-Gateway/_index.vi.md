---
title : "Giới thiệu Kong Gateway"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 1.4 </b> "
---

Kong Gateway là một API Gateway mã nguồn mở, được thiết kế để đóng vai trò là cổng vào duy nhất (single entry point) cho các hệ thống microservices. Kong cung cấp các tính năng routing, bảo mật, giám sát, mở rộng và quản lý traffic linh hoạt, phù hợp từ startup đến hệ thống doanh nghiệp lớn. Được xây dựng trên nền tảng hiệu suất cao (Nginx + LuaJIT), Kong có khả năng xử lý hàng ngàn requests/s với latency thấp cùng khả năng mở rộng linh hoạt.

![Kong Gateway](/images/1-Introduce/1.4-Kong-Gateway/1.png)

#### Các Thành Phần Chính của Kong Gateway

**1. Core Gateway** với chức năng nhận các HTTP(S) requests, xác thực đầu vào, routing tới dịch vụ nội bộ và trả response về client. Tích hợp và hỗ trợ các protocol như REST, gRPC, GraphQL, TCP.

**2. Plugin System** là điểm mạnh nhất của Kong với hệ sinh thái hơn 400+ plugin (miễn phí và trả phí), giúp dễ dàng thêm các chức năng bảo mật, ghi log, rate limit, cache, transformation, authentication, monitoring. Các plugin tiêu biểu:

- Authentication (JWT/OAuth2, Keycloak, LDAP).
- Rate Limiting, ACL.
- Logging (Syslog, Prometheus, Datadog).

**3. Admin API** cung cấp RESTful API để quản lý dynamic cấu hình – khai báo service, route, enable/disable plugin mà không downtime.

**4. Automate** Hỗ trợ automation/CI-CD thông qua script và tích hợp IaC.

**5. Data Store** Lưu trữ cấu hình toàn bộ routes/services/plugin bằng PostgreSQL hoặc Cassandra.

**6. DB-less Mode** Có thể chạy ở chế độ không cần database (DB-less) cho môi trường stateless, thích hợp với Kubernetes.

**7. Manager UI (Kong Manager)** Giao diện quản trị: Dashboard trực quan (bản enterprise) cho phép quản lý gateway, users, plugin, traffic analytics.

#### Ứng Dụng Điển Hình

- Làm API Gateway cho kiến trúc microservices, bảo vệ các hệ thống backend.

- Quản lý traffic, rate limit, logging và monitoring APIs tập trung.

#### Lưu ý khi cài đặt Kong Gateway

Trong bài Workshop này chúng ta sẽ thực hiện cài đặt Kong Gateway thông qua Helm Chart và triển khai trên EKS. Thực hiện cài đặt Database là PostgreSQL và cấu hình để lưu trữ cấu hình của Kong Gateway, Database sẽ được triển khai trong một pod riêng.

Khi cài đặt Kong Gateway bằng Helm Chart, chúng ta cần cấu hình các file values.yaml chứa các thông tin cần thiết về Kong Manager, Kong Admin API, Kong Proxy, Database. Chúng ta sẽ sử dụng ALB Ingress Controller để có thể truy cập được vào giao diện quản trị của Kong Gateway.

Các bước thực hiện cài đặt sẽ được trình bày chi tiết ở phần ....



