---
title: "Thiết lập pipeline với buildspec.yml"
date: "2025-08-01"
weight: 4
chapter: false
pre: " <b> 7.4 </b> "
---

Trong phần này, bạn sẽ học cách định nghĩa file `buildspec.yml` – blueprint của quá trình CI/CD với AWS CodeBuild. Chúng ta sẽ cấu hình hai pipeline mẫu: một cho Frontend (ReactJS) và một cho Backend (Java Spring Boot).  

Mỗi file đều thực hiện các bước chính như:  

- Cài đặt môi trường.

- Phân tích chất lượng mã nguồn với SonarQube.

- Build Docker image.

- Push image lên ECR.

- Tự động cập nhật Helm Chart trong Git repo cấu hình.


#### Tạo file buildspec.yml cho Frontend ReactJS

Đặt file này tại thư mục gốc của source code frontend:

```yaml
version: 0.2

env:
  secrets-manager:
    GITHUB_TOKEN: "workshop-2-shopnow-github-access-token:GITHUB_TOKEN"
    SONAR_TOKEN: "workshop-2-shopnow-sonarqube-access-token:SONARQUBE_TOKEN"

phases:
  install:
    runtime-versions:
      nodejs: latest
    commands:
      - echo "Installing dependencies..."
      - npm install
      - apt-get update && apt-get install -y git curl unzip openjdk-17-jdk
      - echo "Installing sonar-scanner..."
      - wget --tries=3 https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.1.0.4889-linux-x64.zip
      - unzip sonar-scanner-cli-7.1.0.4889-linux-x64.zip
      - mv sonar-scanner-7.1.0.4889-linux-x64 /opt/sonar-scanner
      - export PATH=$PATH:/opt/sonar-scanner/bin

  pre_build:
    commands:
      - echo "Pre-build steps..."
      - |
        GIT_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")
        GIT_HASH=$(git rev-parse --short HEAD)
        TAG_NAME="${GIT_TAG}_${GIT_HASH}"
        export TAG_NAME
        echo "Using image tag: $TAG_NAME"
      - test -f "package.json" || { echo "Missing package.json"; exit 1; }
      - test -f "Dockerfile" || { echo "Missing Dockerfile"; exit 1; }
      - echo "Running SonarQube analysis..."
      - sonar-scanner -Dsonar.sources="./src/" -Dsonar.projectKey="shopnow-frontend" -Dsonar.projectName="shopnow-frontend" -Dsonar.projectVersion="${TAG_NAME}" -Dsonar.host.url=${SONAR_HOST_URL} -Dsonar.login=${SONAR_TOKEN}
      - echo "Logging into ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_LOGIN_URI

  build:
    commands:
      - echo "Building Docker image..."
      - docker build -t $ECR_REPOSITORY_URI:$TAG_NAME .
      - echo "Running smoke test..."
      - docker run --rm -d --name test-frontend -p 80:80 $ECR_REPOSITORY_URI:$TAG_NAME
      - sleep 5 && curl -f http://localhost:80 || echo "Test failed"
      - docker stop test-frontend || true
      - docker rm test-frontend || true

  post_build:
    commands:
      - echo "Pushing image to ECR..."
      - docker push $ECR_REPOSITORY_URI:$TAG_NAME
      - echo "Updating Helm chart values..."
      - mkdir -p config-repo && cd config-repo
      - git clone $CONFIG_REPO_URL . && git config user.email "tranvix.work@gmail.com"
      - git config user.name "Tran Dai Vi - N22DCCI044"
      - >
        sed -i "s/^  tag.*/  tag: \"$TAG_NAME\"/" shopnow-frontend-chart/values.yaml
      - git add shopnow-frontend-chart/values.yaml
      - git commit -m "Update frontend image version to $TAG_NAME"
      - git remote set-url origin https://$GITHUB_TOKEN@github.com/tranvix0910/shopnow-frontend-config.git
      - git push origin main
      - cd ..
      - echo "Frontend build & deploy completed for tag $TAG_NAME"
```

#### Tạo file buildspec.yml cho Backend Java Spring Boot

Tương tự, đặt file `buildspec.yml` tại thư mục gốc dự án backend:

```yaml
version: 0.2

env:
  secrets-manager:
    GITHUB_TOKEN: "workshop-2-shopnow-github-access-token:GITHUB_TOKEN"
    SONAR_TOKEN: "workshop-2-shopnow-sonarqube-access-token:SONARQUBE_TOKEN"

phases:
  install:
    runtime-versions:
      java: corretto17
    commands:
      - echo "Installing Maven & sonar-scanner..."
      - apt-get update && apt-get install -y git curl unzip maven
      - wget --tries=3 https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.1.0.4889-linux-x64.zip
      - unzip sonar-scanner-cli-7.1.0.4889-linux-x64.zip
      - mv sonar-scanner-7.1.0.4889-linux-x64 /opt/sonar-scanner
      - export PATH=$PATH:/opt/sonar-scanner/bin

  pre_build:
    commands:
      - echo "Pre-build steps..."
      - |
        GIT_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")
        GIT_HASH=$(git rev-parse --short HEAD)
        TAG_NAME="${GIT_TAG}_${GIT_HASH}"
        export TAG_NAME
        echo "Using image tag: $TAG_NAME"
      - test -f "pom.xml" || { echo "Missing pom.xml"; exit 1; }
      - test -f "Dockerfile" || { echo "Missing Dockerfile"; exit 1; }
      - echo "Building Java app..."
      - mvn clean package -DskipTests
      - echo "Running SonarQube analysis..."
      - sonar-scanner -Dsonar.projectKey="shopnow-user-service" -Dsonar.projectName="shopnow-user-service" -Dsonar.projectVersion="${TAG_NAME}" -Dsonar.sources=src/main/java -Dsonar.java.binaries=target -Dsonar.host.url=${SONAR_HOST_URL} -Dsonar.login=${SONAR_TOKEN}
      - echo "Logging into ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_LOGIN_URI

  build:
    commands:
      - echo "Building Docker image..."
      - docker build -t $ECR_REPOSITORY_URI:$TAG_NAME .
      - echo "Running health check..."
      - docker run --rm -d --name user-service -p 5865:5865 $ECR_REPOSITORY_URI:$TAG_NAME
      - sleep 10 && curl -f http://localhost:5865/actuator/health || echo "Health check failed"
      - docker stop user-service || true
      - docker rm user-service || true

  post_build:
    commands:
      - echo "Pushing image to ECR..."
      - docker push $ECR_REPOSITORY_URI:$TAG_NAME
      - echo "Updating Helm chart values..."
      - mkdir -p config-repo && cd config-repo
      - git clone $CONFIG_REPO_URL . && git config user.email "tranvix.work@gmail.com"
      - git config user.name "Tran Dai Vi - N22DCCI044"
      - >
        sed -i "s/^  tag.*/  tag: \"$TAG_NAME\"/" shopnow-user-service-chart/values.yaml
      - git add shopnow-user-service-chart/values.yaml
      - git commit -m "Update Java service image version to $TAG_NAME"
      - git remote set-url origin https://$GITHUB_TOKEN@github.com/tranvix0910/shopnow-backend-config.git
      - git push origin main
      - cd ..
      - echo "Backend build & deploy completed for tag $TAG_NAME"
```

`TAG_NAME`: Được tạo từ Git tag hoặc commit hash, giúp version hóa chính xác Docker image.

`SONAR_TOKEN`: Được lấy từ Secrets Manager, dùng để xác thực khi gửi báo cáo SonarQube.

`ECR_REPOSITORY_URI`: URI của repository Docker trên Amazon ECR.

`CONFIG_REPO_URL`: Repository chứa Helm Chart cấu hình ứng dụng.

Các biến này đều đã được cấu hình ở Environment Variables của CodeBuild.

Lưu ý: Các service còn lại trong hệ thống có thể sử dụng cùng một cấu trúc buildspec.yml như đã trình bày. Bạn chỉ cần điều chỉnh một vài thông tin đặc thù như:

- `sonar.projectKey` & `sonar.projectName`: Tên project trong SonarQube.

- Tên service khi chạy container để kiểm thử.

- Tên thư mục Helm chart tương ứng trong repo cấu hình.

{{% notice note %}}

Các file buildspec.yml đều được cấu hình sẳn trong repository của mình. Bạn có thể tham khảo thêm tại các Repository mình giới thiệu ở phần [Giới thiệu](/).

{{% /notice %}}

Việc tái sử dụng cấu hình giúp đơn giản hóa quy trình CI/CD, tăng tính đồng nhất và dễ bảo trì cho toàn bộ hệ thống.

Như vậy, bạn đã hoàn tất việc thiết lập file buildspec.yml cho cả frontend và các service backend trong dự án. Ở phần tiếp theo, chúng ta sẽ tiến hành kiểm tra toàn bộ pipeline bằng AWS CodeBuild để đảm bảo mọi thứ hoạt động đúng như mong đợi.
