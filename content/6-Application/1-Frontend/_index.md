---
title: "Frontend Deployment"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 6.1 </b> "
---

#### Build Image

Access the Frontend source code location, check the .env file and point to the Kong Gateway API deployment address `kong-proxy.tranvix.click`.

![Edit .env](/images/6-Application/1-Frontend/1.png)

Then we access the ECR where the Frontend image is stored and view the necessary information. Access ECR, select `shopnow/shopnow-frontend` and choose `View push commands`.

![ECR](/images/6-Application/1-Frontend/2.png)

![View push commands](/images/6-Application/1-Frontend/3.png)

Based on the above instructions, we will use the following command to build the image:

```bash
docker build -t <account_id>.dkr.ecr.<region>.amazonaws.com/shopnow/shopnow-frontend:v1 .
```
![Build image](/images/6-Application/1-Frontend/4.png)

{{% notice note %}}
Note: To build the Image, Docker must be installed on the machine. If using Windows, you can install Docker Desktop. [How to install Docker](https://docs.docker.com/engine/install/)
{{% /notice %}}

After building is complete, we will proceed to login and push the image to ECR using the command:

```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account_id>.dkr.ecr.<region>.amazonaws.com

docker push <account_id>.dkr.ecr.<region>.amazonaws.com/shopnow/shopnow-frontend:v1
```

![Push image](/images/6-Application/1-Frontend/5.png)

After pushing is complete, we will access ECR and view the results.

![ECR](/images/6-Application/1-Frontend/6.png)

#### Deploy Frontend with ArgoCD

Before deploying Frontend with ArgoCD, we need to create a Project in ArgoCD with the following YAML file:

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

Create namespace `shopnow` in Kubernetes.

```
kubectl create namespace shopnow
```

You need to access the `shopnow-frontend-config` Repository and configure some components such as Subnet and Certificate ARN to be able to deploy Ingress for Frontend.

![Subnet](/images/6-Application/1-Frontend/18.png)

Note that the Frontend Image version is `v1` in the `values.yaml` file.

![Version](/images/6-Application/1-Frontend/10.png)

Access ArgoCD and create a new Application with the following YAML configuration file:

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

Copy the above YAML file into ArgoCD and create a new Application.

![ArgoCD](/images/6-Application/1-Frontend/9.png)

Proceed to `Save` and check the Application information.

![ArgoCD](/images/6-Application/1-Frontend/11.png)

![ArgoCD](/images/6-Application/1-Frontend/12.png)

After creation is complete, we will proceed to check in ArgoCD.

![ArgoCD](/images/6-Application/1-Frontend/13.png)

![ArgoCD](/images/6-Application/1-Frontend/14.png)

Thus, we have successfully deployed Frontend with ArgoCD.

Proceed to add a Record to Route 53 to point to Frontend with Domain `shopnow.tranvix.click`.

![Route 53](/images/6-Application/1-Frontend/16.png)

![Route 53](/images/6-Application/1-Frontend/15.png)

After adding is complete, proceed to access `https://shopnow.tranvix.click` and check the results.

![Frontend](/images/6-Application/1-Frontend/17.png)

Thus, we have successfully deployed Frontend with ArgoCD. 