---
title: "Tạo Route 53 Hosted Zone và ACM Certificate"
date: "`r Sys.Date()`"
weight: 5
chapter: false
pre: " <b> 3.5 </b> "
---

#### Tạo Route 53 Hosted Zone

Truy cập vào Route 53 và chọn `Create Hosted Zone`

![install](/images/3-AWS-Resource/3.5-Route53/1.png)

Nhập domain vào `Domain name` và chọn `Create`

![install](/images/3-AWS-Resource/3.5-Route53/2.png)

Sau khi tạo xong, bạn sẽ thấy các bản ghi DNS đã được tạo sẵn và chú ý đến các bản ghi `NS` và `SOA`

- NS là Name Server, được sử dụng để chỉ định các server DNS cho domain.

- SOA là Start of Authority, được sử dụng để chỉ định server DNS chính cho domain.

![install](/images/3-AWS-Resource/3.5-Route53/3.png)

Tiếp theo chúng ta sẽ truy cập đến bên cung cấp Domain để thay đổi các bản ghi DNS. Chú ý bỏ các dấu chấm trong domain.

![install](/images/3-AWS-Resource/3.5-Route53/4.png)

Sau đó chúng ta tiến hành lưu lại và chờ đợi 10 phút để các bản ghi DNS được cập nhật.

#### Tạo ACM Certificate

Truy cập vào ACM chọn `Request`

![install](/images/3-AWS-Resource/3.5-Route53/5.png)

Chọn `Request a public certificate` và `Next`

![install](/images/3-AWS-Resource/3.5-Route53/6.png)

Nhập domain của bạn vào `Domain name` và chọn `Next`

![install](/images/3-AWS-Resource/3.5-Route53/7.png)

Ở phần này chúng ta tạo Wildcard Certificate với tên miền `*.tranvix.click` cho dự án. Do dự án có nhiều subdomain nên chúng ta cần tạo Wildcard Certificate để giảm thiểu số lượng Certificate không cần tạo và cấp nhiều chứng chỉ riêng lẻ cho từng subdomain.

Với một wildcard certificate, chỉ cần:

- Xác minh DNS 1 lần duy nhất.

- Không phải theo dõi ngày hết hạn cho từng subdomain riêng.

- Quản lý tập trung và dễ kiểm soát.


Như vậy đã tạo xong ACM Certificate. Nhưng vấn đề là chúng ta cần phải có các bản ghi DNS để ACM Certificate có thể hoạt động. Trạng thái hiện tại của ACM Certificate là `Pending validation`

![install](/images/3-AWS-Resource/3.5-Route53/8.png)

Chúng ta tiến hành tạo các bản ghi DNS trong Route 53.

![install](/images/3-AWS-Resource/3.5-Route53/9.png)

![install](/images/3-AWS-Resource/3.5-Route53/10.png)

Kiểm tra Route 53 để xem bản ghi DNS đã được tạo chưa.

![install](/images/3-AWS-Resource/3.5-Route53/11.png)

Trạng thái của Certificate đã thay đổi thành `Issued`

![install](/images/3-AWS-Resource/3.5-Route53/12.png)

Như vậy đã tạo xong ACM Certificate.











