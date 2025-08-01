---
title : "CI/CD Pipeline"
date :  "`r Sys.Date()`" 
weight : 2 
chapter : false
pre : " <b> 2.2 </b> " 
---

Dự án Shopnow mã nguồn được quản lý trên GitHub, nơi các Developer sẽ commit và push code vào repository. Dự án bao gồm Frontend và Backend nên quá trình CI/CD sẽ được thực hiện riêng cho 2 phần nhưng kiến trúc là như nhau. Để thuận tiện cho việc triển khai pipeline, chúng ta sẽ tiến hành tạo tag khi muốn quy trình CI/CD được kích hoạt. Do đó, sơ đồ kiến trúc sẽ được thực hiện như sau:

![CI/CD Pipeline](/images/2-High-Level-Design/2.2-CI-CD-Pipeline/1.png)

Hệ thống được cấu hình để kích hoạt AWS CodeBuild mỗi khi có sự kiện được trigger từ repository. CodeBuild sẽ triển khai toàn bộ workflow từ source code management đến thực hiện build processes và SonarQube để đảm bảo code quality. Cuối cùng, container images được build, scan và push lên Amazon ECR để sẵn sàng cho việc triển khai lên môi trường EKS. Sau khi Image được build thành công CodeBuild sẽ tiến hành đẩy Image Tag mới vào repository chứa file value.yaml để ArgoCD có thể deploy lên môi trường EKS. Như vậy quy trình CI sẽ do CodeBuild thực hiện, còn quy trình CD sẽ do ArgoCD thực hiện.

#### Workflow Chi Tiết

Trong dự án Shopnow, AWS CodeBuild được cấu hình để thực hiện toàn bộ quy trình CI/CD. Mỗi khi có sự kiện được trigger từ repository (chẳng hạn khi có tag mới trong GitHub), CodeBuild sẽ thực hiện các bước sau:

1. **Pull code từ repository**: CodeBuild clone mã nguồn từ GitHub repository.

2. **Cài đặt dependencies**: Cài đặt các thư viện và công cụ cần thiết cho quá trình build.

3. **Quét và kiểm tra chất lượng mã với SonarQube**: Phân tích code quality, security vulnerabilities, và code coverage.

4. **Build Docker image từ mã nguồn**: Tạo container image với tag version tương ứng.

5. **Đẩy image lên Amazon ECR**: Push image đã được scan lên ECR registry.

6. **Cập nhật tag image trong file cấu hình (values.yaml)**: Tự động cập nhật image tag mới vào repository chứa Helm charts.

7. **Commit và push file cấu hình đã cập nhật về GitHub**: Để ArgoCD có thể phát hiện thay đổi và triển khai.

Quy trình này đảm bảo tính tự động hóa hoàn toàn từ code commit đến deployment, với sự phân tách rõ ràng giữa CI (CodeBuild) và CD (ArgoCD).

#### AWS CodeBuild

![AWS CodeBuild](/images/2-High-Level-Design/2.2-CI-CD-Pipeline/3.png)

AWS CodeBuild là một dịch vụ build hoàn toàn được quản lý, cho phép bạn biên dịch mã nguồn, chạy kiểm thử và tạo các artifact sẵn sàng triển khai. Không giống như các máy chủ build truyền thống, CodeBuild không yêu cầu bạn phải provision hay quản lý bất kỳ máy chủ nào. Bạn chỉ cần định nghĩa file cấu hình `buildspec.yml` để mô tả chi tiết các bước cần thực hiện trong quá trình build.

Các đặc điểm chính của AWS CodeBuild:

**Buildspec File (buildspec.yml)**: Đây là file cấu hình nằm trong repository, định nghĩa các bước như cài đặt phụ thuộc, build Docker image, quét mã nguồn bằng SonarQube hoặc Trivy, và đẩy image lên Amazon ECR.

**Tích hợp với IAM**: CodeBuild sử dụng IAM Role được cấp quyền để truy cập các dịch vụ khác như ECR, S3, hoặc Secrets Manager một cách an toàn.

**Tùy chọn môi trường build**: Bạn có thể sử dụng môi trường build chuẩn do AWS cung cấp, hoặc tùy chỉnh Docker Image riêng phù hợp với dự án.

**Logging và Debug**: Toàn bộ log từ quá trình build được gửi về Amazon CloudWatch Logs, giúp dễ dàng theo dõi và debug nếu xảy ra lỗi.

#### Amazon Elastic Container Registry (ECR)

![Amazon ECR](/images/2-High-Level-Design/2.2-CI-CD-Pipeline/4.png)

Amazon ECR là một dịch vụ lưu trữ container registry được quản lý hoàn toàn bởi AWS, cho phép các team phát triển lưu trữ, quản lý và triển khai image container một cách bảo mật và hiệu quả. Trong dự án Shopnow, ECR đóng vai trò là nơi lưu trữ trung tâm cho tất cả các image của Frontend, Backend sau khi được build và scan trong giai đoạn CI/CD.

Lý do lựa chọn Amazon ECR cho dự án Shopnow:

**Tích hợp liền mạch với CodeBuild và EKS**: Sau khi CodeBuild thực hiện thành công bước build và kiểm tra bảo mật container, image sẽ được đẩy (push) trực tiếp lên ECR. Từ đó, EKS có thể pull image này để triển khai ứng dụng.

**Hỗ trợ xác thực IAM**: ECR tích hợp với hệ thống quyền của AWS, giúp quản lý truy cập bảo mật hơn mà không cần tạo user/password riêng cho registry.

**Khả năng mở rộng cao**: ECR có thể xử lý hàng trăm image version khác nhau từ nhiều pipeline, hỗ trợ hiệu quả cho cả các hệ thống microservices lớn.

#### Github Repository

GitHub là nền tảng quản lý mã nguồn phổ biến nhất hiện nay, cung cấp đầy đủ các tính năng hỗ trợ phát triển phần mềm hiện đại như quản lý phiên bản (Git), pull request, issue tracker, CI/CD integration và bảo mật. Với việc AWS CodeCommit không còn được ưu tiên sử dụng, GitHub trở thành lựa chọn hợp lý và tối ưu cho dự án Shopnow. Dựa vào Access Key từ Github, CodeBuild có thể commit lên repository chứa file cấu hình để ArgoCD có thể deploy lên môi trường EKS.

Lý do lựa chọn GitHub cho dự án Shopnow:

**Tính ổn định cao**: GitHub được sử dụng rộng rãi trong cộng đồng phát triển phần mềm và được tích hợp tốt với nhiều công cụ CI/CD như CodeBuild, CodePipeline, Jenkins, GitHub Actions, v.v.

**Quản lý version code rõ ràng**: Các nhóm frontend và backend có thể làm việc trên cùng một repository hoặc tách riêng, sử dụng các nhánh (branches) và thẻ (tags) để kiểm soát phiên bản triển khai.

**Hỗ trợ GitOps Workflow**: GitHub không chỉ lưu trữ mã nguồn ứng dụng mà còn có thể chứa các file cấu hình Kubernetes, Helm Chart hoặc Kustomize, giúp triển khai GitOps với ArgoCD một cách liền mạch.


