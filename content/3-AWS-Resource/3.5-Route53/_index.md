---
title: "Create Route 53 Hosted Zone and ACM Certificate"
date: "`r Sys.Date()`"
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

#### Create Route 53 Hosted Zone

Access Route 53 and select `Create Hosted Zone`

![install](/images/3-AWS-Resource/3.5-Route53/1.png)

Enter your domain in `Domain name` and select `Create`

![install](/images/3-AWS-Resource/3.5-Route53/2.png)

After creation is complete, you will see DNS records that have been pre-created and note the `NS` and `SOA` records

- NS is Name Server, used to specify DNS servers for the domain.

- SOA is Start of Authority, used to specify the main DNS server for the domain.

![install](/images/3-AWS-Resource/3.5-Route53/3.png)

Next we will access the Domain provider to change the DNS records. Note to remove the dots in the domain.

![install](/images/3-AWS-Resource/3.5-Route53/4.png)

Then we proceed to save and wait 10 minutes for the DNS records to be updated.

#### Create ACM Certificate

Access ACM and select `Request`

![install](/images/3-AWS-Resource/3.5-Route53/5.png)

Select `Request a public certificate` and `Next`

![install](/images/3-AWS-Resource/3.5-Route53/6.png)

Enter your domain in `Domain name` and select `Next`

![install](/images/3-AWS-Resource/3.5-Route53/7.png)

In this section we create a Wildcard Certificate with domain name `*.tranvix.click` for the project. Since the project has many subdomains, we need to create a Wildcard Certificate to minimize the number of unnecessary Certificates and avoid creating multiple individual certificates for each subdomain.

With a wildcard certificate, you only need:

- DNS verification once only.

- No need to track expiration dates for each individual subdomain.

- Centralized management and easy control.

Thus the ACM Certificate has been created. But the issue is that we need to have DNS records for the ACM Certificate to work. The current status of the ACM Certificate is `Pending validation`

![install](/images/3-AWS-Resource/3.5-Route53/8.png)

We proceed to create DNS records in Route 53.

![install](/images/3-AWS-Resource/3.5-Route53/9.png)

![install](/images/3-AWS-Resource/3.5-Route53/10.png)

Check Route 53 to see if the DNS records have been created.

![install](/images/3-AWS-Resource/3.5-Route53/11.png)

The Certificate status has changed to `Issued`

![install](/images/3-AWS-Resource/3.5-Route53/12.png)

Thus the ACM Certificate has been created successfully. 