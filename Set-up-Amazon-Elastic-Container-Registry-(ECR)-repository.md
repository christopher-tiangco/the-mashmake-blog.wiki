## Description

- This wiki lists the steps for setting up the private repository of this POC project on Amazon Elastic Container Registry (ECR).
- For this POC, the name of the ECR repository will be `demo-github-aws-ci-cd`.


## Steps
- Login to AWS Console.
- Under **Containers**, select **Elastic Container Registry.**
- Click **Create repository** then enter the following
  - Visibility settings = Private
  - Repository name = `demo-github-aws-ci-cd`
- Click **Create repository.**
- In the **Private** repository listing, note down the container registry name being used - this is the string before the "forward slash" under the **URI** column.
- Launch a Bash terminal and authenticate the Docker client to the AWS ECR repository above by running: 
```
aws ecr get-login-password --region your-aws-region | docker login --username AWS --password-stdin your-container-registry-name-above
```
