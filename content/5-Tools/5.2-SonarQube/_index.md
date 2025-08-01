---
title: "Install SonarQube"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

#### Install SonarQube with Helm

Create namespace `sonar`

```bash
kubectl create namespace sonarqube
```

Add SonarQube repository

```bash
helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
helm repo update
```

Install SonarQube with the values.yaml configuration file below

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

Check the installation

```bash
kubectl get all -n sonarqube
```

![install](/images/5-Tools/5.2-SonarQube/2.png)

Next, we will create an Ingress for SonarQube with Domain `sonar.tranvix.click`, ACM Certificate and Public Subnets.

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

Apply the above configuration to create Ingress for SonarQube and check again

```bash
kubectl apply -f sonarqube-ingress.yaml
kubectl get ingress -n sonarqube
```

![install](/images/5-Tools/5.2-SonarQube/3.png)

We need to create a DNS Record in Route 53 to access SonarQube with the domain `sonar.tranvix.click` and configure as follows:

![install](/images/5-Tools/5.2-SonarQube/4.png)

Then we proceed to access SonarQube with the domain `sonar.tranvix.click`.

![install](/images/5-Tools/5.2-SonarQube/5.png)

We will login with the `admin` account and the password is the password configured in the `values.yaml` file.

![install](/images/5-Tools/5.2-SonarQube/6.png)

Thus, we have successfully installed and accessed SonarQube. 