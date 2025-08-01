---
title: "Install AWS CLI and eksctl"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 3.1 </b> "
---

#### Install AWS CLI
We will install AWS CLI on different platforms:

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

After successful installation, we can check with the command:

```bash
aws --version
```

![aws-cli-version](/images/3-AWS-Resource/3.1-AWS-CLI/1.png)

#### Install eksctl

Next, we will install eksctl to create and manage EKS Cluster.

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

After successful installation, we can check with the command:

```bash
eksctl version
```

![eksctl-version](/images/3-AWS-Resource/3.1-AWS-CLI/2.png)

To be able to execute eksctl commands, we need to configure AWS CLI with Access Key and Secret Key of the User on AWS, so we need to create a new User and grant AdministratorAccess permission (Not recommended to use this permission in practice) for that User.

First, access the IAM Console, create a new User and grant AdministratorAccess permission.

![create-user](/images/3-AWS-Resource/3.1-AWS-CLI/3.png)

Tick select `Provide user access to the AWS Management Console` to be able to create custom password for the User.

![create-user-2](/images/3-AWS-Resource/3.1-AWS-CLI/4.png)

![create-user-3](/images/3-AWS-Resource/3.1-AWS-CLI/5.png)

Then click Next to go to the `Add user to group` section, if you have a pre-created Group, you can select that Group, if not you can assign permissions directly to that User in the `Attach policies directly` section.

![create-user-4](/images/3-AWS-Resource/3.1-AWS-CLI/6.png)

![create-user-5](/images/3-AWS-Resource/3.1-AWS-CLI/7.png)

After clicking Next, go to the Review section and click Create to create the User.

![create-user-6](/images/3-AWS-Resource/3.1-AWS-CLI/8.png)

Thus the User has been created successfully.

![create-user-7](/images/3-AWS-Resource/3.1-AWS-CLI/9.png)

To be able to use AWS CLI, we need to create Access Key and Secret Key, access the newly created User.

![create-user-8](/images/3-AWS-Resource/3.1-AWS-CLI/10.png)

Select the `Security Credentials` section and click the `Create access key` button.

![create-access-key](/images/3-AWS-Resource/3.1-AWS-CLI/11.png)

![create-access-key-2](/images/3-AWS-Resource/3.1-AWS-CLI/12.png)

Select `Command line interface` and Next.

![create-access-key-3](/images/3-AWS-Resource/3.1-AWS-CLI/13.png)

![create-access-key-4](/images/3-AWS-Resource/3.1-AWS-CLI/14.png)

Click `Create access key` to create Access Key and Secret Key.

![create-access-key-5](/images/3-AWS-Resource/3.1-AWS-CLI/15.png)

You can download the file to save or copy Access Key and Secret Key to use.

Next, we will configure AWS CLI with Access Key and Secret Key.

```bash
aws configure
```

Then enter Access Key and Secret Key, default region is `ap-southeast-1` and default output is `json`.

![aws-configure](/images/3-AWS-Resource/3.1-AWS-CLI/16.png)

Next, we will check if AWS CLI configuration is successful or not.

```bash
aws sts get-caller-identity
```

![aws-configure-2](/images/3-AWS-Resource/3.1-AWS-CLI/17.png)

Thus we have successfully configured AWS CLI.

Check if eksctl has been configured successfully or not.

```bash
eksctl get cluster
```

![eksctl-get-cluster](/images/3-AWS-Resource/3.1-AWS-CLI/18.png)

Thus we have successfully configured eksctl.

#### Install kubectl

We will install kubectl to manage EKS Cluster.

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

After successful installation, we can check with the command:

```bash
kubectl version --client
```

![kubectl-version](/images/3-AWS-Resource/3.1-AWS-CLI/19.png) 