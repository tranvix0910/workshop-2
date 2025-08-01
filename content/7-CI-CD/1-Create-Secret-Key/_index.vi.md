---
title: "Tạo Secret Key"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 7.1 </b> "
---

#### Secret Key Github

Truy cập vào Settings của Github `https://github.com/settings/profile` chọn `Developer settings`.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/1.png)

Chọn `Personal access tokens` -> `Tokens (classic)`

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/2.png)

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/3.png)

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/4.png)

Sau đó Github sẽ yêu cầu chúng ta đăng nhập

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/5.png)

Cấu hình theo hình dưới. Vì CodeBuild chỉ cần quyền commit vào repository nên chỉ cần cấu hình các quyền repo là đủ.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/6.png)

Tiếp theo chọn `Generate token` để tạo token mới.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/7.png)

Sau khi tạo token mới, Github sẽ hiển thị token mới. Chúng ta cần lưu ý lưu token này vì sau đó sẽ không thể hiển thị lại token này.

Tiếp theo chúng ta tiến hành lưu Github Token vào Secrets Manager. Truy cập vào AWS và tìm service Secrets Manager.

Chọn `Store a new secret`

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/8.png)

Chọn `Secret type` là `Other type of secret` và nhập tên `GITHUB_TOKEN` và nhập token Github vào `Secret value`.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/9.png)

Chọn `Next` để đặt tên và lưu token vào Secrets Manager.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/10.png)

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/11.png)

Như vậy là chúng ta đã lưu token Github vào Secrets Manager thành công.

#### Secret Key SonarQube

Truy cập vào server SonarQube bằng domain mà bạn đã triển khai và tiến hành tạo User mới.

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/12.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/13.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/14.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/15.png)

Sau khi tạo User mới, chúng ta tiến hành đăng nhập và tạo Token với User mới vừa tạo.

Truy cập `My Account` -> `Security` -> `Generate Tokens`

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/16.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/17.png)

Tiến hành tạo Token mới và lưu lại Token.

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/18.png)

Truy cập vào AWS và tìm service Secrets Manager và làm tương tự như lưu Github Token.

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/8.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/19.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/20.png)

Như vậy các Secret Key đã được tạo và lưu vào Secrets Manager.
