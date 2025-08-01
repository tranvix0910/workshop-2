---
title: "Triển khai Kong Gateway"
date: "`r Sys.Date()`"
weight: 4
chapter: false
pre: " <b> 6.4 </b> "
---

#### Cài đặt Kong Gateway

Chúng ta sẽ cài đặt Kong Gateway bằng Helm Chart.

Đầu tiên cần truy cập Database PostgreSQL và tạo User và Databae cần thiết.

```sql
CREATE USER kong WITH PASSWORD 'Trandaivi0910@';

CREATE DATABASE kong;

GRANT ALL PRIVILEGES ON DATABASE kong TO kong;

\c kong

GRANT ALL PRIVILEGES ON SCHEMA public TO kong;

GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO kong;

GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO kong;

GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO kong;
```

![Kong Gateway](/images/6-Application/3-Backend-Services/42.png)

Tạo file `values.yaml` với nội dung sau:

```yaml
namespace: kong

ingressController:
  enabled: true

proxy:
  type: ClusterIP
  http:
    enabled: true
    servicePort: 8000
  tls:
    enabled: true
    servicePort: 8443
    containerPort: 8443

admin:
  enabled: true
  type: ClusterIP

  http:
    enabled: true
    servicePort: 8001
    containerPort: 8001
  tls:
    enabled: true
    servicePort: 8444
    containerPort: 8444
  ingress:
    enabled: false

env:
  admin_gui_url: "https://kong-manager.tranvix.click"
  admin_gui_api_url: "https://kong-admin.tranvix.click"

  database: postgres
  pg_database: kong
  pg_user: kong
  pg_password: Trandaivi0910@
  pg_host: postgres.shopnow.svc.cluster.local

manager:
  enabled: true
  type: ClusterIP
  http:
    enabled: true
    servicePort: 8002
    containerPort: 8002
  tls:
    enabled: true
    servicePort: 8445
    containerPort: 8445
  ingress:
    enabled: false
```

Các Ingress sẽ được tạo sau khi cài đặt thành công Kong Gateway. Nên file `values.yaml` sẽ cấu hình `ingress` là `false`.

Thêm Repository vào Helm.

```bash
helm repo add kong https://charts.konghq.com

helm repo update
```

Tạo Namespace `kong` và cài đặt Kong Gateway.

```bash
kubectl create namespace kong
```

Cài đặt Kong Gateway.

```bash
helm install gw kong/kong -f values.yaml -n kong
```

![Kong Gateway](/images/6-Application/3-Backend-Services/43.png)

Kiểm tra Kong Gateway.

```bash
kubectl get all -n kong
```

![Kong Gateway](/images/6-Application/3-Backend-Services/44.png)

Tạo Ingress cho Kong Gateway.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kong-manager-ingress
  namespace: kong
  annotations:
    alb.ingress.kubernetes.io/actions.ssl-redirect: >-
      {"Type": "redirect", "RedirectConfig": {"Protocol": "HTTPS", "Port":
      "443", "Host": "#{host}", "Path": "/#{path}", "Query": "#{query}",
      "StatusCode": "HTTP_301"}}
    alb.ingress.kubernetes.io/certificate-arn: >-
      arn:aws:acm:ap-southeast-1:022499043310:certificate/506d551a-b534-4f5b-af8f-5e8cedfe0e0b
    alb.ingress.kubernetes.io/group.name: shopnow
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/subnets: subnet-0b78796b583490b19, subnet-0e57056ac64de1902, subnet-0501cacaf96e89a09
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: kong-manager.tranvix.click
      http:
        paths:
          - backend:
              service:
                name: gw-kong-manager
                port:
                  number: 8002
            path: /
            pathType: Prefix
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kong-admin-ingress
  namespace: kong
  annotations:
    alb.ingress.kubernetes.io/actions.ssl-redirect: >-
      {"Type": "redirect", "RedirectConfig": {"Protocol": "HTTPS", "Port":
      "443", "Host": "#{host}", "Path": "/#{path}", "Query": "#{query}",
      "StatusCode": "HTTP_301"}}
    alb.ingress.kubernetes.io/certificate-arn: >-
      arn:aws:acm:ap-southeast-1:022499043310:certificate/506d551a-b534-4f5b-af8f-5e8cedfe0e0b
    alb.ingress.kubernetes.io/group.name: shopnow
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/subnets: subnet-0b78796b583490b19, subnet-0e57056ac64de1902, subnet-0501cacaf96e89a09
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: kong-admin.tranvix.click
      http:
        paths:
          - backend:
              service:
                name: gw-kong-admin
                port:
                  number: 8001
            path: /
            pathType: Prefix
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kong-proxy-ingress
  namespace: kong
  annotations:
    alb.ingress.kubernetes.io/actions.ssl-redirect: >-
      {"Type": "redirect", "RedirectConfig": {"Protocol": "HTTPS", "Port":
      "443", "Host": "#{host}", "Path": "/#{path}", "Query": "#{query}",
      "StatusCode": "HTTP_301"}}
    alb.ingress.kubernetes.io/certificate-arn: >-
      arn:aws:acm:ap-southeast-1:022499043310:certificate/506d551a-b534-4f5b-af8f-5e8cedfe0e0b
    alb.ingress.kubernetes.io/group.name: shopnow
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/subnets: subnet-0b78796b583490b19, subnet-0e57056ac64de1902, subnet-0501cacaf96e89a09
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: kong-proxy.tranvix.click
      http:
        paths:
          - backend:
              service:
                name: gw-kong-proxy
                port:
                  number: 8000
            path: /
            pathType: Prefix
```

Apply Ingress.

```bash
kubectl apply -f ingress.yaml
```

![Kong Gateway](/images/6-Application/3-Backend-Services/45.png)

Tạo cách Record Route53 cho các Ingress trên.

| Record | Type | Address |
|--------|------|---------|
| kong-manager.tranvix.click | CNAME | k8s-shopnow-c1f6b5e55e-1627655956.ap-southeast-1.elb.amazonaws.com |
| kong-admin.tranvix.click | CNAME | k8s-shopnow-c1f6b5e55e-1627655956.ap-southeast-1.elb.amazonaws.com |
| kong-proxy.tranvix.click | CNAME | k8s-shopnow-c1f6b5e55e-1627655956.ap-southeast-1.elb.amazonaws.com |

Sau khi thêm các Record thành công, chúng ta có thể truy cập vào giao diện Manager của Kong Gateway với DNS `kong-manager.tranvix.click`.

![Kong Gateway](/images/6-Application/3-Backend-Services/46.png)

Như vậy chúng ta đã cài đặt Kong Gateway thành công.

#### Triển khai API Gateway với Kong Gateway

Kiểm tra lại tên Service và Port của các Service đã triển khai để cấu hình Gateway Service trên Kong Gateway.

![Kong Gateway](/images/6-Application/3-Backend-Services/48.png)

Tạo Gateway Service cho User Service.

![Kong Gateway](/images/6-Application/3-Backend-Services/47.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/49.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/50.png)

Do các Service ở khác Namespace nên host sẽ là `<service-name>.shopnow.svc.cluster.local`.

Sau đó tiến hành Save cấu hình lại.

![Kong Gateway](/images/6-Application/3-Backend-Services/51.png)

Tiếp theo cần tạo Route cho User Service để có thể sử dụng API.

![Kong Gateway](/images/6-Application/3-Backend-Services/52.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/53.png)

Cấu hình theo theo path API của User Service.

![Kong Gateway](/images/6-Application/3-Backend-Services/54.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/55.png)

Nên tắt Strip Path. Khi bật Strip Path, khi gọi API sẽ không có path. Ví dụ: /api/user/signin thành /signin.

![Kong Gateway](/images/6-Application/3-Backend-Services/56.png)

Thực hiện kiểm tra API Gateway xem đã hoạt động chưa.

```bash
curl -X 'POST' 'https://kong-proxy.tranvix.click/api/user/signin' -H 'accept: */*' -H 'Content-Type: application/json' -d '{ "username": "admin", "password": "Trandaivi0910@" }'
```

![Kong Gateway](/images/6-Application/3-Backend-Services/57.png)

Như vậy chúng ta đã cấu hình API Gateway cho User Service thành công.

Tiếp theo cần cấu hình API Gateway cho các Service còn lại.

![Kong Gateway](/images/6-Application/3-Backend-Services/58.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/59.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/60.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/61.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/62.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/63.png)

Như vậy các Service đã được cấu hình API Gateway thành công.

Truy cập Frontend và kiểm tra các API Gateway đã hoạt động chưa bằng cách đăng nhập và kiểm tra sản phẩm.

![Kong Gateway](/images/6-Application/3-Backend-Services/64.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/65.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/66.png)

Lúc này chúng ta sẽ bị lỗi CORS khi call API tới API Gateway.

Để khắc phục lỗi này, chúng ta cần cấu hình CORS cho API Gateway bằng cách cài đặt plugin CORS.

![Kong Gateway](/images/6-Application/3-Backend-Services/67.png)

![Kong Gateway](/images/6-Application/3-Backend-Services/68.png)

Chúng ta tiến hành Enable plugin CORS và cấu hình cho phép tất cả các origin và phương thức.

![Kong Gateway](/images/6-Application/3-Backend-Services/69.png)

Cấu hình Global CORS để cấu hình sử dụng cho tất cả các Service.

![Kong Gateway](/images/6-Application/3-Backend-Services/70.png)

Như vậy chúng ta đã cấu hình CORS cho API Gateway thành công.

Tiến hành đăng nhập lại và đã đăng nhập thành công.

![Kong Gateway](/images/6-Application/3-Backend-Services/71.png)

Danh sách sản phẩm cũng đã được hiển thị.

![Kong Gateway](/images/6-Application/3-Backend-Services/72.png)

Toàn bộ quá trình triển khai ứng dụng từ Frontend đến Backend đã hoàn tất. Tiếp theo chúng ta sẽ cấu hình CI/CD cho ứng dụng.
