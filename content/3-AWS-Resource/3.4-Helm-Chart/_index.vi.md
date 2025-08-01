---
title: "Helm Chart Repository"
date: "`r Sys.Date()`"
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

Trong phần này, chúng ta sẽ tiến hành tạo repository Helm Chart của Frontend và Backend trên Github.

#### Shopnow Frontend Config

Cấu trúc thư mục như sau:

```txt
shopnow-frontend-config/
├── shopnow-frontend-config/
│   ├── base/
│   │   └── argocd.yaml
│   │       ├── File cấu hình ArgoCD để quản lý deployment tự động cho ứng dụng frontend.
│   │
│   └── overlays/
│       └── production/
│           └── values.yaml
│               ├── File cấu hình giá trị cho môi trường production, override các giá trị mặc định.
│
└── shopnow-frontend-chart/
    ├── templates/
    │   │
    │   ├── deployment.yaml
    │   │   ├── Template tạo Deployment để triển khai ứng dụng React frontend.
    │   │
    │   ├── ingress.yaml
    │   │   ├── Template tạo Ingress để expose frontend service ra bên ngoài cluster.
    │   │
    │   ├── service.yaml
    │   │   ├── Template tạo Service để expose frontend deployment trong cluster.
    │
    ├── charts/
    │   ├── Thư mục chứa các sub-charts (hiện tại trống).
    │
    ├── .helmignore
    │   ├── File định nghĩa các file/thư mục không được include vào Helm chart.
    │
    ├── Chart.yaml
    │   ├── File metadata chính của Helm chart, chứa thông tin về tên, version, dependencies.
    │
    └── values.yaml
        ├── File cấu hình mặc định cho Helm chart, chứa các giá trị có thể override.
```

Tạo repository shopnow-frontend trên Github, bằng cách truy cập đường link sau `github.com/<your-github-username>`. Ví dụ như của mình sẽ là `github.com/tranvix0910`.

![create-repo](/images/3-AWS-Resource/3.4-Helm-Chart/1.png)

Tiến hành đặt tên `shopnow-frontend-config` và chọn `Create repository`.

![create-repo-2](/images/3-AWS-Resource/3.4-Helm-Chart/2.png)

Sau khi tạo repository thành công, bên dưới sẽ có một đoạn hướng dẫn cái push code lên repository.

![create-repo-3](/images/3-AWS-Resource/3.4-Helm-Chart/3.png)

Tiến hành thực hiện theo các bước và repository hiện tại đã có mã nguồn.

![create-repo-4](/images/3-AWS-Resource/3.4-Helm-Chart/4.png)

#### Shopnow Backend Config

Cấu trúc thư mục các Service của Backend như sau:

```txt
shopnow-backend-config/
├── shopnow-user-service-config/
│   ├── base/
│   │   └── argocd.yaml
│   │       ├── File cấu hình ArgoCD để quản lý deployment tự động cho user service, định nghĩa GitOps workflow.
│   │
│   └── overlays/
│       └── production/
│           └── values.yaml
│               ├── File cấu hình giá trị cho môi trường production, override các giá trị mặc định.
│
├── shopnow-user-service-chart/
│   ├── templates/
│   │   ├── _helpers.tpl
│   │   │   ├── File template helper chứa các function và biến dùng chung cho Helm chart của user service.
│   │   │
│   │   ├── configmap.yaml
│   │   │   ├── Template tạo ConfigMap để lưu trữ cấu hình application cho user service.
│   │   │
│   │   ├── deployment.yaml
│   │   │   ├── Template tạo Deployment để triển khai user service với Spring Boot application.
│   │   │
│   │   ├── ingress.yaml
│   │   │   ├── Template tạo Ingress để expose user service API ra bên ngoài cluster với routing rules.
│   │   │
│   │   ├── service.yaml
│   │   │   ├── Template tạo Service để expose user service deployment trong cluster với port mapping.
│   │   │
│   │   └── tests/
│   │       └── test-connection.yaml
│   │           ├── Template tạo test pod để kiểm tra kết nối đến user service API endpoints.
│   │
│   ├── charts/
│   │   ├── Thư mục chứa các sub-charts (hiện tại trống).
│   │
│   ├── .helmignore
│   │   ├── File định nghĩa các file/thư mục không được include vào Helm chart của user service.
│   │
│   ├── Chart.yaml
│   │   ├── File metadata chính của Helm chart cho user service, chứa thông tin về tên, version, dependencies.
│   │
│   └── values.yaml
│       ├── File cấu hình mặc định cho Helm chart của user service, chứa các giá trị có thể override.
│
├── shopnow-cart-service-config/
│   ├── Chứa cấu hình ArgoCD cho shopping cart service, bao gồm base config và production overlays.
│
├── shopnow-product-service-config/
│   ├── Chứa cấu hình ArgoCD cho product service, bao gồm base config và production overlays.
│
├── shopnow-discovery-server-config/
│   ├── Chứa cấu hình ArgoCD cho Eureka discovery server, bao gồm base config và production overlays.
│
├── shopnow-product-service-chart/
│   ├── Chứa Helm chart cho product service, bao gồm templates, values, và metadata cho Kubernetes deployment.
│
├── shopnow-discovery-server-chart/
│   ├── Chứa Helm chart cho discovery server, bao gồm templates, values, và metadata cho Kubernetes deployment.
│
├── shopnow-cart-service-chart/
│   ├── Chứa Helm chart cho shopping cart service, bao gồm templates, values, và metadata cho Kubernetes deployment.
│
└── shopnow-database-config/
    ├── kustomize/
    │   ├── Thư mục chứa các file cấu hình Kustomize cho database deployment.
    │
    ├── kustomization.yaml
    │   ├── File cấu hình chính của Kustomize để quản lý database resources.
    │
    ├── storage-class.yaml
    │   ├── File định nghĩa StorageClass cho persistent volume claims của database.
    │
    └── namespace.yaml
        ├── File định nghĩa namespace cho database deployment.
```

Tạo repository shopnow-frontend trên Github, bằng cách truy cập đường link sau `github.com/<your-github-username>`. Ví dụ như của mình sẽ là `github.com/tranvix0910`.

![create-repo](/images/3-AWS-Resource/3.4-Helm-Chart/1.png)

Tiến hành đặt tên `shopnow-backend-config` và chọn `Create repository`.

![create-repo-2](/images/3-AWS-Resource/3.4-Helm-Chart/5.png)

Sau khi tạo repository thành công, bên dưới sẽ có một đoạn hướng dẫn cái push code lên repository.

![create-repo-3](/images/3-AWS-Resource/3.4-Helm-Chart/6.png)

Tiến hành thực hiện theo các bước và repository hiện tại đã có mã nguồn.

![create-repo-4](/images/3-AWS-Resource/3.4-Helm-Chart/7.png)




