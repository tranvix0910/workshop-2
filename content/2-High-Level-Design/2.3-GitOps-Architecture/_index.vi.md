---
title : "GitOps Architecture"
date :  "`r Sys.Date()`" 
weight : 3 
chapter : false
pre : " <b> 2.3 </b> "
---

Trong phần giới thiệu ở mục [1.2 Giới thiệu về GitOps Workflow](/1-Introduce/1.2-GitOps-Workflow) chúng ta đã nói về GitOps Workflow và quy trình triển khai GitOps. Trong phần này, chúng ta sẽ thực hiện triển khai GitOps trên môi trường AWS EKS với GitOps Agent là ArgoCD.

![GitOps Architecture](/images/2-High-Level-Design/2.3-GitOps-Architecture/1.png)

Tương tự với Workflow trong phần giới thiệu, chúng ta sẽ thực hiện triển khai GitOps sử dụng ArgoCD kết hợp với Helm Chart và Kustomize để quản lý các ứng dụng và hạ tầng trong cụm Kubernetes được triển khai trên AWS EKS.

Trong kiến trúc được đề cập ở trên, quá trình triển khai ứng dụng được tự động hoá thông qua GitOps:

1. Mỗi khi image mới được build và đẩy lên ECR, CodeBuild sẽ tự động cập nhật tag mới vào repository chứa các file Helm chart.

2. ArgoCD, đóng vai trò là GitOps Agent, sẽ theo dõi repository chứa cấu hình này. Khi phát hiện có sự thay đổi (chẳng hạn như tag image mới), ArgoCD sẽ tự động đồng bộ trạng thái cluster với trạng thái được định nghĩa trong Git.

3. Việc triển khai ứng dụng trong hệ thống được quản lý thông qua các đối tượng Application trong ArgoCD. Mỗi Application tương ứng với một microservice và sử dụng Helm Chart để mô tả cấu hình triển khai. Riêng đối với các thành phần cơ sở dữ liệu như PostgreSQL, Kustomize được sử dụng kết hợp để tinh chỉnh cấu hình bằng cách áp dụng cơ chế patch nhằm đảm bảo khả năng tùy biến và tái sử dụng cao cho từng môi trường.

4. Ngoài ra, các hệ thống như Kong Gateway (API Gateway), Prometheus (monitoring), Grafana (visualization), và ELK Stack (logging) cũng được triển khai và quản lý bằng GitOps, đảm bảo tính đồng nhất, có thể kiểm soát và dễ dàng rollback nếu có sự cố.




