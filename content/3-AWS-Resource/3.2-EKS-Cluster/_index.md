---
title: "Create ECR Repository and EKS Cluster"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 3.2 </b> "
---

#### ECR Repository

Create ECR Repository using AWS CLI

```bash
aws ecr create-repository --repository-name shopnow/shopnow-frontend --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-config-server --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-discovery-server --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-product-service --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-user-service --region ap-southeast-1
aws ecr create-repository --repository-name shopnow/shopnow-shopping-cart-service --region ap-southeast-1
```

After successful creation, you will get the following result:

![create-ecr-repository](/images/3-AWS-Resource/3.2-EKS-Cluster/1.png)

![create-ecr-repository-2](/images/3-AWS-Resource/3.2-EKS-Cluster/2.png)

#### EKS Cluster

Next, we will create EKS Cluster using eksctl.

```bash
eksctl create cluster --name workshop-2-cluster --region ap-southeast-1 --without-nodegroup
```

![create-eks-cluster](/images/3-AWS-Resource/3.2-EKS-Cluster/3.png)

eksctl will proceed to create a CloudFormation Stack to create the EKS Cluster.

![create-eks-cluster-2](/images/3-AWS-Resource/3.2-EKS-Cluster/4.png)

To be able to access the EKS Cluster, we need to update kubeconfig.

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

Here we see the Cluster doesn't have nodes yet, we will create node group using eksctl. Besides creating node group using eksctl cli, we can configure a yaml file to create node group ensuring it's more visual.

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

Configure yaml file to create node group.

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

Check if the yaml configuration file has been created successfully or not.

```bash
eksctl create nodegroup --config-file node-group.yaml --dry-run
```

![check-config](/images/3-AWS-Resource/3.2-EKS-Cluster/8.png)

Proceed to apply the yaml configuration file.

```bash
eksctl create nodegroup --config-file node-group.yaml
```

Similar to creating the Cluster, eksctl also proceeds to create a CloudFormation Stack to create the node group.

![apply-config](/images/3-AWS-Resource/3.2-EKS-Cluster/9.png)

![create-node-group](/images/3-AWS-Resource/3.2-EKS-Cluster/10.png)

Check if the node group has been created successfully or not.

```bash
eksctl get nodegroup --cluster workshop-2-cluster --region ap-southeast-1
```

![get-node-group](/images/3-AWS-Resource/3.2-EKS-Cluster/11.png)

```bash
kubectl get nodes
```

![get-nodes](/images/3-AWS-Resource/3.2-EKS-Cluster/12.png)

Thus we have successfully created the EKS Cluster and the nodes have been initialized successfully. 