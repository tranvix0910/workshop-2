---
title: "Thiết lập EBS Volume"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 4.2 </b> "
---

#### AWS EBS là gì?

![EBS](/images/4-EKS-Cluster/4.2-EBS/1.png)

Amazon Elastic Block Store (EBS) là một dịch vụ lưu trữ dạng block storage do AWS cung cấp, được thiết kế để sử dụng cùng với các máy ảo EC2. Mỗi EBS volume hoạt động tương tự như một ổ đĩa cứng ngoài: nó có thể được gắn vào một EC2 instance và dùng để lưu trữ dữ liệu như hệ điều hành, tệp tin, cơ sở dữ liệu, v.v.

Trong bối cảnh Kubernetes, EBS được sử dụng như một Persistent Volume (PV) — tức là một vùng lưu trữ lâu dài, không bị mất khi Pod bị xoá hoặc Node bị khởi động lại. Điều này rất quan trọng với những ứng dụng cần lưu trữ trạng thái (stateful applications) như cơ sở dữ liệu (MySQL, PostgreSQL, MongoDB, Redis...), hệ thống quản lý nội dung, hoặc các hệ thống xử lý tệp tin.

Tại sao nên sử dụng EBS trong Kubernetes?
- Tự động provision và gắn volume cho Pod thông qua PersistentVolumeClaim (PVC).
- Lưu trữ bền vững — dữ liệu vẫn còn sau khi Pod hoặc Node bị hủy hoặc khởi động lại.
- Hiệu suất cao, độ trễ thấp — phù hợp với các ứng dụng yêu cầu tốc độ truy xuất nhanh.
- Tích hợp tốt với EKS — do AWS phát triển và hỗ trợ trực tiếp.

#### EBS CSI Driver là gì?

Trong Kubernetes, để kết nối và quản lý volume EBS, bạn cần một driver gọi là: EBS CSI Driver (Container Storage Interface Driver)

Đây là một thành phần trung gian giúp Kubernetes giao tiếp với dịch vụ EBS của AWS. EBS CSI Driver chịu trách nhiệm:

- Tự động tạo EBS volume khi PVC được tạo
- Gắn volume vào Node mà Pod đang chạy
- Gỡ bỏ hoặc xóa volume khi không còn sử dụng

Khi Pod yêu cầu lưu trữ thông qua PVC, Kubernetes sẽ dựa vào CSI Driver để thực hiện các thao tác thực tế với dịch vụ EBS phía AWS.

![EBS CSI Driver](https://blog.techiescamp.com/content/images/2024/10/eks-ebs-csi-driver.gif)
Source: Techies Camp

Giải thích sơ đồ:

1. Pod gửi yêu cầu lưu trữ bằng PersistentVolumeClaim.

2. Kubernetes API Server nhận yêu cầu và chuyển tiếp đến EBS CSI Driver.

3. CSI Driver gửi lệnh lên AWS để tạo một EBS Volume tương ứng.

4. Volume được gắn vào Node nơi Pod chạy.

5. Pod có thể đọc/ghi dữ liệu trực tiếp vào EBS Volume như một ổ đĩa.

#### Cài đặt EBS CSI Driver

- Tạo IAM Service Account

```bash
eksctl create iamserviceaccount \
        --name ebs-csi-controller-sa \
        --namespace kube-system \
        --cluster workshop-2-cluster \
        --role-name AmazonEKS_EBS_CSI_DriverRole \
        --role-only \
        --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
        --approve
```

![iam_policy](/images/4-EKS-Cluster/4.2-EBS/2.png)

- Cài đặt EBS CSI Driver, thay thế `<account_id>` bằng account ID của bạn.

```bash
eksctl create addon --name aws-ebs-csi-driver --cluster workshop-2-cluster --service-account-role-arn arn:aws:iam::<account_id>:role/AmazonEKS_EBS_CSI_DriverRole --force
```

![iam_policy](/images/4-EKS-Cluster/4.2-EBS/3.png)

- Kiểm tra cài đặt

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

![iam_policy](/images/4-EKS-Cluster/4.2-EBS/4.png)
