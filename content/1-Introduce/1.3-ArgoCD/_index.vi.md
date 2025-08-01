---
title : "Triển khai ứng dụng với ArgoCD và Helm Chart"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 1.3 </b> "
---

Ở phần trước, chúng ta đã khám phá cách thức hoạt động của GitOps Workflow. Để hiện thực hóa quy trình này một cách hiệu quả, cần có một công cụ đảm nhận vai trò "GitOps Agent" giúp tự động hóa và kiểm soát việc triển khai ứng dụng từ Git đến môi trường Kubernetes.

Trong phần này, chúng ta sẽ tìm hiểu về Argo CD một công cụ triển khai ứng dụng mạnh mẽ, được thiết kế dành riêng cho môi trường Kubernetes. Argo CD không chỉ giúp tự động đồng bộ hóa trạng thái ứng dụng với cấu hình trong Git mà còn cung cấp giao diện trực quan và khả năng quản lý đa cụm hiệu quả.

Bên cạnh đó, chúng ta cũng sẽ làm quen với Helm Chart một công cụ hỗ trợ mạnh mẽ cho việc đóng gói và triển khai ứng dụng. Khi kết hợp với Argo CD, Helm giúp đơn giản hóa việc quản lý cấu hình và nâng cao hiệu quả của GitOps Workflow.

#### ArgoCD là gì?

Đúng như tên gọi của nó, Argo CD là một công cụ triển khai liên tục (CD) cho Kubernetes. Nó giúp đồng bộ hóa trạng thái của ứng dụng với cấu hình trong Git. Argo CD có thể "pull" mã nguồn được cập nhật từ Git repository và triển khai trực tiếp đến các tài nguyên trong Kubernetes. Điều này cho phép lập trình viên quản lý cả cấu hình hạ tầng và cập nhật ứng dụng chỉ trong một hệ thống duy nhất.

Argo CD đảm nhiệm các bước sau cùng trong quy trình GitOps, đảm bảo rằng các cấu hình mới được triển khai chính xác đến Kubernetes cluster.

Các tính năng nổi bật của Argo CD:

- Hỗ trợ triển khai ứng dụng thủ công hoặc tự động đến Kubernetes cluster.

- Đồng bộ tự động trạng thái ứng dụng với phiên bản cấu hình khai báo hiện tại.

- Cung cấp giao diện người dùng web (UI) và giao diện dòng lệnh (CLI).

- Có khả năng hiển thị các vấn đề khi triển khai, phát hiện và khắc phục tình trạng cấu hình lệch (drift).

- Kiểm soát truy cập theo vai trò (RBAC) hỗ trợ quản lý đa cụm (multi-cluster).

- Hỗ trợ đăng nhập một lần (SSO) với các nhà cung cấp như GitLab, GitHub, Microsoft, OAuth2, OIDC, LinkedIn, LDAP và SAML 2.0.

- Hỗ trợ webhook để kích hoạt hành động từ GitLab, GitHub và Bitbucket.

#### Quy trình hoạt động của ArgoCD

1. Developer thay đổi mã nguồn của ứng dụng, đẩy phiên bản mới của Kubernetes resource definitions vào Git repo.

2. Quy trình CI được kích hoạt, tạo container image mới và lưu vào registry. Quy trình CI có thể commit hoặc pull request version mới nhất của container image.

3. Pull request được review và merge vào nhánh chính. Webhook được kích hoạt hoặc cơ chế Sync của ArgoCD để báo cho Argo CD biết có thay đổi mới.

4. Argo CD clone repository, so sánh trạng thái ứng dụng trong Git với trạng thái hiện tại của cluster. Nó sẽ áp dụng các thay đổi cần thiết vào cluster.

5. Kubernetes sử dụng các controller để điều phối thay đổi, đảm bảo trạng thái thực tế đạt được trạng thái mong muốn.

6. Argo CD giám sát tiến trình và khi cluster đã sẵn sàng, sẽ báo ứng dụng đang ở trạng thái “in sync”.

7. Argo CD cũng hoạt động theo chiều ngược lại, theo dõi các thay đổi trên cluster và loại bỏ chúng nếu không phù hợp với cấu hình trong Git.

#### ArgoCD thực hiện điều này như thế nào?

Argo CD là GitOps agent chịu trách nhiệm pull mã nguồn từ Git và triển khai trực tiếp lên tài nguyên Kubernetes, quản lý đồng thời cấu hình hạ tầng và ứng dụng.

1. **CRD (Custom Resource Definitions)**: Argo CD mở rộng API Kubernetes qua các CRD để định nghĩa trạng thái ứng dụng mong muốn, dựa trên Git hoặc Helm repo.

2. **CLI**: Cung cấp dòng lệnh mạnh mẽ, ví dụ `argocd app create` giúp tạo Application object mà không cần viết YAML thủ công.

3. **Giao diện UI**: Giao diện web trực quan hỗ trợ định nghĩa ứng dụng và theo dõi trạng thái triển khai dưới dạng pod/container, chỉ hỗ trợ tạo cấu hình khai báo – không can thiệp trực tiếp vào cluster.

4. **Multi-tenancy**: Hỗ trợ nhiều nhóm làm việc đồng thời với khả năng giới hạn quyền truy cập repo, namespace và cấu hình RBAC riêng biệt cho từng project.

5. **Tận dụng công cụ sẵn có**: Argo CD tương thích tốt với các công cụ như YAML, Helm chart, Kustomize,… giúp tái sử dụng đầu tư hiện có thay vì thay thế.

#### Kubernetes Helm

Helm là một công cụ giúp đơn giản hóa việc triển khai, mở rộng và quản lý ứng dụng trên Kubernetes. Thường được mô tả như một trình quản lý gói (package manager) cho Kubernetes, Helm sử dụng Helm chart các mẫu được cấu hình sẵn để quản lý tài nguyên Kubernetes. Sự trừu tượng này cho phép người dùng triển khai ứng dụng chỉ với một lệnh Helm duy nhất, giảm thiểu thao tác thủ công với các file YAML và lệnh kubectl.

Helm chart là bản thiết kế blueprint định nghĩa toàn bộ các thành phần cần thiết của một ứng dụng Kubernetes, bao gồm deployment, service và volume, dưới dạng các template dễ sử dụng và có thể tùy chỉnh bằng giá trị đầu vào. Nhờ khả năng tái sử dụng, các chart này tiết kiệm thời gian và giảm lỗi bằng cách cung cấp cấu hình nhất quán và có thể lặp lại. Kết quả là Helm đẩy nhanh quá trình phát triển và triển khai ứng dụng, đồng thời đảm bảo tính nhất quán giữa các môi trường Kubernetes khác nhau.

#### Tại sao nên dùng Helm trong Kubernetes?

Helm giúp việc quản lý ứng dụng trên Kubernetes trở nên đơn giản hơn, đặc biệt là trong khâu triển khai. Nhờ sử dụng các chart đã được cấu hình sẵn, các nhóm phát triển có thể triển khai ứng dụng theo những cách làm đúng và thống nhất giữa các môi trường như dev, staging, hay production. Nhờ đó, cấu hình ít bị sai lệch và dễ dàng kiểm soát các ứng dụng phức tạp có nhiều phần liên quan với nhau.

Bên cạnh đó, Helm hỗ trợ quản lý phiên bản và quay lui, rất quan trọng để đảm bảo tính ổn định của ứng dụng. Nếu một tính năng mới gây ra lỗi, Helm cho phép quay lại trạng thái ổn định trước đó một cách dễ dàng. Việc đóng gói và phân phối ứng dụng Kubernetes dưới dạng Helm chart cũng tăng khả năng cộng tác và chia sẻ giữa các nhóm, từ đó nâng cao hiệu suất và hiệu quả vận hành.

Thay vì phải viết và quản lý nhiều file YAML riêng lẻ cho Deployment, Service, ConfigMap, Ingress… thì Helm cho phép bạn gom tất cả chúng vào một Helm chart duy nhất. Bên trong chart này, các file YAML được viết dưới dạng template có thể dùng lại, còn cấu hình cụ thể (ví dụ số lượng replica, cổng, tên image…) sẽ được truyền qua file `values.yaml`. Khi triển khai cho các môi trường khác nhau như dev, staging hay prod, bạn chỉ cần thay đổi file `values.yaml` tương ứng, giúp đơn giản hóa quy trình, tránh lỗi thủ công và đảm bảo tính nhất quán giữa các môi trường.

Ví dụ: Để triển khai ứng dụng với cấu hình dành cho môi trường staging, bạn chỉ cần chạy lệnh `helm install myapp ./mychart -f values-staging.yaml`. Helm sẽ tự động tạo tất cả tài nguyên Kubernetes cần thiết từ các template, nhờ đó bạn không cần lặp đi lặp lại việc viết YAML thủ công cho từng môi trường.

#### Kết hợp ArgoCD và Helm

Argo CD đóng vai trò là GitOps Agent nó liên tục theo dõi repository chứa các biểu diễn trạng thái mong muốn (manifests, Helm charts, Kustomize...) và đồng bộ chúng với trạng thái thực tế của cụm Kubernetes. Khi phát hiện thay đổi trong Git (ví dụ: cập nhật phiên bản image trong file values.yaml), Argo CD sẽ tự động áp dụng những thay đổi đó lên cluster.

Helm được tích hợp như một công cụ triển khai linh hoạt, giúp đóng gói các thành phần ứng dụng vào các chart có thể tái sử dụng. Thay vì phải viết hàng loạt YAML thủ công, Helm cho phép bạn định nghĩa cấu hình dạng template, còn các giá trị cụ thể (replica, image, env...) sẽ được quản lý riêng trong các file values.yaml. Điều này đặc biệt phù hợp với GitOps, vì bạn có thể dễ dàng cập nhật cấu hình chỉ bằng cách chỉnh sửa các file values.yaml và commit vào Git.

Sự phối hợp này mang lại nhiều lợi ích:

- Tự động hóa hoàn toàn quy trình CI/CD từ Git đến Cluster.

- Chuẩn hóa triển khai giữa các môi trường (dev, staging, prod).

- Giảm thiểu lỗi thủ công, tăng khả năng rollback khi có sự cố.