## Description
- GitHub Actions can be used to automate the build, test, and deployment pipeline.
- A workflow that demonstrates this pipeline can be found at this POC's GitHub repository. See`.github/workflows/ci-cd.yml`
- This wiki explains the ideas and serves as a guide on how to use the workflow.


## A high-level diagram of the workflow
- TBD

## Terminologies and Concepts
- Workflow
  - A YAML file that resides at `.gihub/workflows` directory of a GitHub project.
  - Describes a series of automated processes (aka Jobs).
  - Can be triggered by a GitHub push event, pull request event, or simply by going to the **Actions** tab in the GitHub project and running the workflow manually.
  - Workflows can be written and triggered while being on different git branches.
    - Just like with managing the application codebase, workflows can be built and tested on non-master or non-mainline branches.
    - This allows teams to test and apply Code Review / QA processes prior to merging it into the mainline.
- Job runner
  - GitHub-hosted or self-hosted machines that run the workflow jobs.
  - GitHub provides Ubuntu Linux, Windows, and MacOS virtual machines but are limited to 2 vCPU cores and 7GB RAM.
- Job
  - A set of steps executed sequentially on a Job runner.
  - Each job gets its own fresh runner. In other words, jobs are isolated from each other.
  - Jobs by default run in parallel but can also be configured to be sequential by declaring dependencies to the other jobs.
- Actions
  - Custom applications for the GitHub Actions platform.
  - Used to help prevent writing repetitive and complex workflow codes.
  - Cloud providers like Amazon AWS provide Actions for common use cases such as AWS authentication in just three lines of workflow code.

## Additional Notes
- There are two workflows for this POC
  - **Automatic Deployment - CI/CD Demo via GitHub Actions and ECR/CodeBuild/ECS** `.github/workflows/ci-cd.yml`
    - This is the complete CI/CD workflow for the POC.
    - For now, it is recommended to be used ONLY for non-production environments as it automatically deploys a new release at the end.
  - **Manual Deployment - CI/CD Demo via GitHub Actions and ECR/CodeBuild/ECS** `.github/workflows/manual-prod-deploy.yml`
    - This is similar to the automatic deployment above except that it DOES NOT proceed with the rerouting of production traffic. In other words, it ends with the **Green Stage** (as per the diagram above).
    - This is the recommended workflow when there's a need for a release approval process, manual testing, or any other use cases where a "manual release" is required.
- Since this is just a POC, it certainly can be further improved with additional integrations and processes.
  - At the time of writing, automated UI tests are not included yet. There's still an ongoing evaluation of frameworks and 3rd party services for this use case at the moment.
  - As an idea, a Slack integration can certainly be added for PASS/FAIL notifications of each workflow job or its entirety.
- In this POC's workflow, there's a polling process that happens at the **Green** stage. There are currently no 3rd-party GitHub Actions for this so a shell script was written that triggers AWS API (via AWS CLI) to get the CodeDeploy statuses. See `ci-cd/waitForOtherServicesToBeReady.sh`
- In this POC's workflow, a command is sent to Amazon CodeDeploy to proceed with rerouting production traffic into the new replacement tasks (**GoLive Stage** in the diagram above). There are currently no 3rd-party GitHub Actions for this so a shell script was written for it. See `ci-cd/promoteGreenInfrastructure.sh`

## How to use
### Trigger manually via GitHub Actions UI
  - Go to the POC's GitHub project then select **Actions** tab
  - Under **Workflows**, select the name of the workflow
  - Click the **Run Workflow** dropdown, select the branch where the workflow resides, then click **Run Workflow**
<br />

### Trigger via GitHub events
  - There are several GitHub events available to trigger a workflow but the most common ones are the `push` and `pull_request` .
  - To trigger the workflow on these events, edit the workflow's `on` section and specify the event and the Git branch that would be receiving that event.
    - For a list of GitHub events, see https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows
  - For example, to trigger the workflow on a `push` event
    - Checkout the target-branch
    - Ensure that the `push` and `branches: [ target-branch ]` are set at the `on` section of the workflow file.
    - Make some changes to any files then commit/push the changes.
    - Go to the **Actions** tab of the project to see the workflow execution in realtime.
<br />

### Storing sensitive data to GitHub and using them in the workflow
- For security best practices, sensitive information such as AWS credentials must be placed on the GitHub project's Secrets page.
- To do this
  - Go to **Settings** tab of the project.
  - Under **Security**, select **Secrets** then **Actions.**
  - Click **New repository secret.**
  - Enter the secret name identifier (e.g. `AWS_ACCESS_KEY` ) and the value.
  - NOTE: Once it's stored, the value can no longer be viewed.
- To access this in the workflow, use GitHub Actions "string interpolation" syntax and the `secrets` object (e.g. `${{ secrets.your-secret-name }}` )
- IMPORTANT: Secrets CANNOT be passed from one job to another nor printed out on any command. GitHub Actions masks all these data for security reasons.
<br />

### Define infrastructure environment and global settings
- Custom environment variables can be defined globally using the `env` section in the workflow.
- Use GitHub Actions "string interpolation" syntax and the `env` object to use them. (e.g. `${{ env.environment-variable-name }}` )
- Set the following infrastructure environment variables accordingly:
  - `ECR_REGISTRY` is the Elastic Container Registry name used in a given AWS region.
  - `ECR_REPOSITORY` is the Elastic Container Registry image repository.
  - `AWS_REGION` is the region where the Amazon ECS cluster resides.
  - `ECS_CLUSTER_NAME` is the name of the ECS cluster.
  - `ECS_SERVICE_LIST` is a space-delimited string consisting of the names of the ECS Services that will be updated during a deployment.
  - `GREEN_READY_TIMEOUT` is the maximum time to wait (in minutes) for ECS services to go online in the "green" environment during deployment.
    - When the timeout is reached, a rollback occurs.
    - Value format is "_x_ minutes" where _x_ is the number of minutes.
    - NOTE: Make sure this value is less than the `timeout-minutes` of the job running the deployment as well as the "wait time for rerouting production traffic" at Amazon CodeDeploy.
<br />


### Adding jobs and steps into the workflow
- Jobs can be added under the `jobs` section in the workflow.
- At the job level, the following parameters were used for this POC:
  - `runs-on` specifies the type of GitHub-hosted or self-hosted machine to use.
  - `timeout-minutes` is the allowed execution time of a given job.
  - `needs` declare the dependencies to other jobs.
  - `steps` is a sub-level containing the different steps of job.
  - `outputs` are key/value data that are returned by a job and can be used on subsequent jobs.
- A job can be identified by its declaration name under the `jobs` section.
  - To make a job depend on the successful completion of one or multiple jobs
    - Add `needs: [  job1, job2, ... ]`
    - NOTE: If one of the dependent jobs fails, the job will not execute.
  - To use the output of any of the preceding jobs
    - Add `needs: [  job1, job2, ... ]`
    - Use GitHub Actions "string interpolation" syntax. (e.g. `${{ needs.job1.outputs.keyName }}` )
      - In the example above, `job1` has an `outputs` declaration for `keyName`
- A step can be identified using a `name` and `id` but subsequent steps can only refer to it using the `id` .
- A step can execute 3rd party GitHub Actions by using the `uses` parameter.
- A step can execute a command in the job runner using the `run` parameter.
- A step can use the output of a program (e.g. shell script) that's run on a preceding step. To illustrate:
  - `job1` has `step1` and `step2`
  - `step1` runs a shell script
  - The shell script must echo the output. For example: `echo "::set-output name=myKey::myValue"`
  - For `step2` to get the `myValue`, use the "string interpolation" syntax: `${{ steps.step1.outputs.myKey }}`
<br />

### Manually deploying to production infrastructure (Production traffic reroute) in Amazon CodeDeploy
- Login to AWS Console.
- Under **Developer Tools**, select **CodeDeploy.**
- On the left nav menu, select **Deployments** under **Deploy.**
- Find the deployments with the `Ready` status and view the details for each on their own browser tabs.
- Click **Reroute traffic** for each deployment.
<br />

### How to test
- Checkout the `master` git branch of this POC.
- Edit the following files by incrementing the version number currently set
  - `frontend/public/index.html`
  - `laravel/app/app/Repositories/Metadata/Services/MetadataService.php`
  - `laravel/app/tests/Unit/ExampleTest.php`
  - `node/app.module.js`
  - `node/tests/app.module.test.js`
- Commit and push the changes.
- Login to GitHub then go to this POC's project repository.
- Select the **Actions** tab.
- For testing a complete CI / CD workflow, do the following
  - Select `Automatic Deployment - CI/CD Demo via GitHub Actions and ECR/CodeBuild/ECS`
  - Click the **Run workflow** dropdown then the **Run workflow** button.
  - After the workflow has been completed, make sure that the incremented version number appears on the following sites:
    - https://devactivityright.com
    - https://api.devactivityright.com
    - https://devactivityright.com/api
    - https://devactivityright.com/node-api
- For testing Blue/Green Deployments with manual production traffic rerouting
  - Select `Manual Deployment - CI/CD Demo via GitHub Actions and ECR/CodeBuild/ECS`
  - Click the **Run workflow** dropdown then the **Run workflow** button.
  - After the workflow has been completed
    - Make sure that the current (with the old version numbers) are appearing on the following sites
      - https://devactivityright.com
      - https://api.devactivityright.com
      - https://devactivityright.com/api
      - https://devactivityright.com/node-api
    - Make sure that the ones with the incremented version number are appearing on the following sites
      - https://devactivityright.com:8443
      - https://api.devactivityright.com:8443
      - https://devactivityright.com/api:8443
      - https://devactivityright.com/node-api:8443
  - Manually deploy to production infrastructure (Production traffic reroute) in Amazon CodeDeploy
    - Login to AWS Console.
    - Under **Developer Tools**, select **CodeDeploy.**
    - On the left nav menu, select **Deployments** under **Deploy.**
    - Find the deployments with the `Ready` status and view the details for each on their own browser tabs.
    - Click **Reroute traffic** for each deployment.
  - Make sure all the sites above (including the ones that use the port `8443` ) are now pointing to the latest incremented version.