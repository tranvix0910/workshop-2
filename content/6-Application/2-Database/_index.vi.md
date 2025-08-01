---
title: "Triển khai Database của hệ thống"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 6.2 </b> "
---

Trong phần này, chúng ta sẽ triển khai các thành phần cơ sở dữ liệu của hệ thống Shopnow bao gồm:

- PostgreSQL dùng cho các dịch vụ microservice.
- MySQL dùng riêng cho Keycloak.
- Realm và cấu hình khởi tạo cho Keycloak.

#### Kustomize

Phần này chúng ta có triển khai Ingress cho Keycloak nên cần phải cấu hình lại file manifest các thành phần đã được đề cập trước như Subnet Public và ARN Certificate của Keycloak `shopnow-keycloak-realms.yaml`.

![Kustomize](/images/6-Application/2-Database/6.png)

![Kustomize](/images/6-Application/2-Database/10.png)

Cấu trúc thư mục của Kustomize như sau:

```txt
shopnow-database-config/
├── kustomize/
│   ├── patches/
│   │   ├── keycloak-realm-configmap.yaml
│   │   ├── shopnow-keycloak-mysql.yaml
│   │   ├── shopnow-keycloak-realms.yaml
│   │   ├── shopnow-postgresql.yaml
│   │   ├── storage-patch.yaml
│   ├── argocd-application.yaml
├── kustomization.yaml
```

Ở file `kustomization.yaml` sẽ có cấu hình như sau:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

metadata:
  name: shopnow-database-services
  namespace: shopnow

resources:
  - shopnow-database-config/kustomize/patches/keycloak-realm-configmap.yaml
  - shopnow-database-config/kustomize/patches/shopnow-keycloak-mysql.yaml
  - shopnow-database-config/kustomize/patches/shopnow-keycloak-realms.yaml
  - shopnow-database-config/kustomize/patches/shopnow-postgresql.yaml
  - shopnow-database-config/kustomize/patches/storage-patch.yaml

namespace: shopnow

images:
  - name: mysql
    newTag: "8.0"
  - name: quay.io/keycloak/keycloak
    newTag: "23.0.3"
  - name: postgres
    newTag: "15"

sortOptions:
  order: fifo
```

Giải thích:

- `resources`: tập hợp các manifest YAML triển khai được cấu hình sẳn để triển khai từng thành phần.

- `images`: override version cho các image Docker.

- `namespace`: mặc định là shopnow – nơi triển khai các database.

- `sortOptions`: đảm bảo thứ tự triển khai theo FIFO (first-in, first-out) để tránh lỗi khởi tạo khi có sự phụ thuộc.

File `argocd-application.yaml` sẽ được sử dụng để đồng bộ với Git và tự động triển khai bằng ArgoCD. 

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-database-services
  namespace: argocd
spec:
  project: shopnow
  source:
    repoURL: https://github.com/tranvix0910/shopnow-backend-config.git
    targetRevision: main
    path: shopnow-database-config
  destination:
    server: https://kubernetes.default.svc
    namespace: shopnow
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  revisionHistoryLimit: 10 
```

Tiếp theo chúng ta sẽ tiến hành triển khai file Application trên ArgoCD.

![ArgoCD](/images/6-Application/2-Database/1.png)

![ArgoCD](/images/6-Application/2-Database/2.png)

![ArgoCD](/images/6-Application/2-Database/3.png)

Tiến hành kiểm tra cấu hình và `Create`.

![ArgoCD](/images/6-Application/2-Database/4.png)

![ArgoCD](/images/6-Application/2-Database/5.png)

Như vậy các Database đã được triển khai thành công.

Tiến hành thêm Record vào Route 53 để trỏ về Keycloak với Domain `keycloak-shopnow.tranvix.click`.

![Route 53](/images/6-Application/2-Database/7.png)

![Route 53](/images/6-Application/2-Database/8.png)

Sau khi thêm xong, tiến hành truy cập vào `https://keycloak-shopnow.tranvix.click` và kiểm tra kết quả.

![Keycloak](/images/6-Application/2-Database/9.png)

Như vậy, chúng ta đã triển khai Keycloak thành công.

Tiến hành đăng nhập vào Keycloak với tài khoản `admin` và mật khẩu `admin`.

![Keycloak](/images/6-Application/2-Database/11.png)

Kiểm tra Realm đã được import thông qua ConfigMap chưa.

![Keycloak](/images/6-Application/2-Database/12.png)

![Keycloak](/images/6-Application/2-Database/13.png)

Realm đã được import thành công.

Như vậy chúng ta đã triển khai Database và Keycloak thành công.

































