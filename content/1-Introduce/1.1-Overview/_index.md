---
title : "ShopNow Microservices Overview Architecture"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 1.1 </b> "
---

#### Overview Architecture

The ShopNow project applies the *Database per Service* pattern to ensure independence between microservices. Each service owns its own database, allowing development teams to work independently and optimize technology suitable for each specific domain.

![Overview Architecture](/images/1-Introduce/1.1-Overview/arc-log-1.png)

**API Gateway** serves as the single entry point for the entire backend system. It routes user requests to internal services (User, Product, Cart) and handles authentication and authorization through integration with Keycloak. The project uses [Kong Gateway](https://konghq.com/kong/) as the API Gateway. The main components of Kong Gateway will be introduced in section [1.1 Introduction to Kong Gateway](/1-Introduce/1.1-Kong-Gateway).

**Keycloak (Authentication & Authorization)** is an open-source identity and access management service. It provides user authentication, authorization, and protection of microservice endpoints. Keycloak provides a web interface to manage identity and access for microservices.

![Keycloak](/images/1-Introduce/1.1-Overview/1.png)

**Config Server** manages centralized configuration for all microservices, making it easy to update configuration without rebuilding or redeploying the application. Instead of each microservice having to manage its own configuration, they can connect to the config server to get necessary settings, especially when deploying across different environments (dev, staging, production).

**Discovery Server** allows microservices to register and automatically discover each other without specifying static IP addresses or ports. It supports scaling and load balancing between service instances. More specifically, the discovery server acts as a centralized registry where services automatically register and update their status (e.g., "ready" or "not ready" status). The system uses [Spring Cloud Netflix Eureka](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-eureka-server.html) technology as the discovery server.

![Discovery Server](/images/1-Introduce/1.1-Overview/2.png)

All services in the ShopNow system provide Swagger UI interface to support developers during development, testing, and system integration. This automatic API documentation helps frontend/backend teams easily understand the functionality and processing flow of each service.

**User Service** handles user information, registration, profile updates, and shopping history. It connects to its own PostgreSQL database. User Service is responsible for handling all user-related tasks such as:

![User Service](/images/1-Introduce/1.1-Overview/3.png)

**Product Service** manages product lists, product details, inventory, and related information. It has an independent PostgreSQL database to store product information. Product Service is responsible for storing and distributing information related to:

![Product Service](/images/1-Introduce/1.1-Overview/4.png)

**Cart Service** manages user shopping carts, allowing adding/removing/editing products in the cart. It uses PostgreSQL to store cart data. Cart Service provides shopping cart operation functions for users, including:

![Cart Service](/images/1-Introduce/1.1-Overview/5.png)

#### Domain

List of Domains in the ShopNow system after deployment:

{{% notice note %}}
You need to purchase a Domain first to be able to deploy the system and access it using the Domain.
{{% /notice %}}

| Domain | Description |
| --- | --- |
| [shopnow.tranvix.click](https://shopnow.tranvix.click) | Main domain to access the ShopNow shopping interface |
| [kong-proxy.tranvix.click](https://kong-proxy.tranvix.click) | Kong Gateway used to route user requests to internal services |
| [keycloak.tranvix.click](https://keycloak.tranvix.click) | Main domain to access the Keycloak identity and access management interface |
| [discovery-server.tranvix.click](https://discovery-server.tranvix.click) | Access the Discovery Server interface of the ShopNow system |
| [user-service.tranvix.click/swagger-ui/index.html](https://user-service.tranvix.click/swagger-ui/index.html) | Access the Swagger UI interface of the ShopNow system's User Service |
| [product-service.tranvix.click/swagger-ui/index.html](https://product-service.tranvix.click/swagger-ui/index.html) | Access the Swagger UI interface of the ShopNow system's Product Service |
| [cart-service.tranvix.click/swagger-ui/index.html](https://cart-service.tranvix.click/swagger-ui/index.html) | Access the Swagger UI interface of the ShopNow system's Cart Service |
