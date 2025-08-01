---
title: "Configure CodeBuild"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 7.3 </b> "
---

In this section, we will proceed to create a CodeBuild project and configure it according to the stages we mentioned earlier.

#### Create Connection

Access CodeBuild in the Settings section, select `Connections` and create a new connection named `workshop-2-github-connection`.

![Create Connection](/images/7-CI-CD/3-CodeBuild/3.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/4.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/5.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/6.png)

If you haven't set up a connection with GitHub yet, click the Install a new app button to start the integration process. This will help CodeBuild access your GitHub repository securely.

In case you have connected before, just select the already installed application from the list as shown in the illustration, no need to repeat the installation step.

![Create Connection](/images/7-CI-CD/3-CodeBuild/7.png)

![Create Connection](/images/7-CI-CD/3-CodeBuild/8.png)

Thus, we have successfully created a connection with GitHub and can use it in CodeBuild.

#### Configure CodeBuild Frontend

Access CodeBuild and create a new project named `workshop-2-shopnow-frontend`. Configure according to the following steps:

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/1.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/2.png)

Configure Source with the Github Connection just created.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/12.png)

After clicking `Manage account credentials`, we will be redirected to another page and we will select the Github Connection just created.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/18.png)

Click `Save` and you will be notified of successful connection to Github as shown in the image.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/19.png)

Next, we will configure the Trigger so that CodeBuild can automatically trigger when there is a new Tag in the GitHub repository.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/14.png)

Event type: `PUSH` → Select the type of GitHub Webhook event that will trigger the build, here it's when there's a new push to the repo.

Filter group 1:

- Condition: `START_BUILD` → Meaning the condition to start a new build.

- Type: `HEAD_REF` → Type of value to filter, here it's HEAD_REF, corresponding to the branch or tag just pushed.

- Pattern: `^refs/tags/.*` → This regex will match all Git tags like `refs/tags/v1.0.0`, `refs/tags/release-1`, etc.

Thus, when we push a tag like v1.0.0, CodeBuild will automatically trigger and build.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/15.png)

Next, we will configure the components as follows:

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/9.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/10.png)

Note in the Role name section, we will add the Policy just created to this Role.

Next, we will configure the Environment with the necessary environment variables.

| Name | Value | Type
|------|-------|-----
| REACT_APP_BASE_API_URL | https://kong-proxy.tranvix.click/api | Plaintext
| SONAR_HOST_URL | https://sonarqube.tranvix.click | Plaintext
| ECR_REPOSITORY_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-frontend | Plaintext
| ECR_LOGIN_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com | Plaintext
| CONFIG_REPO_URL | https://github.com/tranvix0910/shopnow-frontend-config.git | Plaintext
| AWS_ACCOUNT_ID | <ACCOUNT_ID> | Plaintext
| AWS_DEFAULT_REGION | ap-southeast-1 | Plaintext

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/11.png)

At this step, we will choose how to configure the build steps for CodeBuild. AWS provides two options:

- `Insert build commands`: Write build commands directly in the project configuration interface.

- `Use a buildspec file`: Use a YAML file named buildspec.yml containing all build commands — this is the optimal way and can be controlled by Git.

Since we will define the pipeline in the buildspec.yml file placed in the root of the source code, please select:

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/13.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/16.png)

Thus, we have successfully created the CodeBuild Project.

After creating the Project, proceed to assign the IAM Policy to the CodeBuild Role.

```bash
aws iam attach-role-policy --role-name codebuild-workshop-2-shopnow-frontend-service-role --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/workshop-2-shopnow-codebuild-policy
```

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/23.png)

Thus, we have successfully created the CodeBuild project for Frontend.

#### Configure CodeBuild for User Service

Create a CodeBuild project named `workshop-2-shopnow-user-service`.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/28.png)

Select the Repository containing the User Service source code.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/29.png)

Configure CodeBuild to only Trigger when a Tag is created.

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/30.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/31.png)

Configure Environment with the necessary environment variables.

| Name | Value | Type
|------|-------|-----
| SONAR_HOST_URL | https://sonarqube.tranvix.click | Plaintext
| ECR_REPOSITORY_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/shopnow/shopnow-user-service | Plaintext
| ECR_LOGIN_URI | <ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com | Plaintext
| CONFIG_REPO_URL | https://github.com/tranvix0910/shopnow-backend-config.git | Plaintext
| AWS_ACCOUNT_ID | <ACCOUNT_ID> | Plaintext
| AWS_DEFAULT_REGION | ap-southeast-1 | Plaintext

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/35.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/32.png)

![Create CodeBuild Project](/images/7-CI-CD/3-CodeBuild/33.png)

Proceed to add Policy to the CodeBuild Role.

```bash
aws iam attach-role-policy --role-name codebuild-workshop-2-user-service-service-role --policy-arn arn:aws:iam::022499043310:policy/workshop-2-shopnow-codebuild-policy
```

Thus, we have successfully created the CodeBuild project for User Service.

The remaining Services are configured similarly, just need to select the correct Repository and configure Trigger and Environment appropriately. 