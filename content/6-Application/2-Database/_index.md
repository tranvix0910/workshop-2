---
title: "System Database Deployment"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 6.2 </b> "
---

In this section, we will deploy the database components of the Shopnow system including:

- PostgreSQL used for microservice services.
- MySQL used specifically for Keycloak.
- Realm and initial configuration for Keycloak.

#### Kustomize

In this section, we deploy Ingress for Keycloak so we need to reconfigure the manifest files for the components mentioned before such as Public Subnet and Certificate ARN for Keycloak `shopnow-keycloak-realms.yaml`.

![Kustomize](/images/6-Application/2-Database/6.png)

![Kustomize](/images/6-Application/2-Database/10.png)

The directory structure of Kustomize is as follows:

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

The `kustomization.yaml` file will have the following configuration:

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

Explanation:

- `resources`: collection of pre-configured YAML manifests for deploying each component.

- `images`: override version for Docker images.

- `namespace`: default is shopnow – where databases are deployed.

- `sortOptions`: ensures deployment order follows FIFO (first-in, first-out) to avoid initialization errors when there are dependencies.

The `argocd-application.yaml` file will be used to sync with Git and automatically deploy using ArgoCD.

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

Next, we will proceed to deploy the above Application file in ArgoCD.

![ArgoCD](/images/6-Application/2-Database/1.png)

![ArgoCD](/images/6-Application/2-Database/2.png)

![ArgoCD](/images/6-Application/2-Database/3.png)

Proceed to check the configuration and `Create`.

![ArgoCD](/images/6-Application/2-Database/4.png)

![ArgoCD](/images/6-Application/2-Database/5.png)

Thus, the Databases have been deployed successfully.

Proceed to add a Record to Route 53 to point to Keycloak with Domain `keycloak-shopnow.tranvix.click`.

![Route 53](/images/6-Application/2-Database/7.png)

![Route 53](/images/6-Application/2-Database/8.png)

After adding is complete, proceed to access `https://keycloak-shopnow.tranvix.click` and check the results.

![Keycloak](/images/6-Application/2-Database/9.png)

Thus, we have successfully deployed Keycloak.

Proceed to login to Keycloak with the `admin` account and password `admin`.

![Keycloak](/images/6-Application/2-Database/11.png)

Check if the Realm has been imported through ConfigMap yet.

![Keycloak](/images/6-Application/2-Database/12.png)

![Keycloak](/images/6-Application/2-Database/13.png)

The Realm has been imported successfully.

Thus, we have successfully deployed Database and Keycloak. 