---
title: "Tạo ECR Repository và EKS Cluster"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 3.2 </b> "
---

#### ECR Repository

Tạo ECR Repository bằng AWS CLI

```bash
aws ecr create-repository --repository-name shopnow/shopnow-frontend --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-config-server --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-discovery-server --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-product-service --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-user-service --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-shopping-cart-service --region ap-southeast-1
```

Sau khi tạo thành công, sẽ được kết quả như sau:

![create-ecr-repository](/images/3-AWS-Resource/3.2-EKS-Cluster/1.png)

![create-ecr-repository-2](/images/3-AWS-Resource/3.2-EKS-Cluster/2.png)

#### EKS Cluster

Tiếp theo, chúng ta sẽ tạo EKS Cluster bằng eksctl.

```bash
eksctl create cluster --name workshop-2-cluster --region ap-southeast-1 --without-nodegroup
```

![create-eks-cluster](/images/3-AWS-Resource/3.2-EKS-Cluster/3.png)

eksctl sẽ tiến hành tạo một CloudFormation Stack để tạo EKS Cluster.

![create-eks-cluster-2](/images/3-AWS-Resource/3.2-EKS-Cluster/4.png)

Để có thể truy cập vào EKS Cluster, chúng ta cần update kubeconfig.

```bash
aws eks update-kubeconfig --name workshop-2-cluster --region ap-southeast-1
```

![update-kubeconfig](/images/3-AWS-Resource/3.2-EKS-Cluster/5.png)

```bash
kubectl config get-contexts
```

```bash
kubectl cluster-info
```

![cluster-info](/images/3-AWS-Resource/3.2-EKS-Cluster/6.png)

```bash
kubectl get nodes
```

![get-nodes](/images/3-AWS-Resource/3.2-EKS-Cluster/7.png)

Ở đây ta thầy Cluster chưa có node, chúng ta sẽ tạo node group bằng cách sử dụng eksctl. Ngoài cách tạo node group bằng eksctl cli, chúng ta có thể cấu hình file yaml để tạo node group đảm bảo trực quan hơn.

```bash
eksctl create nodegroup \
--cluster=workshop-2-cluster \
--region=ap-southeast-1 \
--name=workshop-2-node-group \
--node-type=t3.large \
--nodes=2 \
--nodes-min=1 \
--nodes-max=4 \
--node-volume-size=20 \
--node-volume-type=gp3 \
--node-private-networking \
--managed \
--enable-ssm \
--ssh-access=false
```

Cấu hình file yaml để tạo node group.

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: workshop-2-cluster
  region: ap-southeast-1
  version: "1.32"

vpc:
  cidr: "192.168.0.0/16"
  nat:
    gateway: Single

managedNodeGroups:
  - name: workshop-2-node-group
    instanceType: t3.large
    desiredCapacity: 3
    minSize: 3
    maxSize: 6

    volumeSize: 20
    volumeType: gp3
    volumeIOPS: 3000
    volumeThroughput: 125
    volumeEncrypted: true

    privateNetworking: true
    
    availabilityZones: ["ap-southeast-1a", "ap-southeast-1b", "ap-southeast-1c"]
    
    ssh:
      allow: false
```

Kiểm tra cấu hình file yaml đã được tạo thành công hay chưa.

```bash
eksctl create nodegroup --config-file node-group.yaml --dry-run
```

![check-config](/images/3-AWS-Resource/3.2-EKS-Cluster/8.png)

Tiến hành apply cấu hình file yaml.

```bash
eksctl create nodegroup --config-file node-group.yaml
```

Tương tự với cách tạo Cluster, eksctl cũng tiến hành tạo CloudFormation Stack để tạo node group.

![apply-config](/images/3-AWS-Resource/3.2-EKS-Cluster/9.png)

![create-node-group](/images/3-AWS-Resource/3.2-EKS-Cluster/10.png)

Kiểm tra node group đã được tạo thành công hay chưa.

```bash
eksctl get nodegroup --cluster workshop-2-cluster --region ap-southeast-1
```

![get-node-group](/images/3-AWS-Resource/3.2-EKS-Cluster/11.png)

```bash
kubectl get nodes
```

![get-nodes](/images/3-AWS-Resource/3.2-EKS-Cluster/12.png)

Như vậy ta đã tạo được EKS Cluster và các node được khởi tạo thành công.
















