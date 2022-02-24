## Description
- This wiki lists the steps for setting up **CodeBuild** projects for each of ActivityRight's containerized components hosted in the ECS infrastructure.
- For this POC
  - Amazon CodeBuild is only used for running unit tests on each of the components.
  - There's no framework being used for the `frontend` at this point so, this only applies to the `backend-laravel` and `backend-nodejs` components.
- GitHub Actions will send `buildspec.yml` to these CodeBuild projects. Each project will then pull the build from Amazon ECR then run the tests against them.


## Steps
- Login to AWS Console.
- Under **Developer Tools**, select **CodeBuild** then **Create build project.**
  - Set the following
    - Name = `demo-github-aws-ci-cd-laravel-test`
    - Under **Source**
      - Source Provider = **GitHub**
      - Repository = **Connect with a GitHub personal access token**
        - NOTE: If previously connected to GitHub, select **Repository in my GitHub account** above instead.
      - Set the **GitHub Personal access token** then click **Save token.**
      - Repository URL = <the repository URL of this POC>
    - Under **Environment**
      - Operating system = **Amazon Linux 2**
      - Runtime  = **Standard**
      - Image = (select the highest version in the dropdown)
      - Privileged = Yes
      - Role name = `codebuild-demo-github-aws-ci-cd-service-role`
  - Click **Create build project**
  - Repeat by creating a build project for `demo-github-aws-ci-cd-node-test`
    - Under Environment, select **Existing service role.**
    - Duplicate the current browser tab, go to AWS Console dashboard and go to IAM.
    - In the left nav menu, under **Access management**, select **Roles.**
    - Search for `codebuild-demo-github-aws-ci-cd-service-role` then select it.
    - Take note of the **Role ARN** by copying it into the clipboard.
    - Go back to the previous tab (for building a CodeBuild project) then paste the **Role ARN** from the previous tab into the **Role ARN** field.
  - Click **Create build project.**
- Go back to the AWS dashboard.
- Under **Security, Identity & Compliance**, select **IAM.**
- On the left nav menu, select **Roles** under **Access management.**
- Search for `codebuild-demo-github-aws-ci-cd-service-role` then select it.
- Under **Permissions policies**, there should be two policies attached to it. Do the following for both (right-click on each then open them in separate browser tabs):
  - NOTE: This step is required so that CodeBuild can pull the container image from Amazon ECR.
  - Click **Edit policy.**
  - Do the following using the Visual Editor
    - Click **Add additional permissions**
    - Service = Elastic Container Registry
    - Actions = All Elastic Container Registry actions (ecr:\*)
    - Resources = All resources
  - Click **Review policy.**
  - Click **Save changes.**

## Additional notes
- Amazon CodeBuild requires a `buildspec.yml` file containing instructions on how to run the unit tests.
- This file can be found under `ci-cd` directory of the project.
- During deployments, the **GitHub Action** used in the workflow requires this file.
