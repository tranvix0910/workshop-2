---
title: "Triển khai Backend Services"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 6.3. </b> "
---

{{% notice note %}}
Khi triển khai các Service, nên thay đổi các thông số như ARN và Public Subnet.
{{% /notice %}}

Tương tự như khi triển khai Frontend Services, chúng ta sẽ triển khai Backend Services bằng cách Build và Push image Docker lên ECR và triển khai bằng Helm Chart với ArgoCD.

Các bước Build và Push image Docker lên ECR đã được thực hiện trong phần triển khai Frontend Services [6.1. Triển khai Frontend Services](/6-Application/1-Frontend/). Nên phần này chỉ trình bày các bước triển khai Backend Services.

#### Triển khai Discovery Server

Chỉnh sửa lại các thông số phù hợp để triển khai Ingress.

![Discovery Server](/images/6-Application/3-Backend-Services/1.png)

Truy cập vào ArgoCD và tiến hành triển khai Discovery Server với file YAML sau:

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

Sau khi ấn Save, kéo xuống chúng ta có thể thấy ArgoCD cập nhật các thông tin cần thiết. Nếu hiển thị như sau thì cấu hình đã đúng.

![Discovery Server](/images/6-Application/3-Backend-Services/3.png)

Chọn Create để tạo Application.

![Discovery Server](/images/6-Application/3-Backend-Services/4.png)

![Discovery Server](/images/6-Application/3-Backend-Services/5.png)

Như vậy chúng ta đã triển khai Discovery Server thành công.

Tiến hành Route 53 để cấu hình DNS cho Discovery Server.

![Discovery Server](/images/6-Application/3-Backend-Services/6.png)

Sau khi tạo Record thành công, chúng ta có thể truy cập vào Discovery Server thông qua DNS `discovery-server-shopnow.tranvix.click`.

![Discovery Server](/images/6-Application/3-Backend-Services/7.png)

Như vậy chúng ta đã triển khai Discovery Server thành công. Tuy nhiên do chưa có Service nào được triển khai nên Discovery Server có cảnh báo.

#### User Service

Chỉnh sửa lại các thông số phù hợp để triển khai Ingress.

![User Service](/images/6-Application/3-Backend-Services/8.png)

Truy cập vào ArgoCD và tiến hành triển khai User Service với file YAML sau:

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

Như vậy chúng ta đã triển khai User Service thành công.

Tiến hành Route 53 để cấu hình DNS cho User Service.

![User Service](/images/6-Application/3-Backend-Services/12.png)

Sau khi tạo Record thành công, chúng ta có thể truy cập vào User Service qua giao diện Swagger với DNS `user-service-shopnow.tranvix.click/swagger-ui/index.html`.

![User Service](/images/6-Application/3-Backend-Services/13.png)

Tiến hành tạo một User mới và đăng nhập bằng giao diện Swagger.

![User Service](/images/6-Application/3-Backend-Services/14.png)

Nhập thông tin User mới và ấn Execute.

![User Service](/images/6-Application/3-Backend-Services/15.png)

Sau khi tạo User thành công, chúng ta sẽ có response như sau.

![User Service](/images/6-Application/3-Backend-Services/16.png)

Như vậy đã tạo User thành công. Bây giờ chúng ta sẽ đăng nhập bằng User mới vừa tạo.

![User Service](/images/6-Application/3-Backend-Services/17.png)

Nhập thông tin User mới và ấn Execute.

![User Service](/images/6-Application/3-Backend-Services/18.png)

![User Service](/images/6-Application/3-Backend-Services/19.png)

Như vậy đã đăng nhập thành công.

Kiểm tra User Servicce ở Discovery Server.

![User Service](/images/6-Application/3-Backend-Services/20.png)

Như vậy chúng ta đã triển khai User Service thành công.

#### Product Service

Product Service sẽ được triển khai tương tự như User Service.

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

Như vậy chúng ta đã triển khai Product Service thành công.

Tiến hành Route 53 để cấu hình DNS cho Product Service.

![Product Service](/images/6-Application/3-Backend-Services/25.png)

Sau khi tạo Record thành công, chúng ta có thể truy cập vào Product Service qua giao diện Swagger với DNS `product-service-shopnow.tranvix.click/swagger-ui/index.html`.

![Product Service](/images/6-Application/3-Backend-Services/26.png)

Tiếp theo chúng ta sẽ Import Product vào PostgreSQL.

Kiểm tra Pod PostgreSQL đã được triển khai thành công chưa.

```bash
kubectl get pods -n shopnow
```

![PostgreSQL](/images/6-Application/2-Database/14.png)

Truy cập vào Pod thông qua lệnh sau:

```bash
kubectl exec -it postgres-6fd889dc95-xrqk7 -n shopnow -- bash
```

![PostgreSQL](/images/6-Application/2-Database/15.png)

Tiến hành truy cập vào Database PostgreSQL với tài khoản `postgres` và mật khẩu `admin` giống như trong file `shopnow-postgresql.yaml` đã cấu hình.

```bash
psql -h postgres -U postgres -d postgres
```

![PostgreSQL](/images/6-Application/2-Database/16.png)

Ngoài ra chúng ta có thể truy cập vào Database PostgreSQL thông qua lệnh khác.

```bash
su postgres
psql
```

![PostgreSQL](/images/6-Application/2-Database/17.png)

Tiến hành Import Product vào PostgreSQL.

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

Như vậy chúng ta đã Import Product thành công.

Kiểm tra danh sách Product.

![Product Service](/images/6-Application/3-Backend-Services/28.png)

![Product Service](/images/6-Application/3-Backend-Services/29.png)

Danh sách sản phẩm đã có.

Kiểm tra Product Service ở Discovery Server.

![Product Service](/images/6-Application/3-Backend-Services/30.png)

Như vậy chúng ta đã triển khai Product Service thành công.

#### Cart Service

Cart Service sẽ được triển khai tương tự.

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

Tạo DNS cho Cart Service.

![Cart Service](/images/6-Application/3-Backend-Services/35.png)

Sau khi tạo Record thành công, chúng ta có thể truy cập vào Cart Service qua giao diện Swagger với DNS `shopping-cart-service-shopnow.tranvix.click/swagger-ui/index.html`.

![Cart Service](/images/6-Application/3-Backend-Services/36.png)

Kiểm tra Cart Service ở Discovery Server.

![Cart Service](/images/6-Application/3-Backend-Services/37.png)

Như vậy chúng ta đã triển khai Cart Service thành công.

#### Config Service

Config Service sẽ được triển khai tương tự.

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

Như vậy chúng ta đã triển khai Config Service thành công.
























