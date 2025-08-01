---
title: "Cài đặt SonarQube"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

#### Cài đặt SonarQube với Helm

Tạo namespace `sonar`

```bash
kubectl create namespace sonarqube
```

Thêm repository SonarQube

```bash
helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
helm repo update
```

Cài đặt SonarQube với file values.yaml được cấu hình bên dưới

```bash
helm install sonarqube sonarqube/sonarqube --namespace sonarqube --values values.yaml
```

```yaml
community:
  enabled: true

persistence:
  enabled: true
  storageClass: ebs-sc  
  accessMode: ReadWriteOnce
  size: 5Gi

postgresql:
  enabled: true
  persistence:
    enabled: true
    storageClass: ebs-sc
    accessMode: ReadWriteOnce
    size: 10Gi

monitoringPasscode: "Trandaivi0910@"

setAdminPassword:
  newPassword: "Trandaivi0910@"
  currentPassword: "admin"
```

![install](/images/5-Tools/5.2-SonarQube/1.png)

Kiểm tra cài đặt

```bash
kubectl get all -n sonarqube
```

![install](/images/5-Tools/5.2-SonarQube/2.png)

Tiếp theo chúng ta tiến hành tạo Ingress cho SonarQube với Domain `sonar.tranvix.click`, ACM Certificate và các Public Subnet.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sonarqube-ingress
  namespace: sonarqube
  annotations:
    alb.ingress.kubernetes.io/actions.ssl-redirect: >-
      {"Type": "redirect", "RedirectConfig": {"Protocol": "HTTPS", "Port":
      "443", "Host": "#{host}", "Path": "/#{path}", "Query": "#{query}",
      "StatusCode": "HTTP_301"}}
    alb.ingress.kubernetes.io/certificate-arn: >-
      arn:aws:acm:ap-southeast-1:022499043310:certificate/e17ff586-7489-44cb-a355-e1ab72675102
    alb.ingress.kubernetes.io/group.name: shopnow
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/subnets: subnet-00502d28cf8623a99, subnet-00f29dc65958e83c4, subnet-0b4dd832c80661a42
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: sonarqube.tranvix.click
      http:
        paths:
          - backend:
              service:
                name: sonarqube-sonarqube 
                port:
                  number: 9000
            path: /
            pathType: Prefix
```

Tiến hành apply config trên để tạo Ingress cho SonarQube và kiểm tra lại

```bash
kubectl apply -f sonarqube-ingress.yaml
kubectl get ingress -n sonarqube
```

![install](/images/5-Tools/5.2-SonarQube/3.png)

Chúng ta cần tạo Record DNS trong Route 53 để có thể truy cập vào SonarQube với tên miền `sonar.tranvix.click` và cấu hình như sau:

![install](/images/5-Tools/5.2-SonarQube/4.png)

Sau đó chúng ta tiến hành truy cập vào SonarQube với tên miền `sonar.tranvix.click`.

![install](/images/5-Tools/5.2-SonarQube/5.png)

Chúng ta sẽ đăng nhập theo tài khoản `admin` và mật khẩu là mật khẩu được cấu hình trong file `values.yaml`.

![install](/images/5-Tools/5.2-SonarQube/6.png)

Như vậy chúng ta đã cài đặt thành công và truy cập thành công vào SonarQube.











