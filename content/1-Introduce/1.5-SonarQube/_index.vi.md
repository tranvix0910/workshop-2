---
title : "Giới thiệu SonarQube"
date :  "`r Sys.Date()`" 
weight : 5 
chapter : false
pre : " <b> 1.5 </b> "
---

SonarQube là nền tảng mã nguồn mở hàng đầu cho continuous code quality inspection, được thiết kế để thực hiện phân tích tĩnh mã nguồn tự động. Với khả năng hỗ trợ hơn 30 ngôn ngữ lập trình, SonarQube giúp phát hiện bugs, security vulnerabilities,... trong quá trình phát triển phần mềm.

Tương tự với Kong Gateway, chúng ta sẽ sử dụng Helm Chart để cài đặt SonarQube. Thực hiện cấu hình Database, Storage và các thành phần cần thiết ở file values.yaml. Sau khi cài đặt thành công chúng ta sẽ tiến hành tạo ALB Ingress Controller để có thể truy cập được vào giao diện quản trị của SonarQube.

#### Các thành phần chính

**Web Server**: Cung cấp giao diện web cho developers và managers để xem báo cáo chất lượng mã, cấu hình hệ thống và quản lý các dự án. Hỗ trợ browsing quality snapshots và thực hiện các configuration changes.

**Compute Engine**: Chịu trách nhiệm xử lý các báo cáo phân tích từ SonarScanners, tính toán metrics và lưu trữ kết quả vào database. Đây là "engine" thực hiện việc convert raw analysis data thành quality snapshots.

**Search Server**: Được hỗ trợ bởi Elasticsearch, cung cấp khả năng tìm kiếm nhanh chóng trong UI cho issues, measures và các thông tin phân tích khác.

**SonarQube Database**: Database lưu trữ toàn bộ thông tin quan trọng của hệ thống như configuration, quality metrics, analysis results và user permissions. Database hỗ trợ PostgreSQL (recommended), Microsoft SQL Server, Oracle.
















