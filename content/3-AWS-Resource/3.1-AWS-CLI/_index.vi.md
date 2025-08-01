---
title: "Cài đặt AWS CLI và eksctl"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 3.1 </b> "
---

#### Cài đặt AWS CLI
Chúng ta sẽ cài đặt AWS CLI trên các nền tảng khác nhau:

- Linux

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64-2.0.30.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

- MacOS

```bash
sudo ln -s /folder/installed/aws-cli/aws /usr/local/bin/aws
sudo ln -s /folder/installed/aws-cli/aws_completer /usr/local/bin/aws_completer
```

- Windows

```bash
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

Sau khi cài đặt thành công, chúng ta có thể kiểm tra bằng lệnh:

```bash
aws --version
```

![aws-cli-version](/images/3-AWS-Resource/3.1-AWS-CLI/1.png)

#### Cài đặt eksctl

Tiếp theo, chúng ta sẽ cài đặt eksctl để tạo và quản lý EKS Cluster.

- Linux/Unix
```bash
# for ARM systems, set ARCH to: `arm64`, `armv6` or `armv7`
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"

# (Optional) Verify checksum
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" | grep $PLATFORM | sha256sum --check

tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz

sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl
```

- MacOS

```bash
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl
```

- Windows

```bash
choco install eksctl
```

Sau khi cài đặt thành công, chúng ta có thể kiểm tra bằng lệnh:

```bash
eksctl version
```

![eksctl-version](/images/3-AWS-Resource/3.1-AWS-CLI/2.png)

Để có thể thực hiện được các lệnh của eksctl, chúng ta cần cấu hình AWS CLI với Access Key và Secret Key của User trên AWS, nên chúng ta cần tạo User mới và cấp quyền AdministratorAccess ( Không khuyến khích sử dụng quyền này trong thực tế ) cho User đó.

Đầu tiên, truy cập vào IAM Console, tạo User mới và cấp quyền AdministratorAccess.

![create-user](/images/3-AWS-Resource/3.1-AWS-CLI/3.png)

Tick chọn vào `Provide user access to the AWS Management Console` để có thể tạo custom password cho User.

![create-user-2](/images/3-AWS-Resource/3.1-AWS-CLI/4.png)

![create-user-3](/images/3-AWS-Resource/3.1-AWS-CLI/5.png)

Sau đó ấn Next sẽ tới phần `Add user to group`, nếu bạn có một Group đã được tạo sẵn, bạn có thể chọn vào Group đó, nếu không bạn có thể gán quyền trực tiếp cho User đó ở mục `Attach policies directly`.

![create-user-4](/images/3-AWS-Resource/3.1-AWS-CLI/6.png)

![create-user-5](/images/3-AWS-Resource/3.1-AWS-CLI/7.png)

Sau khi ấn Next, sẽ tới phần Review và ấn Create để tạo User.

![create-user-6](/images/3-AWS-Resource/3.1-AWS-CLI/8.png)

Như vậy User đã được tạo thành công.

![create-user-7](/images/3-AWS-Resource/3.1-AWS-CLI/9.png)

Để có thể sử dụng AWS CLI, chúng ta cần tạo Access Key và Secret Key, truy cập vào User vừa tạo.

![create-user-8](/images/3-AWS-Resource/3.1-AWS-CLI/10.png)

Chọn mục `Security Credentials` và ấn vào nút `Create access key`.

![create-access-key](/images/3-AWS-Resource/3.1-AWS-CLI/11.png)

![create-access-key-2](/images/3-AWS-Resource/3.1-AWS-CLI/12.png)

Chọn `Command line interface` và Next.

![create-access-key-3](/images/3-AWS-Resource/3.1-AWS-CLI/13.png)

![create-access-key-4](/images/3-AWS-Resource/3.1-AWS-CLI/14.png)

Ấn `Create access key` để tạo Access Key và Secret Key.

![create-access-key-5](/images/3-AWS-Resource/3.1-AWS-CLI/15.png)

Bạn có thể tải file về để lưu trữ hoặc copy Access Key và Secret Key để sử dụng.

Tiếp theo, chúng ta sẽ cấu hình AWS CLI với Access Key và Secret Key.

```bash
aws configure
```

Sau đó nhập Access Key và Secret Key vào, default region là `ap-southeast-1` và default output là `json`.

![aws-configure](/images/3-AWS-Resource/3.1-AWS-CLI/16.png)

Tiếp theo, chúng ta sẽ kiểm tra xem cấu hình AWS CLI có thành công hay không.

```bash
aws sts get-caller-identity
```

![aws-configure-2](/images/3-AWS-Resource/3.1-AWS-CLI/17.png)

Như vậy là chúng ta đã cấu hình AWS CLI thành công.

Kiểm tra eksctl đã được cấu hình thành công hay chưa.

```bash
eksctl get cluster
```

![eksctl-get-cluster](/images/3-AWS-Resource/3.1-AWS-CLI/18.png)

Như vậy là chúng ta đã cấu hình eksctl thành công.

#### Cài đặt kubectl

Chúng ta sẽ cài đặt kubectl để quản lý EKS Cluster.

- Linux

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

kubectl version --client
```

- MacOS

```bash
brew install kubectl

kubectl version --client
```

- Windows

```bash
choco install kubectl

kubectl version --client
```

Sau khi cài đặt thành công, chúng ta có thể kiểm tra bằng lệnh:

```bash
kubectl version --client
```

![kubectl-version](/images/3-AWS-Resource/3.1-AWS-CLI/19.png)







