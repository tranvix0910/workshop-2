---
title: "Install ArgoCD"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### Install ArgoCD

Create namespace `argocd`

```bash
kubectl create namespace argocd
```

Install ArgoCD

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

![install](/images/5-Tools/5.1-ArgoCD/1.png)

Check installation

```bash
kubectl get all -n argocd
```

![install](/images/5-Tools/5.1-ArgoCD/2.png)

Next we need to configure creating Ingress for ArgoCD to be able to access ArgoCD.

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

Based on the above configuration you will see we need to configure Public Subnets and ACM Certificate. We will proceed to configure these resources first.

Access VPC to get Public Subnet IDs.

![install](/images/5-Tools/5.1-ArgoCD/3.png)

Next we proceed to access ACM to get the ARN of the Certificate we created in the previous section [3.5 Create Route 53 Hosted Zone and ACM Certificate](/3-AWS-Resource/3.5-Route53).

Proceed to apply the above config to create Ingress for ArgoCD and check again

```bash
kubectl apply -f argocd-ingress.yaml
kubectl get ingress -n argocd
```

![install](/images/5-Tools/5.1-ArgoCD/4.png)

We need to create DNS Record in Route 53 to be able to access ArgoCD with domain name `argocd.tranvix.click` and configure as follows:

![install](/images/5-Tools/5.1-ArgoCD/5.png)

Then we proceed to access ArgoCD with domain name `argocd.tranvix.click`.

However at this time we will encounter an error when accessing ArgoCD.

![install](/images/5-Tools/5.1-ArgoCD/6.png)

ArgoCD encounters *ERR_TOO_MANY_REDIRECTS* error due to conflict in TLS (HTTPS) processing.

The reason is: ArgoCD by default handles TLS termination itself and will automatically redirect from HTTP to HTTPS. But when you use Ingress Controller (such as ALB or NGINX) that also handles TLS termination and only communicates with ArgoCD backend via HTTP, then ArgoCD still continues to redirect HTTP → HTTPS. This causes the browser to get stuck in a redirect loop and shows the *ERR_TOO_MANY_REDIRECTS* error.

To solve this issue, we need to configure turning off HTTPS processing in ArgoCD by setting the configuration variable `--insecure` to `true`. This is done through editing the ConfigMap YAML to provide appropriate environment variables for argo-server.

```bash
kubectl edit configmap argocd-cmd-params-cm -n argocd -o yaml
```

Add this line at the bottom:

```yaml
data:  
  server.insecure: "true"
```

![install](/images/5-Tools/5.1-ArgoCD/7.png)

Proceed to Save and close the file.

![install](/images/5-Tools/5.1-ArgoCD/8.png)

After adding this line, we proceed to restart ArgoCD.

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

Proceed to access ArgoCD again with domain name `argocd.tranvix.click` and the error is gone.

![install](/images/5-Tools/5.1-ArgoCD/9.png)

To login to ArgoCD, we need to get the account and password.

```bash
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

![install](/images/5-Tools/5.1-ArgoCD/10.png)

Proceed to login with account `admin` and the password just retrieved.

![install](/images/5-Tools/5.1-ArgoCD/11.png)

Thus we have successfully installed and accessed ArgoCD. 