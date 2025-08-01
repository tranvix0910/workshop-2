---
title: "Triển khai Frontend"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 6.1 </b> "
---

#### Build Image

Truy cập vào nơi chứa mã nguồn của Frontend, kiểm tra file .env và trỏ về địa chỉ triển khai API của Kong Gateway `kong-proxy.tranvix.click`.

![Edit .env](/images/6-Application/1-Frontend/1.png)

Sau đó chúng ta truy cập vào ECR nơi chứa image của Frontend và xem các thông tin cần thiết. Truy cập vào ECR chọn `shopnow/shopnow-frontend` và chọn `View push commands`.

![ECR](/images/6-Application/1-Frontend/2.png)

![View push commands](/images/6-Application/1-Frontend/3.png)

Dựa vào hướng dẫn trên, chúng ta sẽ sử dụng lệnh sau để build image:

```bash
docker build -t <account_id>.dkr.ecr.<region>.amazonaws.com/shopnow/shopnow-frontend:v1 .
```
![Build image](/images/6-Application/1-Frontend/4.png)

{{% notice note %}}
Lưu ý để build được Image cần phải cài đặt Docker trên máy. Nếu sử dụng Windows có thể cài đặt Docker Desktop. [Cách cài đặt Docker](https://docs.docker.com/engine/install/)
{{% /notice %}}

Sau khi build xong, chúng ta sẽ tiến hành đăng nhập và push image lên ECR bằng lệnh:

```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account_id>.dkr.ecr.<region>.amazonaws.com

docker push <account_id>.dkr.ecr.<region>.amazonaws.com/shopnow/shopnow-frontend:v1
```

![Push image](/images/6-Application/1-Frontend/5.png)

Sau khi push xong, chúng ta sẽ truy cập vào ECR và xem kết quả.

![ECR](/images/6-Application/1-Frontend/6.png)

#### Triển khai Frontend với ArgoCD

Trước khi triển khai Frontend với ArgoCD, chúng ta cần tạo Project trong ArgoCD với file YAML sau:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: shopnow
  namespace: argocd
spec:
  description: Project for ShopNow apps
  sourceRepos:
    - '*'
  destinations:
    - namespace: shopnow
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

```
kubectl apply -f project.yaml
```

Tạo namespace `shopnow` trong Kubernetes.

```
kubectl create namespace shopnow
```

Bạn cần truy cập vào Repository `shopnow-frontend-config` và để cấu hình một số thành phần như Subnet và ARN của Certificate để có thể triển khai Ingress cho Frontend.

![Subnet](/images/6-Application/1-Frontend/18.png)

Chú ý để version của Image Frontend là `v1` ở file `values.yaml`.

![Version](/images/6-Application/1-Frontend/10.png)

Truy cập vào ArgoCD và tạo mới một Application với cấu hình file YAML sau:

![ArgoCD](/images/6-Application/1-Frontend/7.png)

![Create Application](/images/6-Application/1-Frontend/8.png)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-frontend
  namespace: argocd
spec:
  destination:
    namespace: shopnow
    server: https://kubernetes.default.svc
  source:
    path: shopnow-frontend-chart
    repoURL: https://github.com/tranvix0910/shopnow-frontend-config.git
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
        - ../shopnow-frontend-config/overlays/production/values.yaml
      values: |
        image:
          repository: "<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/shopnow/shopnow-frontend"
  project: shopnow
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Copy file YAML trên vào ArgoCD và tạo mới một Application.

![ArgoCD](/images/6-Application/1-Frontend/9.png)

Tiến hành `Save` và kiểm tra thông tin của Application.

![ArgoCD](/images/6-Application/1-Frontend/11.png)

![ArgoCD](/images/6-Application/1-Frontend/12.png)

Sau khi tạo xong, chúng ta sẽ tiến hành kiểm tra trong ArgoCD.

![ArgoCD](/images/6-Application/1-Frontend/13.png)

![ArgoCD](/images/6-Application/1-Frontend/14.png)

Như vậy, chúng ta đã triển khai Frontend với ArgoCD thành công.

Tiến hành thêm Record vào Route 53 để trỏ về Frontend với Domain `shopnow.tranvix.click`.

![Route 53](/images/6-Application/1-Frontend/16.png)

![Route 53](/images/6-Application/1-Frontend/15.png)

Sau khi thêm xong, tiến hành truy cập vào `https://shopnow.tranvix.click` và kiểm tra kết quả.

![Frontend](/images/6-Application/1-Frontend/17.png)

Như vậy, chúng ta đã triển khai Frontend với ArgoCD thành công.
