---
title: "Project Repository"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 3.3 </b> "
---

The ShopNow project is organized according to Microservices architecture with separate repositories for each service, following the Single Responsibility and Service per Team principles. Each repository is designed to be developed, tested and deployed independently.

#### Shopnow Frontend

The shopnow-frontend repository contains the ReactJS application with the following directory structure:

```txt
shopnow-frontend/
│
├── Dockerfile
│   ├── Docker file to build ShopNow application frontend image.
│
├── README.md
│   ├── Documentation describing overview information about the project and usage guide.
│
├── package.json
│   ├── Manage necessary dependency packages for the frontend application.
│
├── package-lock.json
│   ├── Lock package versions to ensure consistency when installing.
│
├── public/
│   ├── Contains static resources such as original HTML, icons, images, manifest,...
│
├── src/
│   ├── Contains all ReactJS source code such as components, pages, routes,...
│
├── nginx.conf
│   ├── Nginx server configuration to serve static web (used in container).
│
├── .env
│   ├── File containing environment variables for runtime environment (dev/prod).
│
└── .gitignore
    ├── Define files/folders that should not be pushed to GitHub (node_modules, .env,...).
```

#### Backend Services - Maven Project Structure

Backend services are built with Java Spring Boot and follow Maven standard directory layout. Based on the provided image, the standard directory structure for services includes:

```txt
service-name/
│
├── .mvn/
│   └── wrapper/
│       └── Contains Maven Wrapper files to ensure version consistency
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
├── target/                       (Build Output - not committed)
│
├── .gitignore                    (Git ignore patterns)
├── Dockerfile                    (Container definition)
├── mvnw                         (Maven Wrapper Unix)
├── mvnw.cmd                     (Maven Wrapper Windows)
└── pom.xml                      (Maven Project Configuration)
```

#### Repository Creation Guide

Step 1: Access Github Access `github.com/<your-github-username>` and select "New repository".

Step 2: Create Repositories Create repositories one by one with corresponding names and descriptions:

| Repository Name | Description | Type |
|-----------------|---------|------|
| shopnow-frontend | ReactJS frontend application | Frontend |
| shopnow-config-server | Spring Cloud Config Server | Infrastructure |
| shopnow-discovery-server | Eureka Discovery Server | Infrastructure |
| shopnow-user-service | User management microservice | Service |
| shopnow-product-service | Product catalog microservice | Service |
| shopnow-cart-service | Shopping cart microservice | Service |

Step 3: Initialize Repository After creating the repository, follow Github's guide to push code:

```bash
# Initialize local git repository
git init

# Add remote origin
git remote add origin https://github.com/<username>/<repository-name>.git

# Commit and push code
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