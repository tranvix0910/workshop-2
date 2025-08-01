---
title: "Backend Services Deployment"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 6.3. </b> "
---

{{% notice note %}}
When deploying Services, you should change parameters such as ARN and Public Subnet.
{{% /notice %}}

Similar to when deploying Frontend Services, we will deploy Backend Services by building and pushing Docker images to ECR and deploying using Helm Chart with ArgoCD.

The steps to build and push Docker images to ECR have been performed in the Frontend Services deployment section [6.1. Frontend Services Deployment](/6-Application/1-Frontend/). So this section only presents the steps to deploy Backend Services.

#### Deploy Discovery Server

Edit the appropriate parameters to deploy Ingress.

![Discovery Server](/images/6-Application/3-Backend-Services/1.png)

Access ArgoCD and proceed to deploy Discovery Server with the following YAML file:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-discovery-server
  namespace: argocd
spec:
  destination:
    namespace: shopnow
    server: https://kubernetes.default.svc
  source:
    path: shopnow-discovery-server-chart
    repoURL: https://github.com/tranvix0910/shopnow-backend-config.git
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
        - ../shopnow-discovery-server-config/overlays/production/values.yaml
      values: |
        image:
          repository: "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-discovery-server"
  project: shopnow
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

![Discovery Server](/images/6-Application/3-Backend-Services/2.png)

After clicking Save, scroll down we can see ArgoCD updating the necessary information. If it displays as follows, the configuration is correct.

![Discovery Server](/images/6-Application/3-Backend-Services/3.png)

Select Create to create the Application.

![Discovery Server](/images/6-Application/3-Backend-Services/4.png)

![Discovery Server](/images/6-Application/3-Backend-Services/5.png)

Thus, we have successfully deployed Discovery Server.

Proceed to Route 53 to configure DNS for Discovery Server.

![Discovery Server](/images/6-Application/3-Backend-Services/6.png)

After successfully creating the Record, we can access Discovery Server through DNS `discovery-server-shopnow.tranvix.click`.

![Discovery Server](/images/6-Application/3-Backend-Services/7.png)

Thus, we have successfully deployed Discovery Server. However, since no Service has been deployed yet, Discovery Server has warnings.

#### User Service

Edit the appropriate parameters to deploy Ingress.

![User Service](/images/6-Application/3-Backend-Services/8.png)

Access ArgoCD and proceed to deploy User Service with the following YAML file:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-user-service
  namespace: argocd
spec:
  destination:
    namespace: shopnow
    server: https://kubernetes.default.svc
  source:
    path: shopnow-user-service-chart
    repoURL: https://github.com/tranvix0910/shopnow-backend-config.git
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
        - ../shopnow-user-service-config/overlays/production/values.yaml
      values: |
        image:
          repository: "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-user-service"
  project: shopnow
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

![User Service](/images/6-Application/3-Backend-Services/9.png)

![User Service](/images/6-Application/3-Backend-Services/10.png)

![User Service](/images/6-Application/3-Backend-Services/11.png)

Thus, we have successfully deployed User Service.

Proceed to Route 53 to configure DNS for User Service.

![User Service](/images/6-Application/3-Backend-Services/12.png)

After successfully creating the Record, we can access User Service through the Swagger interface with DNS `user-service-shopnow.tranvix.click/swagger-ui/index.html`.

![User Service](/images/6-Application/3-Backend-Services/13.png)

Proceed to create a new User and login using the Swagger interface.

![User Service](/images/6-Application/3-Backend-Services/14.png)

Enter the new User information and click Execute.

![User Service](/images/6-Application/3-Backend-Services/15.png)

After successfully creating the User, we will have a response as follows.

![User Service](/images/6-Application/3-Backend-Services/16.png)

Thus, the User has been created successfully. Now we will login with the newly created User.

![User Service](/images/6-Application/3-Backend-Services/17.png)

Enter the new User information and click Execute.

![User Service](/images/6-Application/3-Backend-Services/18.png)

![User Service](/images/6-Application/3-Backend-Services/19.png)

Thus, login was successful.

Check User Service in Discovery Server.

![User Service](/images/6-Application/3-Backend-Services/20.png)

Thus, we have successfully deployed User Service.

#### Product Service

Product Service will be deployed similarly to User Service.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-product-service
  namespace: argocd
spec:
  destination:
    namespace: shopnow
    server: https://kubernetes.default.svc
  source:
    path: shopnow-product-service-chart
    repoURL: https://github.com/tranvix0910/shopnow-backend-config.git
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
        - ../shopnow-product-service-config/overlays/production/values.yaml
      values: |
        image:
          repository: "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-product-service"
  project: shopnow
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

![Product Service](/images/6-Application/3-Backend-Services/21.png)

![Product Service](/images/6-Application/3-Backend-Services/22.png)

![Product Service](/images/6-Application/3-Backend-Services/23.png)

![Product Service](/images/6-Application/3-Backend-Services/24.png)

Thus, we have successfully deployed Product Service.

Proceed to Route 53 to configure DNS for Product Service.

![Product Service](/images/6-Application/3-Backend-Services/25.png)

After successfully creating the Record, we can access Product Service through the Swagger interface with DNS `product-service-shopnow.tranvix.click/swagger-ui/index.html`.

![Product Service](/images/6-Application/3-Backend-Services/26.png)

Next, we will Import Products into PostgreSQL.

Check if the PostgreSQL Pod has been deployed successfully.

```bash
kubectl get pods -n shopnow
```

![PostgreSQL](/images/6-Application/2-Database/14.png)

Access the Pod through the following command:

```bash
kubectl exec -it postgres-6fd889dc95-xrqk7 -n shopnow -- bash
```

![PostgreSQL](/images/6-Application/2-Database/15.png)

Proceed to access the PostgreSQL Database with the `postgres` account and password `admin` as configured in the `shopnow-postgresql.yaml` file.

```bash
psql -h postgres -U postgres -d postgres
```

![PostgreSQL](/images/6-Application/2-Database/16.png)

Additionally, we can access the PostgreSQL Database through another command.

```bash
su postgres
psql
```

![PostgreSQL](/images/6-Application/2-Database/17.png)

Proceed to Import Products into PostgreSQL.

```sql
INSERT INTO public.product (id,category,description,"name",price) VALUES
	 (3,'Thời trang nữ','Màu sắc thực của mặt hàng có thể hơi khác so với hình ảnh hiển thị trên trang web','Áo len ren màu hồng cardigan nữ',200000),
	 (2,'Điện thoại','IPhone 15 Pro Max là sản phẩm cao cấp nhất trong bộ sưu tập 15 series loại xin đó','Điện thoại Apple iPhone 15 Pro Max 256GB',29690000),
	 (4,'Giày dép nữ','một phiên bản mới của mẫu giày huyền thoại Air Jordan 1, mang thiết kế sắc nét và đầy tính biểu tượng. Được lấy cảm hứng từ những màu sắc của đội bóng rổ','Nike Air Jordan 1 Mid Chicago Toe Like Auth',1190000),
	 (5,'Điện thoại','MacBook Pro 14 inch M4 2024 là một trong những mẫu laptop cao cấp của Apple, được trang bị các tính năng mạnh mẽ và cải tiến so với các phiên bản trước. Dưới đây là một số điểm nổi bật của nó','MacBook Pro 14 inch M4 2024',40000000),
	 (6,'Sắc đẹp','Emmié Soothing & Hydrating Derma Cleansing chính là Gel rửa mặt B5 chuyên dụng tại SPA, hoàn hảo cho da siêu nhạy cảm và sau điều trị.','Gel Rửa Mặt Emmié Soothing',280000),
	 (7,'Thời trang nữ','Chiếc quần legging với thiết kế cao cấp, cách điệu cạp chéo, nữ tính. Được may trên nền 3 chất liệu: cotton, polyester và rayon với tỉ lệ hoàn hảo giúp người mặc thoải mái vận động tập thể thao hay đi chơi.','Quần Tập Gym Nữ Cạp Chéo',299000),
	 (8,'Thời trang','Đế dép thường được thiết kế chống trượt, giúp di chuyển an toàn trên sàn nhà','Dép đi trong nhà siêu xinh nam nữ',387000),
	 (9,'Thiết bị điện tử','Công nghệ UltraMix hòa tan bột giặt trước khi giặt nâng cao hiệu quả giặt Công nghệ AutoDose tự động phân bổ chính xác lượng nước giặt, nước xả','Máy giặt Electrolux Inverter 11 kg',15690000);
```

![Product Service](/images/6-Application/3-Backend-Services/27.png)

Thus, we have successfully imported Products.

Check the Product list.

![Product Service](/images/6-Application/3-Backend-Services/28.png)

![Product Service](/images/6-Application/3-Backend-Services/29.png)

The product list is now available.

Check Product Service in Discovery Server.

![Product Service](/images/6-Application/3-Backend-Services/30.png)

Thus, we have successfully deployed Product Service.

#### Cart Service

Cart Service will be deployed similarly.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-cart-service
  namespace: argocd
spec:
  destination:
    namespace: shopnow
    server: https://kubernetes.default.svc
  source:
    path: shopnow-cart-service-chart
    repoURL: https://github.com/tranvix0910/shopnow-backend-config.git
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
        - ../shopnow-cart-service-config/overlays/production/values.yaml
      values: |
        image:
          repository: "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-shopping-cart-service"
  project: shopnow
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

![Cart Service](/images/6-Application/3-Backend-Services/31.png)

![Cart Service](/images/6-Application/3-Backend-Services/32.png)

![Cart Service](/images/6-Application/3-Backend-Services/33.png)

![Cart Service](/images/6-Application/3-Backend-Services/34.png)

Create DNS for Cart Service.

![Cart Service](/images/6-Application/3-Backend-Services/35.png)

After successfully creating the Record, we can access Cart Service through the Swagger interface with DNS `shopping-cart-service-shopnow.tranvix.click/swagger-ui/index.html`.

![Cart Service](/images/6-Application/3-Backend-Services/36.png)

Check Cart Service in Discovery Server.

![Cart Service](/images/6-Application/3-Backend-Services/37.png)

Thus, we have successfully deployed Cart Service.

#### Config Service

Config Service will be deployed similarly.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopnow-config-server
  namespace: argocd
spec:
  destination:
    namespace: shopnow
    server: https://kubernetes.default.svc
  source:
    path: shopnow-config-server-chart
    repoURL: https://github.com/tranvix0910/shopnow-backend-config.git
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
        - ../shopnow-config-server-config/overlays/production/values.yaml
      values: |
        image:
          repository: "<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-config-server"
  project: shopnow
  syncPolicy:
    automated:
    prune: true
    selfHeal: true
```

![Config Service](/images/6-Application/3-Backend-Services/38.png)

![Config Service](/images/6-Application/3-Backend-Services/39.png)

![Config Service](/images/6-Application/3-Backend-Services/40.png)

![Config Service](/images/6-Application/3-Backend-Services/41.png)

Thus, we have successfully deployed Config Service. 