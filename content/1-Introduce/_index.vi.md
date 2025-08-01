---
title : "Giới thiệu"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 1. </b> "
---

ShopNow là một nền tảng thương mại điện tử được thiết kế theo kiến trúc Microservices, cho phép xây dựng một hệ thống linh hoạt, có khả năng mở rộng cao và dễ bảo trì. Hệ thống ShopNow được chia thành các service nhỏ gọn, độc lập và có thể mở rộng riêng biệt. 

Dự án là việc tích hợp chặt chẽ giữa CI/CD pipeline và GitOps workflow để đảm bảo rằng mọi thay đổi về mã nguồn hoặc cấu hình hạ tầng đều được theo dõi, kiểm soát và triển khai một cách tự động. Helm Chart được sử dụng để đóng gói và triển khai các service, giúp quá trình release trở nên đơn giản và có thể lặp lại dễ dàng. 

Ngoài các thành phần cốt lõi, Quy trình CI/CD còn tích hợp thêm SonarQube trong pipeline CI để kiểm soát chất lượng mã nguồn, phát hiện sớm các lỗi, vi phạm quy ước lập trình và lỗ hổng bảo mật. Đồng thời, Kong Gateway được sử dụng làm lớp API Gateway cho toàn bộ hệ thống Microservices, giúp quản lý routing và hỗ trợ mở rộng hệ thống dễ dàng thông qua plugin.

Các phần tiếp theo sẽ giới thiệu chi tiết về kiến trúc của hệ thống, danh sách các service chính, cũng như các công nghệ được áp dụng xuyên suốt dự án như Helm, ArgoCD. Nếu bạn đã thành thạo các khái niệm CI/CD, GitOps, hoặc Microservices, bạn có thể chuyển thẳng đến phần 2. High-Level Design để khám phá chi tiết kiến trúc và quy trình triển khai trong môi trường thực tế.

#### Nội dung

1. [Kiến trúc tổng quan Microservices ShopNow](/1-Introduce/1.1-Overview)
2. [GitOps Workflow](/1-Introduce/1.2-GitOps-Workflow)
3. [Triển khai ứng dụng với ArgoCD và Helm Chart](/1-Introduce/1.3-ArgoCD)
4. [Giới thiệu Kong Gateway](/1-Introduce/1.4-Kong-Gateway)
5. [Giới thiệu SonarQube](/1-Introduce/1.5-SonarQube)



