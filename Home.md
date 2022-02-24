# ActivityRight on AWS ECS Infrastructure with Continuous Integration   Continuous Delivery capability


## The Problem
Currently, ActivityRight's AWS infrastructure is incapable of auto-scaling due to its deployment strategy. It uses Envoyer ([https://envoyer.io](https://envoyer.io/)) for zero-downtime deployments and makes it really easy, convenient, and safe to deploy the application. The issue however is that, newly created EC2 instances in ActivityRight’s cluster MUST be manually registered into Envoyer. Likewise, terminated instances in the cluster do not get deregistered from Envoyer. This manual intervention renders ActivityRight's auto-scaling setup ineffective without resorting to writing complex automation scripts.

Also, ActivityRight's infrastructure uses multiple tech stacks currently spread out into separate production EC2 instances. These instances were "manually" configured (and documented) and stored as Amazon Machine Images (AMIs) for replicability. However,  maintaining these instances and their configuration has always been a very time-consuming exercise even for tasks such as basic security patching or version upgrades. Furthermore, there's always the risk of misconfiguration and production-only bugs that couldn't be replicated on developer environments.

Lastly, infrastructure and release processes are inconsistent across the organization. Engineers/ops who work on their designated products are usually the only ones who possess the knowledge and skills to operate their infrastructure. 

## The Goal
In late 2020, we started migrating our development environment for ActivityRight and ParentNotices to Docker containers with the goal of moving towards a microservice architecture. We worked with these containers throughout 2021 and found significant benefits such as environment consistency among the team, well-documented configuration, the ability to easily integrate with microservices built on different tech stacks, etc. 

Containerization of our environment now makes it more conducive to solve the issues mentioned above, apply Continuous Integration/Continuous Delivery (CI/CD) best practices, and paves the way for a more standardized approach to infrastructure and software releases.

The next step is to be able to deploy these containers into our staging/production environments while adhering to CI/CD best practices and using the available tools/services that our development teams already have at their disposal. Once it's proven that this is an effective and manageable DevOps process for ActivityRight and ParentNotices, the hope is that other TransACT products (that are capable of being containerized) will be gradually transformed over time to follow this approach.

## The Project
This is a proof-of-concept (POC) project to demonstrate two major ideas: Deployment of software into an AWS container infrastructure (Orchestration) and automating the different stages that lead to its release (CI/CD).
The software being deployed is NOT an actual TransACT product. Instead, it's a simple webpage rendered by the same tech stack that currently runs ActivityRight in production. The tech stack configuration and a few software dependencies (e.g. app frameworks) were also borrowed from the production environment so that this project can be used as the foundation (starting point) for the new "containerized" infrastructure that ActivityRight will be migrated to.
<br />

### Environment/Infrastructure components
- Docker
  - The containerization technology being used across environments.
<br />

- Amazon Elastic Container Service (ECS)
  - The container orchestration service exclusive to Amazon AWS.
  - This was chosen over Kubernetes (or Amazon EKS) due to its opinionated/straightforward approach to managing a cluster of containers and deployment of applications into them. Kubernetes, on the other hand, can be a bit of a learning curve as there are many ways to do certain things such as software deployments or various plugins that exist for doing certain tasks. Most importantly, Amazon ECS "control plane" is fully managed by AWS whereas with Kubernetes, control plane components need to be set up and managed.
<br />

- Amazon EC2 instances
  - In the context of ECS, EC2 instances are referred to as container instances where docker containers are run.
  - Aside from the ability to autoscale containers across a given cluster, AWS provides the ability to autoscale container instances as well to ensure high availability.
<br />

- Amazon Route53
  - DNS service by Amazon AWS.
  - The domain used for this project was registered at Route53. Its `A record` points to the public DNS of the load balancer.
<br />

- Amazon Application Load Balancer (ALB)
  - The load balancer that's being used by the ECS cluster environment.
  - Has the ability to route traffic to specified target groups based on a given set of rules (e.g. If Host is A then forward traffic to target group A; If Path is B then forward traffic to target group X else forward traffic to target group Z by default).
<br />

- Amazon Target Groups
  - Logical grouping of target EC2 instances, ECS containers, Lambda functions, etc. behind a load balancer.
  - Target groups provide the load balancer with the information it needs to direct traffic to these registered targets.
<br />

- Amazon Certificate Manager (ACM)
  - SSL certificate provisioning service by Amazon AWS.
<br />

- Amazon Cloudwatch
  - Monitoring service for AWS resources. It collects operational data in the form of logs, metrics, and events.
<br />

### CI / CD components
- GitHub Actions
  - Automated workflows that are available to every GitHub project.
  - Workflows are used for build creation and various automation processes known as jobs.
  - This was chosen over AWS Codepipeline or Jenkins as it's one less thing to manage (in terms of service or infrastructure).
  - The workflow code is intuitive/declarative in nature and is part of the project's codebase.
  - Github-hosted machines can be provisioned to run the workflow jobs.
  - Has the ability to run custom applications called "Actions" provided by 3rd party entities (e.g. Amazon AWS) to trigger certain tasks (e.g. Configure AWS credentials) without having to write repetitive codes and complex commands.
<br />

- Amazon Elastic Container Registry (ECR)
  - Container registry service provided by Amazon AWS.
<br />

- Amazon CodeBuild
  - Amazon's fully managed CI service that runs tests and produces build artifacts ready for deployment.
  - In this POC
    - Software builds are done in GitHub Actions then pushed to Amazon ECR. GitHub Actions then trigger CodeBuild to pull the build from ECR and run tests against it.
    - In short, CodeBuild is only used to run tests against the build.
    - This approach was chosen instead of running the tests in GitHub Actions for two reasons:
      - A build artifact is always a potential software that's going to be released. Therefore, running tests against it provides a more consistent outcome.
      - A CodeBuild project can be configured to use different compute types (e.g. up to 72 vCPUS / 255GB RAM) whereas GitHub Actions use job runners fixed at 2 vCPUs / 7GB RAM. In other words, applications that run compute-intensive tests can utilize a more powerful environment and potentially reduce test execution times.
<br />

- Amazon CodeDeploy
  - Fully managed deployment service by Amazon AWS.
  - Has native integration with Amazon ECS to provide the ability to do Blue/Green deployment strategy.
  - In this POC
    - Software deployments with Amazon ECS are done by updating a "blueprint" that describes where to pull the container image from and how a container is launched. This "blueprint" is also known as "Task Definition".
    - An update to Task Definitions will trigger ECS to spawn new containers and replace the old ones that were pointing to an older version of the software. This is also known as a Rolling Update deployment strategy which is default to Amazon ECS.
    - This strategy works well with deployments of monolith applications or a single microservice with strict backwards compatibility.
    - ActivityRight's architecture, however, is different such that the tech stack and software components are spread out to multiple containers with tight dependencies (i.e. frontend needs to talk to a PHP backend API on one container and to a NodeJS backend API on another container). In addition, ActivityRight's software releases usually have code (and sometimes configuration) changes that span across these tech stacks and components without strict backwards compatibility. If a major (breaking) change on any of the components suddenly goes online before the other dependent components, a downtime is likely going to occur.
    - With the Blue/Green deployment strategy, downtime scenarios can be minimized by providing one last opportunity for the application to be verified and tested prior to receiving production traffic.
<br />

### Application tech stack
- PHP 7.4 w/ Laravel 5.5 and Nginx 1.18
  - Laravel is the PHP application framework used for serving the REST API backend.
  - Nginx is used as the HTTP server for running the PHP scripts as well as a reverse proxy.
<br />

- NodeJS 12.21 w/ Express and Jest
  - Express is the NodeJS application framework used for serving the REST API backend.
  - Jest is the unit testing framework.
<br />

- Nginx 1.21
  - Used as the HTTP server for the frontend.
<br />

### Prerequisites
- A domain registered at **Amazon Route53.**
- A valid wildcard SSL certificate for the domain (ideally, one that's created by **Amazon Certificate Manager**).
- **Amazon VPC** where the infrastructure will reside and has available Elastic IP addresses.
- **AWS VPC Security Group** that would allow incoming traffic to the sites hosted in the infrastructure.
- **AWS IAM** user account that has Administrator-level access. Must also have the account's Access and Secret Key for AWS CLI configuration.
- Admin-level access to the GitHub repository where this POC project resides.
- GitHub Personal Access Token (PAT) that includes the following scopes: `repo` and `workflow`
- Access to a Bash terminal (either via a Linux VM if using Windows or a MacOS terminal) with
  - AWS CLI already configured to use the **AWS IAM** user keys and default region set to `ca-central-1`
  - Docker CLI
  - Checked-out Git repository of this project
- Access to EC2 keypairs used. This can be found at https://bit.ly/3Hg8GLu
<br />

### Steps for building the POC
- [Set up Amazon Elastic Container Registry (ECR) repository](https://github.com/christopher-tiangco/the-mashmake-blog/wiki/Set-up-Amazon-Elastic-Container-Registry-(ECR)-repository)
- Set up Amazon ECS infrastructure
- Set up Amazon CodeBuild
- Using GitHub Actions, Amazon ECR/CodeBuild/ECS to trigger Continuous Integration / Continuous Deployments (CI/CD)
<br />

### Additional Notes
- This POC was done in the Canada AWS region `ca-central-1` using the same `activityright-vpc` VPC of the current production infrastructure. Careful steps were taken not to tamper any existing VPC components and AWS resources being used by the current production infrastructure.
- The POC uses `devactivityright` as the name of the environment (`devactivityright.com` for the domain) and will be used throughout all the documentation.
- `devactivityright` will essentially become an "experimental" environment once the ActivityRight application (along with its associated components) has been deployed and fully running.
- At the time of writing, none has been selected yet as the technology to use for automated UI testing.
- Once the AWS infrastructure and services are solidified, the steps for building this proof-of-concept will need to be turned into "Infrastructure as Code" using either Terraform or AWS CDK in order to be able to recreate it for ParentNotices and others.
