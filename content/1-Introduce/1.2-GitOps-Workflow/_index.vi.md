---
title : "Giới thiệu GitOps Workflow"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 1.2 </b> "
---

GitOps là một mô hình vận hành (operational framework) giúp tự động hóa việc triển khai phần mềm và quản lý hạ tầng bằng cách áp dụng các nguyên tắc của DevOps như CI/CD (tích hợp và triển khai liên tục) và quản lý mã nguồn bằng Git.

Điểm cốt lõi của GitOps là lưu trữ toàn bộ thông tin về trạng thái mong muốn của hệ thống (bao gồm mã nguồn ứng dụng, cấu hình, và hạ tầng) trong một kho Git. Khi có thay đổi, GitOps sẽ tự động đồng bộ các thay đổi đó với môi trường thực tế — giúp giảm thiểu thao tác thủ công, tăng tính nhất quán và độ tin cậy trong triển khai.

#### Vì sao gọi là GitOps?

GitOps mở rộng cách lập trình viên vốn đã dùng Git để quản lý mã nguồn, sang việc quản lý cả hạ tầng và vận hành. Giờ đây, tất cả từ cấu hình ứng dụng, file hạ tầng (Infrastructure as Code), đến quy trình triển khai đều được quản lý như mã trong Git.

#### GitOps có thể làm gì?

Tự động triển khai phần mềm và hạ tầng khi có thay đổi trong Git.

Theo dõi toàn bộ lịch sử thay đổi như một audit log — dễ dàng truy vết lỗi hoặc quay lại trạng thái ổn định trước đó.

Đảm bảo môi trường thật luôn giống với trạng thái mô tả trong Git.

Tự phục hồi nếu hệ thống bị thay đổi không đúng với cấu hình trong Git.

Với GitOps việc triển khai các phần mềm và hạ tầng trên Kubernetes được tự động hóa, đồng bộ hóa và kiểm soát thông qua Git. Khai báo trạng thái trong Git → GitOps sẽ đảm bảo khớp với trạng thái thực của cluster và hỗ trợ triển khai đa cluster và đa môi trường.

#### Các khó khăn khi triển khai GitOps

GitOps mang lại nhiều lợi ích hấp dẫn, nhưng không phải lúc nào cũng "thuận buồm xuôi gió". Việc hiểu rõ những thách thức phổ biến sẽ giúp bạn tránh được rắc rối trong quá trình triển khai. Ví dụ sau là về một trong những thách thức phổ biến khi triển khai GitOps:

**Tự động cập nhật vào Git dễ gây xung đột**

Khi triển khai GitOps, các quy trình CI/CD thường cần cập nhật trạng thái mới vào Git – chẳng hạn như tạo pull request hoặc commit cấu hình mới sau khi build thành công. Nếu cả mã nguồn ứng dụng và cấu hình hạ tầng cùng nằm trong một Git repository, như vậy thì khi quy trình CI/CD chạy thành công nó sẽ commit vào file cấu hình hạ tầng, khi làm như vậy có thể trigger quy trình CI/CD lại, và quá trình này có thể tiếp tục lặp đi lặp lại, dẫn đến việc tạo ra nhiều commit vào cùng một file, gây ra vòng lặp và xung đột.

Cách khắc phục: Cần phân tách rõ ràng repo mã nguồn và repo GitOps, Không để CI/CD pipeline vừa build ứng dụng vừa chỉnh sửa file cấu hình triển khai (Helm/Kustomize) trong cùng một repo.

**Không dễ dàng quản lý Secrets**

GitOps yêu cầu mọi cấu hình cần được version hóa và lưu trữ trong Git, nhưng điều này không phù hợp với secrets (mật khẩu, token, khoá API...). Việc lưu trữ secrets trong Git – kể cả đã mã hoá – vẫn tiềm ẩn rủi ro, bởi vì Git lưu lại toàn bộ lịch sử thay đổi và rất khó loại bỏ hoàn toàn thông tin nhạy cảm nếu bị lộ.

Cách khắc phục: Kết hợp GitOps với các công cụ chuyên quản lý secrets như **HashiCorp Vault**, **SOPS + KMS** để giữ secrets an toàn bên ngoài Git. Các công cụ này hỗ trợ tích hợp với ArgoCD hoặc Flux để tự động giải mã secrets khi triển khai.

#### GitOps Workflow

Git thường được sử dụng để lưu trữ mã nguồn ứng dụng. GitOps mở rộng thực hành này sang cả cấu hình ứng dụng, hạ tầng và quy trình vận hành.

Mọi thay đổi cả ở mức ứng dụng lẫn hạ tầng đều được tự động hóa thông qua hệ thống kiểm soát phiên bản (Git), đóng vai trò là ***single source of truth***. Một GitOps controller sẽ chịu trách nhiệm đảm bảo trạng thái trong Git luôn khớp với trạng thái thực tế của hệ thống theo cả hai chiều tức là vừa cập nhật cluster theo Git, vừa phát hiện những thay đổi trên cluster không xuất phát từ Git.

![GitOps Workflow](/images/1-Introduce/1.2-GitOps-Workflow/1.png)

**Quy trình GitOps cơ bản dành cho Kubernetes**

1. Developer commit các thay đổi vào Git repository chứa mã nguồn ứng dụng. Một container image sẽ được tạo ra và đẩy lên container registry.

2. Container registry là nơi lưu trữ các container image. Một image chứa tất cả những gì ứng dụng cần để chạy.

3. Có một Git repository thứ hai dùng để lưu cấu hình triển khai của ứng dụng.
Trong kiến trúc GitOps, đây là nơi định nghĩa trạng thái mong muốn (desired state) của hệ thống. Với dự án sử dụng Kubernetes, repository này sẽ chứa các file cấu hình triển khai dưới dạng Helm chart, Kustomize và các YAML manifest thuần tuý. Những cấu hình này mô tả đầy đủ cách ứng dụng được triển khai trên cluster bao gồm Deployment, Service, ConfigMap, Secret và các tham số cấu hình cho container image. Mọi thay đổi về hạ tầng hay cách triển khai đều được thực hiện thông qua Git, giúp đảm bảo tính kiểm soát, nhất quán và có thể audit.

4. Bất kỳ thay đổi nào trong Git repository đều được theo dõi bởi GitOps agent.
Khi phát hiện thay đổi, quá trình triển khai ứng dụng (hoặc hạ tầng) sẽ tự động diễn ra. Yêu cầu thay đổi trạng thái mong muốn của cluster sẽ kích hoạt quá trình đồng bộ tự động qua Argo CD (hoặc công cụ GitOps khác).

5. Hệ thống sẽ giám sát ứng dụng và so sánh trạng thái thực tế hiện tại với trạng thái mong muốn đã khai báo trong Git.
Việc đồng bộ diễn ra theo hai chiều. Nếu có thay đổi xảy ra trên cluster (không giống với mô tả trong Git), ta có thể chọn loại bỏ nó hoặc ghi ngược lại vào Git.

6. Container image sau đó được triển khai vào môi trường staging hoặc production.
Bạn có thể sử dụng GitOps để triển khai cho nhiều môi trường hoặc nhiều cluster. Một mô hình phổ biến là triển khai lên staging trước để chạy kiểm thử tích hợp hoặc hiệu năng. Điều này đảm bảo độ tin cậy cao hơn trước khi chuyển sang production.

7. Khi quá trình triển khai hoàn tất, các nhà phát triển có thể test ứng dụng để xác nhận rằng trạng thái cluster đã giống với trạng thái trong Git.
Quy trình này là một ví dụ về cách GitOps hoạt động – đây là một mô hình có thể áp dụng cho mọi môi trường cloud-native để quản lý cả việc provision hạ tầng và triển khai phần mềm.

#### Nguồn tham khảo

[GitOps Workflow](https://codefresh.io/learn/gitops/)




