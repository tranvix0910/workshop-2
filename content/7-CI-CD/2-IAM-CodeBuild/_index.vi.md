---
title: "Cấu hình IAM cho CodeBuild"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: " <b> 7.2 </b> "
---

Để AWS CodeBuild có thể hoạt động đầy đủ trong quá trình build và deploy, chúng ta cần cấu hình một Policy với các quyền tối thiểu cần thiết. Cụ thể, policy này sẽ cho phép:

- Đăng nhập vào Amazon ECR để push image.
- Truy cập các secret lưu trữ trong AWS Secrets Manager.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowECRLogin",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "ECRPushImage",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart"
      ],
      "Resource": "arn:aws:ecr:ap-southeast-1:<ACCOUNT_ID>:repository/shopnow/shopnow-*"
    },
    {
      "Sid": "SecretsAccess",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:<ACCOUNT_ID>:secret:workshop-2-shopnow*"
    }
  ]
}
```

**Giải thích các quyền:**

- **AllowECRLogin** : Cho phép CodeBuild thực hiện lệnh aws ecr get-login-password để đăng nhập vào Amazon ECR. Lưu ý: `ecr:GetAuthorizationToken` là hành động mức toàn cục (global), bắt buộc phải dùng `"Resource": "*"` — không thể giới hạn theo repository.

- **ECRPushImage** : Cho phép đẩy Docker image lên ECR repository cụ thể. Bao gồm các quyền cần thiết để upload layer và ghi metadata cho image.

- **SecretsAccess** : Cấp quyền truy xuất các secret từ AWS Secrets Manager. Điều này cho phép CodeBuild lấy các thông tin như GitHub token, SonarQube token… được lưu trữ dưới tên bắt đầu bằng workshop-2-shopnow.

Sau khi gán Policy này cho IAM Role của CodeBuild, bạn có thể triển khai toàn bộ pipeline build + push image + cập nhật cấu hình Helm một cách tự động và bảo mật.

Tạo Policy với tên `workshop-2-shopnow-codebuild-policy` và thêm các quyền như trong đoạn code trên.

```bash
aws iam create-policy --policy-name workshop-2-shopnow-codebuild-policy --policy-document file://workshop-2-shopnow-codebuild-policy.json
```

![Create Policy](/images/7-CI-CD/2-IAM-CodeBuild/1.png)





