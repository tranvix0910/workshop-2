---
title: "Cấu hình CodeBuild"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 7.3 </b> "
---

Trong phần này chúng ta sẽ tiến hành tạo CodeBuild project và cấu hình theo các stage mà chúng ta đã đề cập trước đó.

#### Tạo Connection 

Truy cập vào CodeBuild ở phần Settings chọn `Connections` và tạo mới một connection với tên `workshop-2-github-connection`.

![Create Connection](/images/7-CI-CD/3-CodeBuild/3.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/4.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/5.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/6.png)

Nếu bạn chưa thiết lập kết nối với GitHub, hãy nhấn vào nút Install a new app để bắt đầu quá trình tích hợp. Việc này sẽ giúp CodeBuild có thể truy cập vào repository GitHub của bạn một cách an toàn.

Trong trường hợp bạn đã kết nối trước đó, chỉ cần chọn ứng dụng đã được cài đặt sẵn trong danh sách như hình minh họa, không cần thực hiện lại bước cài đặt.

![Create Connection](/images/7-CI-CD/3-CodeBuild/7.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/8.png)

Như vậy chúng ta đã tạo được connection với GitHub và có thể sử dụng nó trong CodeBuild.

#### Cấu hình CodeBuild Frontend

Truy cập vào CodeBuild và tạo mới một project với tên `workshop-2-shopnow-frontend`. Cấu hình theo các bước sau:

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/1.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/2.png)

Cấu hình Source với Github Connection vừa tạo.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/12.png)

Sau khi ấn chọn `Manage account credentials` chúng ta sẽ được redirect đến một trang khác và chúng ta sẽ chọn Github Connection vừa tạo.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/18.png)

Ấn `Save` và sẽ được thông báo kết nối thành công đến Github như hình ảnh.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/19.png)

Tiếp theo chúng ta sẽ cấu hình Trigger để CodeBuild có thể tự động trigger khi có Tag mới trong repository GitHub.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/14.png)

Event type: `PUSH` → Chọn loại sự kiện GitHub Webhook sẽ kích hoạt build, ở đây là khi có một push mới lên repo.

Filter group 1:

- Condition: `START_BUILD` → Nghĩa là điều kiện để bắt đầu một build mới.

- Type: `HEAD_REF` → Loại giá trị cần lọc, ở đây là HEAD_REF, tương ứng với nhánh hoặc tag vừa được push.

- Pattern: `^refs/tags/.*` → Regex này sẽ khớp với tất cả các tag Git như `refs/tags/v1.0.0`, `refs/tags/release-1`, v.v.

Như vậy khi chúng ta push một tag như v1.0.0 thì CodeBuild sẽ tự động trigger và build.


![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/15.png)

Tiếp theo chúng ta sẽ cấu hình các thành phần như sau:

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/9.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/10.png)

Chú ý phần Role name chúng ta sẽ thêm Policy vừa tạo vào Role này.

Tiếp theo chúng ta sẽ cấu hình Environment với các biến môi trường cần thiết.

| Name | Value | Type
|------|-------|-----
| REACT_APP_BASE_API_URL | https://kong-proxy.tranvix.click/api | Plaintext
| SONAR_HOST_URL | https://sonarqube.tranvix.click | Plaintext
| ECR_REPOSITORY_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-frontend | Plaintext
| ECR_LOGIN_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com | Plaintext
| CONFIG_REPO_URL | https://github.com/tranvix0910/shopnow-frontend-config.git | Plaintext
| AWS_ACCOUNT_ID | <ACCOUNT_ID> | Plaintext
| AWS_DEFAULT_REGION | ap-southeast-1 | Plaintext

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/11.png)

Ở bước này, chúng ta sẽ chọn cách cấu hình các bước build cho CodeBuild. AWS cung cấp hai tùy chọn:

- `Insert build commands`: Viết lệnh build trực tiếp trong giao diện cấu hình dự án.

- `Use a buildspec file`: Sử dụng file YAML tên buildspec.yml chứa toàn bộ lệnh build — đây là cách tối ưu và có thể kiểm soát bằng Git.

Vì chúng ta sẽ định nghĩa pipeline trong file buildspec.yml đặt trong root của source code, nên hãy chọn:

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/13.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/16.png)

Như vậy chúng ta đã tạo Project CodeBuild thành công.

Sau khi tạo Project tiến hành gán IAM Policy cho Role CodeBuild.

```bash
aws iam attach-role-policy --role-name codebuild-workshop-2-shopnow-frontend-service-role --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/workshop-2-shopnow-codebuild-policy
```

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/23.png)

Như vậy chúng ta đã tạo project CodeBuild cho Frontend thành công.

#### Cấu hình CodeBuild cho User Service

Tạo project CodeBuild với tên `workshop-2-shopnow-user-service`.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/28.png)

Chọn đến Repository chứa mã nguồn của User Service.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/29.png)

Cấu hình CodeBuild chỉ Trigger khi có Tag được tạo.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/30.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/31.png)

Cấu hình Environment với các biến môi trường cần thiết.

| Name | Value | Type
|------|-------|-----
| SONAR_HOST_URL | https://sonarqube.tranvix.click | Plaintext
| ECR_REPOSITORY_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-user-service | Plaintext
| ECR_LOGIN_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com | Plaintext
| CONFIG_REPO_URL | https://github.com/tranvix0910/shopnow-backend-config.git | Plaintext
| AWS_ACCOUNT_ID | <ACCOUNT_ID> | Plaintext
| AWS_DEFAULT_REGION | ap-southeast-1 | Plaintext


![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/35.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/32.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/33.png)

Tiến hành thêm Policy vào Role CodeBuild.

```bash
aws iam attach-role-policy --role-name codebuild-workshop-2-user-service-service-role --policy-arn arn:aws:iam::022499043310:policy/workshop-2-shopnow-codebuild-policy
```

Như vậy chúng ta đã tạo project CodeBuild cho User Service thành công.

Các Service còn lại cũng được cấu hình tương tự, chỉ cần chọn đúng Repository và cấu hình Trigger và Environment cho phù hợp.



















