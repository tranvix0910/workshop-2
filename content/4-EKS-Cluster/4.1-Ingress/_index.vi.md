---
title: "Cài đặt Ingress Controller"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 4.1 </b> "
---

#### Ingress là gì?

Ingress là một thành phần trong hệ sinh thái Kubernetes, được sử dụng để định tuyến lưu lượng HTTP và HTTPS từ bên ngoài vào bên trong Cluster, tới các Service nội bộ. Thay vì phải tạo nhiều LoadBalancer hoặc mở các NodePort, Ingress cho phép bạn cấu hình tập trung các tuyến (route) cho lưu lượng đến.

Việc định tuyến được kiểm soát thông qua các tài nguyên Ingress, nơi bạn định nghĩa các quy tắc như ánh xạ từ tên miền và đường dẫn đến các Service tương ứng.

Ingress không hỗ trợ phơi bày các cổng hoặc giao thức tùy ý. Nếu bạn cần phơi bày các dịch vụ khác ngoài HTTP/HTTPS (như TCP, UDP), bạn cần sử dụng Service với `type: NodePort` hoặc `type: LoadBalancer`.

#### Kiến trúc hoạt động

Ingress chỉ là một tài nguyên định nghĩa. Để nó hoạt động, bạn cần triển khai **Ingress Controller** – một thành phần đảm nhiệm việc đọc các định nghĩa Ingress và thiết lập cấu hình proxy tương ứng (thường là NGINX, Kong, HAProxy,...).

Dưới đây là sơ đồ kiến trúc minh họa cách Ingress Controller hoạt động:

![Ingress Architecture](https://kubernetes.io/docs/images/ingress.svg)

Một số Ingress Controller phổ biến như:

- **NGINX Ingress Controller** – dựa trên NGINX, được sử dụng rộng rãi.
- **Kong Ingress Controller** – dựa trên Kong Gateway, hỗ trợ API Gateway nâng cao.
- **HAProxy Ingress Controller** – sử dụng HAProxy để xử lý lưu lượng.

{{% notice note %}}
*Ingress là mặt tiền cửa hàng, còn Ingress Controller là người bảo vệ đứng canh cổng*
{{% /notice %}}

#### Cài đặt Helm CLI

- Linux

```bash
wget https://get.helm.sh/helm-v3.17.3-linux-amd64.tar.gz

tar xvf helm-v3.17.3-linux-amd64.tar.gz

sudo mv linux-amd64/helm /usr/bin/
```

- MacOS

```bash
brew install helm
```

- Windows

```bash
choco install kubernetes-helm
```

- Kiểm tra cài đặt

```bash
helm version
```

![helm version](/images/4-EKS-Cluster/4.1-Ingress/1.png)

#### Cài đặt Ingress Controller

Ingress Controller được sử dụng trong Workshop là ALB Ingress Controller, chúng ta sẽ cài đặt nó bằng Helm.

Tạo OIDC Provider

```bash
cluster_name=workshop-2-cluster
oidc_id=$(aws eks describe-cluster --name $cluster_name --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5)
echo $oidc_id
```
![oidc](/images/4-EKS-Cluster/4.1-Ingress/2.png)

```bash
aws iam list-open-id-connect-providers | grep $oidc_id | cut -d "/" -f4

eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve
```
![oidc](/images/4-EKS-Cluster/4.1-Ingress/3.png)

Cài đặt Plugin ALB Ingress Controller, trước tiên cần tạo IAM Policy cho ALB Ingress Controller.

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.13.3/docs/install/iam_policy.json
```

![iam_policy](/images/4-EKS-Cluster/4.1-Ingress/4.png)
Tạo IAM Policy dựa theo file `iam_policy.json`.

```bash
aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json
```

![iam_policy](/images/4-EKS-Cluster/4.1-Ingress/5.png)

- Replace giá trị cluster name, region code, và account ID để tạo IAM Service Account.

```bash
eksctl create iamserviceaccount \
    --cluster=<cluster_name> \
    --namespace=kube-system \
    --name=aws-load-balancer-controller \
    --attach-policy-arn=arn:aws:iam::<account_id>:policy/AWSLoadBalancerControllerIAMPolicy \
    --override-existing-serviceaccounts \
    --region <region> \
    --approve
```

![iam_policy](/images/4-EKS-Cluster/4.1-Ingress/6.png)

- Cài đặt ALB Ingress Controller

```bash
helm repo add eks https://aws.github.io/aws-eks-best-practices/charts
helm repo update
```

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=workshop-2-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --version 1.13.0
```

![helm install](/images/4-EKS-Cluster/4.1-Ingress/7.png)

- Kiểm tra cài đặt

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

![helm install](/images/4-EKS-Cluster/4.1-Ingress/8.png)

Như vậy là chúng ta đã cài đặt thành công ALB Ingress Controller.

#### Lưu ý khi tạo Ingress
Khi tạo Ingress với AWS ALB Ingress Controller, chúng ta có thể sử dụng annotation alb.ingress.kubernetes.io/group.name để chỉ định tên Group. Group này dùng để gom nhiều Ingress lại thành một nhóm logic chung.

**Lợi ích khi dùng chung Group**
Nếu nhiều Ingress được cấu hình với cùng một group.name, ALB Ingress Controller sẽ chỉ tạo một Application Load Balancer (ALB) duy nhất cho cả nhóm. Điều này mang lại các lợi ích sau:

- Tiết kiệm chi phí: Chỉ phải trả tiền cho một ALB thay vì tạo mới cho từng dịch vụ.

- Dễ quản lý: Mỗi dịch vụ (như frontend, backend, auth, API Gateway,...) có thể sử dụng subdomain riêng biệt (ví dụ: frontend.example.com, api.example.com,...) nhưng tất cả đều chia sẻ chung một ALB.

- Cấu hình DNS đơn giản: Chỉ cần tạo các bản ghi CNAME trong Route 53, trỏ các subdomain đến DNS của ALB duy nhất được sinh ra từ group.

**Khi nào không dùng chung Group?**
Ngược lại, nếu bạn đặt mỗi Ingress vào một Group riêng (hoặc không đặt group.name), thì mỗi Ingress sẽ sinh ra một ALB riêng biệt. Khi đó:

- Mỗi dịch vụ sẽ có DNS khác nhau.

- Chi phí tăng do sử dụng nhiều ALB.

- Việc cấu hình DNS phức tạp hơn và khó quản lý.

























