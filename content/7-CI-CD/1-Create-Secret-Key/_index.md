---
title: "Create Secret Key"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 7.1 </b> "
---

#### Github Secret Key

Access Github Settings at `https://github.com/settings/profile` and select `Developer settings`.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/1.png)

Select `Personal access tokens` -> `Tokens (classic)`

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/2.png)

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/3.png)

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/4.png)

Then Github will ask us to login

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/5.png)

Configure as shown in the image below. Since CodeBuild only needs permission to commit to the repository, configuring repo permissions is sufficient.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/6.png)

Next, select `Generate token` to create a new token.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/7.png)

After creating a new token, Github will display the new token. We need to note to save this token because it cannot be displayed again later.

Next, we proceed to save the Github Token to Secrets Manager. Access AWS and find the Secrets Manager service.

Select `Store a new secret`

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/8.png)

Select `Secret type` as `Other type of secret` and enter the name `GITHUB_TOKEN` and enter the Github token in `Secret value`.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/9.png)

Select `Next` to name and save the token to Secrets Manager.

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/10.png)

![Secret Key Github](/images/7-CI-CD/1-Create-Secret-Key/11.png)

Thus, we have successfully saved the Github token to Secrets Manager.

#### SonarQube Secret Key

Access the SonarQube server using the domain you have deployed and proceed to create a new User.

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/12.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/13.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/14.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/15.png)

After creating a new User, we proceed to login and create a Token with the newly created User.

Access `My Account` -> `Security` -> `Generate Tokens`

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/16.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/17.png)

Proceed to create a new Token and save the Token.

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/18.png)

Access AWS and find the Secrets Manager service and do the same as saving the Github Token.

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/8.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/19.png)

![Secret Key SonarQube](/images/7-CI-CD/1-Create-Secret-Key/20.png)

Thus, the Secret Keys have been created and saved to Secrets Manager. 