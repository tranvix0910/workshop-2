---
title : "AWS Architecture"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 2.1 </b> "
---

![AWS EKS](/images/arc-log.png)

ShopNow áp dụng kiến trúc microservices và được triển khai toàn bộ trên Amazon EKS nhằm tận dụng khả năng mở rộng, quản lý và tính sẵn sàng cao của Kubernetes trên AWS.

Các thành phần frontend và backend của hệ thống được đóng gói dưới dạng Helm Chart, giúp chuẩn hóa quá trình triển khai và dễ dàng quản lý phiên bản. Việc triển khai các thành phần này lên EKS được tự động hóa thông qua ArgoCD, đảm bảo tính nhất quán và khả năng kiểm soát cấu hình theo GitOps. Bên cạnh đó, cơ sở dữ liệu PostgreSQL được triển khai riêng biệt bằng Kustomize.

#### AWS EKS (Elastic Kubernetes Service)

![AWS EKS](/images/2-High-Level-Design/2.1-AWS-Architecture/1.png)

AWS EKS là một dịch vụ Kubernetes được quản lý hoàn toàn (managed Kubernetes service) do Amazon Web Services cung cấp. Nó cho phép bạn triển khai, quản lý và mở rộng (scale) các ứng dụng container hóa mà không cần tự vận hành control plane của Kubernetes.

Nếu bạn muốn triển khai Kubernetes trên môi trường on-premise hoặc EC2 thủ công, bạn phải:

- Cài đặt và cấu hình Kubernetes control plane (API server, etcd, scheduler...).

- Quản lý bảo mật, cập nhật, scaling.

- Cấu hình networking (CNI, LoadBalancer, DNS...).

- Tích hợp với IAM, Load Balancer, Autoscaling...

AWS EKS loại bỏ các bước thủ công này bằng cách tự động triển khai và vận hành control plane theo tiêu chuẩn high availability và bảo mật.

EKS tích hợp chặt chẽ với các dịch vụ AWS khác như IAM (quản lý quyền truy cập), VPC (mạng), CloudWatch (giám sát), và ALB (Load Balancer), mang lại khả năng vận hành linh hoạt, bảo mật và mở rộng. Ngoài ra, EKS hỗ trợ đầy đủ các công cụ phổ biến như kubectl, Helm, ArgoCD, giúp dễ dàng tích hợp vào quy trình CI/CD và GitOps. Đây là một lựa chọn lý tưởng để triển khai các ứng dụng container hóa quy mô lớn trên nền tảng đám mây.

#### AWS EKS Components

EKS gồm 2 thành phần chính:

**Control Plane (được AWS quản lý)**

- Bộ não của Kubernetes, vận hành toàn bộ hoạt động của cluster. Bao gồm các thành phần: Kubernetes API server, etcd (storage), controller manager, scheduler.

- Được triển khai trên nhiều Availability Zones (AZ) → Đảm bảo high availability (HA).

- AWS chịu trách nhiệm vận hành, cập nhật, và bảo mật các thành phần này.

**Worker Nodes (do bạn quản lý hoặc dùng AWS Fargate)**

- Là các EC2 instances hoặc serverless pods (Fargate) chạy ứng dụng thực tế, các container (pod) được chạy trên các node này.

- Có thể tạo thủ công hoặc bằng eksctl.

- Kết nối với control plane thông qua kubelet.

- Container runtime: Chạy container (thường là containerd).

- CNI plugin: Thiết lập mạng cho pod (dùng Amazon VPC CNI).

#### eksctl

eksctl là CLI (Command Line Interface) chính thức được cung cấp bởi AWS và Weaveworks để giúp bạn tạo, quản lý và xóa các cụm Kubernetes trên Amazon EKS một cách đơn giản và nhanh chóng. Thay vì phải cấu hình phức tạp bằng tay (qua AWS Console hoặc CloudFormation), bạn chỉ cần vài dòng lệnh hoặc một file YAML với eksctl để tự động tạo toàn bộ kiến trúc cần thiết cho một cụm EKS.

eksctl sử dụng AWS CLI credentials (Access Key và Secret Key) hoặc IAM Role (nếu dùng trong EC2) để thực hiện các lệnh gọi API đến AWS. Các quyền thực hiện được kiểm soát thông qua IAM policy gắn với IAM user hoặc IAM role.

{{% notice note %}}
Để có thể thực hiện các lệnh trên, bạn cần có quyền truy cập vào AWS account của mình thông qua AWS CLI.
{{% /notice %}}

```shell
eksctl create cluster --name workshop-2-cluster --region ap-southeast-1 --without-nodegroup
```

eksctl sẽ khởi tạo một EKS Cluster mới có tên là workshop-2-cluster tại khu vực ap-southeast-1. Cụ thể, AWS sẽ tạo và quản lý phần Control Plane cho bạn, bao gồm các thành phần như API Server, etcd, Controller, và Scheduler.

Bên cạnh đó, eksctl cũng tự động thiết lập một hạ tầng mạng đầy đủ, bao gồm:

- VPC riêng biệt cho cluster,

- Các public và private subnet trải đều trên nhiều Availability Zone,

- Route Table, Security Groups,

- Internet Gateway cho các public subnet,

- NAT Gateway cho các private subnet.

Với flag `--without-nodegroup`, eksctl sẽ không tạo ra các worker node cho cluster.

![eksctl](/images/2-High-Level-Design/2.1-AWS-Architecture/2.png)

Tiếp theo chúng ta sẽ tạo ra các worker node cho cluster bằng cách sử dụng CLI hoặc một file YAML để cấu hình Node Group. Flag `--node-private-networking` sẽ tạo ra các private subnet cho cluster giúp đảm bảo an toàn hơn.

```bash
eksctl create nodegroup \
--cluster=workshop-2-cluster \
--region=ap-southeast-1 \
--name=workshop-2-node-group \
--node-type=t3.medium \
--nodes=3 \
--nodes-min=3 \
--nodes-max=6 \
--node-volume-size=20 \
--node-volume-type=gp3 \
--node-private-networking \
--managed \
--enable-ssm \
--ssh-access=false
```

![eksctl](/images/2-High-Level-Design/2.1-AWS-Architecture/3.png)

#### Route 53

![Route 53](/images/2-High-Level-Design/2.1-AWS-Architecture/4.png)

![Route 53](/images/2-High-Level-Design/2.1-AWS-Architecture/5.png)

Trong quá trình triển khai hệ thống Shopnow trên AWS, việc định tuyến người dùng đến đúng dịch vụ backend hoặc frontend là yếu tố quan trọng, đặc biệt khi hệ thống được triển khai trên EKS và có nhiều dịch vụ nội bộ khác nhau. Để đảm bảo khả năng truy cập ổn định, bảo mật và dễ quản lý tên miền, dự án Shopnow sử dụng Amazon Route 53 kết hợp với Hosted Zone riêng để quản lý DNS cho toàn bộ hệ thống.

Trong kiến trúc dưới đây, Route 53 đóng vai trò là hệ thống DNS trung tâm:

- Khi Ingress Controller được khởi tạo trên EKS, một địa chỉ External Load Balancer (ELB) sẽ được tạo tự động. Route 53 sẽ được cấu hình để ánh xạ domain/subdomain tương ứng đến địa chỉ ELB này thông qua bản ghi A hoặc CNAME.

- Mỗi thành phần của hệ thống (frontend, backend, Keycloak, Kong Gateway, v.v.) đều được gán một subdomain riêng biệt, giúp việc quản lý, giám sát và truy cập trở nên rõ ràng và hiệu quả hơn.

- Hosted Zone của Shopnow (ví dụ: tranvix.click) được tạo trong Route 53 để tập trung quản lý toàn bộ các bản ghi DNS như:

    - `shopnow.tranvix.click` cho giao diện người dùng

    - `kong-proxy.tranvix.click` cho API Gateway

    - `keycloak.tranvix.click` cho dịch vụ xác thực

    - Và các bản ghi khác cho các service nội bộ như user-service, product-service, cart-service...

Thông qua việc sử dụng Route 53 với hosted zone, hệ thống Shopnow đảm bảo:

- Truy cập qua domain rõ ràng, dễ ghi nhớ

- Hỗ trợ dễ dàng việc cấu hình SSL với cert-manager

- Tăng tính sẵn sàng nhờ tích hợp chặt chẽ với các dịch vụ AWS khác

- Dễ dàng mở rộng subdomain khi thêm dịch vụ mới

Kiến trúc DNS này giúp Shopnow có một nền tảng vững chắc để triển khai các hệ thống phân tán, đa dịch vụ, và đảm bảo trải nghiệm liền mạch cho người dùng cuối thông qua tên miền tùy chỉnh.

#### AWS Certificate Manager

![AWS Certificate Manager](/images/2-High-Level-Design/2.1-AWS-Architecture/6.png)

AWS Certificate Manager (ACM) là dịch vụ được AWS cung cấp để quản lý chứng chỉ SSL/TLS một cách tự động và bảo mật. ACM cho phép bạn dễ dàng yêu cầu, cấp phát, cài đặt và gia hạn chứng chỉ số (certificate) dùng để mã hóa giao tiếp giữa client và các dịch vụ như ELB, CloudFront hoặc API Gateway.

Trong hệ thống Shopnow, ACM đóng vai trò trung tâm cấp phát chứng chỉ TLS cho các subdomain như:

- `shopnow.tranvix.click` – Giao diện người dùng frontend.

- `keycloak.tranvix.click` – Dịch vụ xác thực.

- `kong-proxy.tranvix.click` – API Gateway.

Kết hợp với ALB Ingress Controller, ACM giúp hệ thống sử dụng HTTPS hoàn toàn, đảm bảo bảo mật và tăng uy tín người dùng.

**Tại sao sử dụng ACM:**

- Miễn phí cho chứng chỉ public từ AWS.

- Tự động gia hạn chứng chỉ (không cần thao tác thủ công).

- Tích hợp tốt với các dịch vụ AWS như ELB, CloudFront, API Gateway.

- Quản lý tập trung tất cả chứng chỉ trên AWS.

- Tương thích với ALB Ingress Controller khi triển khai EKS.

**Mối liên kết giữa ACM, Ingress và Route 53:**

- Khi một Ingress được khởi tạo trong EKS và gắn với ALB, bạn có thể chỉ định chứng chỉ từ ACM để kích hoạt HTTPS.

- ACM cần được cấp phát trước và liên kết với đúng domain/subdomain trong Route 53.

- Route 53 cung cấp bản ghi DNS xác thực quyền sở hữu domain (DNS validation) để ACM có thể cấp chứng chỉ.




