---
title: "Cấu hình Storage Classes"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 4.3 </b> "
---

#### StorageClass là gì?

Trong Kubernetes, StorageClass là cách để định nghĩa các cấp độ dịch vụ lưu trữ khác nhau mà cluster hỗ trợ. Thay vì gắn trực tiếp một loại volume cụ thể cho mỗi PersistentVolumeClaim (PVC), bạn có thể sử dụng StorageClass để:

- Chỉ định loại ổ đĩa cần dùng (ví dụ: gp2, gp3, io1… trong AWS EBS)

- Định nghĩa chính sách reclaim (giữ lại hay xóa volume sau khi PVC bị xóa)

- Cấu hình kích thước mặc định, vùng (AZ), IOPS, v.v.

#### Liên kết với Amazon EBS

Như bạn đã biết từ phần trước, Kubernetes sử dụng EBS CSI Driver để tạo và quản lý EBS volume. Để việc này diễn ra tự động, bạn cần định nghĩa một StorageClass sử dụng EBS CSI Driver.

Khi Pod tạo PVC và chỉ định StorageClass, CSI Driver sẽ:

1. Dựa trên thông tin trong StorageClass để gọi AWS API tạo volume.

2. Gắn volume đó vào node chứa Pod.

3. Tự động unmount và xóa khi không còn cần.

#### Cấu hình StorageClass cho EBS CSI Driver

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer


