---
title: "Kiểm tra Pipeline"
date: "`r Sys.Date()`"
weight: 5
chapter: false
pre: " <b> 7.5 </b> "
---

#### Kiểm tra Pipeline Frontend

Tiến hành push file buildspec.yml lên repository GitHub.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/20.png)

Tôi đã chuẩn bị 2 file, 1 file là `create-tag.sh` và 1 file là `quick-tag.sh`.

Với `quick-tag.sh` sẽ tự động tăng patch version (v1.0.0 → v1.0.1) và tạo tag và push ngay lập tức. Không cần nhập gì thêm.

Với `create-tag.sh` sẽ cho phép nhập version tùy ý, kiểm tra uncommitted changes, validate format version và hiển thị URL của tag sau khi tạo.

Tiến hành chạy file và kiểm tra pipeline.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/21.png)

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/22.png)

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/24.png)

CodeBuild đã tự động trigger và tiến hành chạy Pipeline.

Có thể xem log tiến trình chạy của pipeline.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/25.png)

Kiểm tra SonarQube, trong phần Projects đã có dự án Shopnow Frontend với các Issues được hiển thị.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/26.png)

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/27.png)

Kiểm tra ECR, trong phần Repositories đã có repository shopnow-frontend với các Image được push lên.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/34.png)

#### Kiểm tra Pipeline Backend

Tiến hành push file buildspec.yml lên repository GitHub.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/1.png)

Tiến hành tạo tag và kiểm tra pipeline.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/2.png)

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/3.png)

Kiểm tra log Build của CodeBuild.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/4.png)

Kiểm tra SonarQube, trong phần Projects đã có dự án Shopnow Backend với các Issues được hiển thị.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/5.png)

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/6.png)

Kiểm tra ECR, trong phần Repositories đã có repository shopnow-backend với các Image được push lên.

![Create CodeBuild Project](/images/7-CI-CD/5-Check-Pipeline/7.png)

Như vậy, cả 2 pipeline đã hoạt động thành công. Các Service khác bạn có thể làm tương tự với các bước hướng dẫn của mình

