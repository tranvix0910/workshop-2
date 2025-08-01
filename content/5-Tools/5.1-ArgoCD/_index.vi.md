---
title: "Cài đặt ArgoCD"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

#### Cài đặt ArgoCD

Tạo namespace `argocd`

```bash
kubectl create namespace argocd
```

Cài đặt ArgoCD

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

![install](/images/5-Tools/5.1-ArgoCD/1.png)

Kiểm tra cài đặt

```bash
kubectl get all -n argocd
```

![install](/images/5-Tools/5.1-ArgoCD/2.png)

Tiếp theo chúng ta cần cấu hình tạo Ingress cho ArgoCD để có thể truy cập vào ArgoCD.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  namespace: argocd
  name: ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/subnets: subnet-00502d28cf8623a99, subnet-00f29dc65958e83c4, subnet-0b4dd832c80661a42
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-southeast-1:022499043310:certificate/e17ff586-7489-44cb-a355-e1ab72675102
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    alb.ingress.kubernetes.io/group.name: shopnow
    alb.ingress.kubernetes.io/actions.ssl-redirect: >-
        {
            "Type": "redirect",
            "RedirectConfig": {
                "Protocol": "HTTPS",
                "Port": "443",
                "Host": "#{host}",
                "Path": "/#{path}",
                "Query": "#{query}",
                "StatusCode": "HTTP_301"
            }
        }
spec:
  ingressClassName: alb
  rules:
     - host: argocd.tranvix.click
       http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 443 
```

Dựa theo cấu hình trên bạn sẽ thấy chúng ta cần cấu hình các Public Subnet và ACM Certificate. Chúng ta sẽ tiến hành cáu hình các resource này trước.

Truy cập vào VPC để lấy các Public Subnet ID.

![install](/images/5-Tools/5.1-ArgoCD/3.png)

Tiếp theo chúng ta tiến hành truy cập vào ACM để để lấy ARN của Certificate mà chúng ta đã tạo ở phần trước [3.5 Tạo Route 53 Hosted Zone và ACM Certificate](/3-AWS-Resource/3.5-Route53).

Tiến hành apply config trên để tạo Ingress cho ArgoCD và kiểm tra lại

```bash
kubectl apply -f argocd-ingress.yaml
kubectl get ingress -n argocd
```

![install](/images/5-Tools/5.1-ArgoCD/4.png)

Chúng ta cần tạo Record DNS trong Route 53 để có thể truy cập vào ArgoCD với tên miền `argocd.tranvix.click` và cấu hình như sau:

![install](/images/5-Tools/5.1-ArgoCD/5.png)

Sau đó chúng ta tiến hành truy cập vào ArgoCD với tên miền `argocd.tranvix.click`.

Tuy nhiên lúc này chúng ta sẽ gặp lỗi khi truy cập vào ArgoCD.

![install](/images/5-Tools/5.1-ArgoCD/6.png)

ArgoCD gặp lỗi *ERR_TOO_MANY_REDIRECTS* là do xung đột trong việc xử lý TLS (HTTPS). 

Nguyên nhân là: ArgoCD mặc định tự xử lý TLS termination và sẽ tự động chuyển hướng (redirect) từ HTTP sang HTTPS. Nhưng khi bạn sử dụng Ingress Controller (ví dụ như ALB hoặc NGINX) cũng xử lý TLS termination và chỉ giao tiếp với backend ArgoCD qua HTTP, thì lúc này ArgoCD vẫn tiếp tục chuyển hướng HTTP → HTTPS. Điều đó khiến trình duyệt bị vòng lặp chuyển hướng và xuất hiện lỗi *ERR_TOO_MANY_REDIRECTS*.

Để giải quyết vấn đề này, chúng ta cần cấu hình tắt xử lý HTTPS trong ArgoCD bằng cách thiết lập biến cấu hình `--insecure` thành `true`. Điều này được thực hiện thông qua việc sửa ConfigMap YAML để cung cấp biến môi trường phù hợp cho argo-server.

```bash
kubectl edit configmap argocd-cmd-params-cm -n argocd -o yaml
```

Thêm dòng này bên dưới cùng:

```yaml
data:  
  server.insecure: "true"
```

![install](/images/5-Tools/5.1-ArgoCD/7.png)

Tiến hành Save và đóng lại file.

![install](/images/5-Tools/5.1-ArgoCD/8.png)

Sau khi thêm dòng này, chúng ta tiến hành restart lại ArgoCD.

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

Tiến hành truy cập lại ArgoCD với tên miền `argocd.tranvix.click` và đã không còn lỗi.

![install](/images/5-Tools/5.1-ArgoCD/9.png)

Để đăng nhập vào ArgoCD, chúng ta cần lấy tài khoản và mật khẩu.

```bash
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

![install](/images/5-Tools/5.1-ArgoCD/10.png)

Tiến hành đăng nhập với tài khoản `admin` và mật khẩu vừa lấy được.

![install](/images/5-Tools/5.1-ArgoCD/11.png)

Như vậy chúng ta đã cài đặt thành công và truy cập thành công vào ArgoCD.





















