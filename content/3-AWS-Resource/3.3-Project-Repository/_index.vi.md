---
title: "Project Repository"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 3.3 </b> "
---

Dự án ShopNow được tổ chức theo kiến trúc Microservices với các repository riêng biệt cho từng service, tuân theo nguyên tắc Single Responsibility và Service per Team. Mỗi repository được thiết kế để có thể phát triển, test và deploy độc lập.

#### Shopnow Frontend

Repository shopnow-frontend chứa ứng dụng ReactJS với cấu trúc thư mục như sau:

```txt
shopnow-frontend/
│
├── Dockerfile
│   ├── File Docker để build image frontend ứng dụng ShopNow.
│
├── README.md
│   ├── Tài liệu mô tả thông tin tổng quan về dự án và hướng dẫn sử dụng.
│
├── package.json
│   ├── Quản lý các package phụ thuộc cần thiết cho ứng dụng frontend.
│
├── package-lock.json
│   ├── Khóa phiên bản các package để đảm bảo tính nhất quán khi cài đặt.
│
├── public/
│   ├── Chứa các tài nguyên tĩnh như HTML gốc, icon, ảnh, manifest,...
│
├── src/
│   ├── Chứa toàn bộ mã nguồn ReactJS như component, page, route,...
│
├── nginx.conf
│   ├── Cấu hình máy chủ Nginx để phục vụ static web (dùng trong container).
│
├── .env
│   ├── File chứa các biến môi trường cho môi trường runtime (dev/prod).
│
└── .gitignore
    ├── Định nghĩa các file/thư mục không được push lên GitHub (node_modules, .env,...).
```

#### Backend Services - Cấu trúc Maven Project

Các backend services được xây dựng bằng Java Spring Boot và tuân theo Maven standard directory layout. Dựa trên hình ảnh được cung cấp, cấu trúc thư mục chuẩn cho các service bao gồm:

```txt
service-name/
│
├── .mvn/
│   └── wrapper/
│       └── Chứa Maven Wrapper files để đảm bảo version consistency
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/shopnow/service/
│   │   │       ├── ServiceApplication.java (Main class)
│   │   │       ├── controller/     (REST Controllers)
│   │   │       ├── service/        (Business Logic Layer)
│   │   │       ├── repository/     (Data Access Layer)
│   │   │       ├── entity/         (JPA Entities)
│   │   │       ├── dto/           (Data Transfer Objects)
│   │   │       └── config/        (Configuration Classes)
│   │   └── resources/
│   │       ├── application.yml    (Spring Boot Configuration)
│   │       └── static/           (Static Resources)
│   └── test/
│       ├── java/                 (Unit Tests)
│       └── resources/            (Test Resources)
│
├── target/                       (Build Output - không commit)
│
├── .gitignore                    (Git ignore patterns)
├── Dockerfile                    (Container definition)
├── mvnw                         (Maven Wrapper Unix)
├── mvnw.cmd                     (Maven Wrapper Windows)
└── pom.xml                      (Maven Project Configuration)
```

#### Hướng dẫn tạo Repository

Bước 1: Truy cập Github Truy cập `github.com/<your-github-username>` và chọn "New repository".

Bước 2: Tạo các Repository, Tạo lần lượt các repository với tên và mô tả tương ứng:

| Repository Name | Mô tả | Loại |
|-----------------|---------|------|
| shopnow-frontend | ReactJS frontend application | Frontend |
| shopnow-config-server | Spring Cloud Config Server | Infrastructure |
| shopnow-discovery-server | Eureka Discovery Server | Infrastructure |
| shopnow-user-service | User management microservice | Service |
| shopnow-product-service | Product catalog microservice | Service |
| shopnow-cart-service | Shopping cart microservice | Service |

Bước 3: Khởi tạo Repository, Sau khi tạo repository, thực hiện theo hướng dẫn của Github để push code:

```bash
# Khởi tạo git repository local
git init

# Thêm remote origin
git remote add origin https://github.com/<username>/<repository-name>.git

# Commit và push code
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

#### Frontend

![create-repo](/images/3-AWS-Resource/3.3-Project-Repository/1.png)

![create-repo-2](/images/3-AWS-Resource/3.3-Project-Repository/2.png)

![create-repo-3](/images/3-AWS-Resource/3.3-Project-Repository/3.png)

![create-repo-4](/images/3-AWS-Resource/3.3-Project-Repository/4.png)


#### Config Server

![create-repo-5](/images/3-AWS-Resource/3.3-Project-Repository/1.png)

![create-repo-6](/images/3-AWS-Resource/3.3-Project-Repository/5.png)

![create-repo-7](/images/3-AWS-Resource/3.3-Project-Repository/6.png)

![create-repo-8](/images/3-AWS-Resource/3.3-Project-Repository/7.png)

#### Discovery Server

![create-repo-9](/images/3-AWS-Resource/3.3-Project-Repository/1.png)

![create-repo-10](/images/3-AWS-Resource/3.3-Project-Repository/8.png)

![create-repo-11](/images/3-AWS-Resource/3.3-Project-Repository/9.png)

![create-repo-12](/images/3-AWS-Resource/3.3-Project-Repository/10.png)

#### User Service

![create-repo-13](/images/3-AWS-Resource/3.3-Project-Repository/1.png)

![create-repo-14](/images/3-AWS-Resource/3.3-Project-Repository/11.png)

![create-repo-15](/images/3-AWS-Resource/3.3-Project-Repository/12.png)

![create-repo-16](/images/3-AWS-Resource/3.3-Project-Repository/13.png)

#### Product Service

![create-repo-17](/images/3-AWS-Resource/3.3-Project-Repository/1.png)

![create-repo-18](/images/3-AWS-Resource/3.3-Project-Repository/14.png)

![create-repo-19](/images/3-AWS-Resource/3.3-Project-Repository/15.png)

![create-repo-20](/images/3-AWS-Resource/3.3-Project-Repository/16.png)

#### Shopping Cart Service

![create-repo-21](/images/3-AWS-Resource/3.3-Project-Repository/1.png)

![create-repo-22](/images/3-AWS-Resource/3.3-Project-Repository/17.png)

![create-repo-23](/images/3-AWS-Resource/3.3-Project-Repository/18.png)

![create-repo-24](/images/3-AWS-Resource/3.3-Project-Repository/19.png)
