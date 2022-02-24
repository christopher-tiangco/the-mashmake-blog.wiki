## Description
- This wiki lists the steps that have been taken to set up an AWS containerized infrastructure using Amazon ECS.
- The end result is a proof-of-concept (POC) that will be used as the foundation (starting point) for migrating the current ActivityRight infrastructure.
- The software deployed for this POC is a simple static webpage. However, a cross-section of ActivityRight's architecture was used to build the POC. Specifically, there's a `frontend` service, a `backend` API service running Laravel PHP framework and another `backend` API service running NodeJS.
- Each service has an endpoint that can be accessed via a web browser to load their corresponding static webpage.

## Additional Notes for this POC
- Used the existing `activityright-vpc` AWS VPC.
- Used the existing `ActivityRight Staging Webservers` security group.

## Concepts / Terminologies
- ECS Cluster
  - Logical grouping of EC2 instances that run the ECS containers. In other words, it's simply just a namespace.
<br />

- Task Definition
  - Describes how the container is launched into the cluster such as the resources it requires, port mappings, container image, etc.
  - Written in JSON format.
<br />

- Task
  - An instance of a task definition.
  - This is the container that gets deployed into the ECS cluster.
<br />

- Network modes supported by Amazon ECS
  - Host mode
    - a task (container) shares the same network interface as its host.
    - Limitation: multiple containers on the same host cannot expose the same port. Also, there's no way to do port mappings with this mode.
  - Bridge mode
    - addresses the limitation of **host mode** through "dynamic" port mappings via a "virtual network bridge".
    - with this mode, multiple containers exposing the same port can coexist on the same host. However, the host would then need to expose dynamic/random ports for ingress then the "virtual bridge" takes care of routing to the containers. All traffic is then coming into the same port from the containers' perspective.
    - Drawback: A separate "discovery mechanism" is needed in order for ingress to reach its intended target. In other words, a client or service that needs to communicate to another service may have to go through several resources (e.g. Load balancer / Target Groups and Cloud Map service) which could introduce another layer of complexity.
<br />

- awsvpc
  - each task (container) has its own Elastic network interface (ENI) and receives its own unique private IP in the VPC. These ENIs are then attached to the tasks' hosts.
  - with this mode, the task's network interface is completely separate from the ENI that its host uses. This allows the ECS containers more networking flexibility and control.
  - this is the network mode chosen for the POC as AWS recommends it as suited for most ECS use cases. Also, this is the only network mode available when using Fargate-backed infrastructure.
  - Drawbacks:
    - There are limits on the number of ENIs that can be attached to a task's host. In other words, the number of tasks that can be placed into the host is equal to the number of ENIs that can be attached to that host. **Awsvpc ENI trunking** solves this limitation (see below).
    - Containers in this network mode DO NOT have outbound internet access.  To solve this, containers must be placed into a private subnet that routes outbound traffic to a VPC NAT Gateway residing on a public subnet (see steps for setting up the ECS Cluster network below).
<br />

- awsvpcTrunking
  - This addresses the limitation of the "one ENI per task per host" issue mentioned above.
    - NOTE: Arguably, maintaining lots of EC2 hosts running at any point in time can prevent the issue where a task couldn't get provisioned due to insufficient ENIs. However, that could get really costly and potentially wasted resources, especially for hosts not being utilized at all times. In short, AWS doesn't have an "autoscaling policy for ENIs".
  - When enabled for the AWS account, two ENIs are created for every EC2 host that gets created. One ENI is for host-level networking. The other (the trunk ENI) would be the "trunk" for all the additional "branch" ENIs that get created.
    - NOTE: Enabling this is applied to all the ECS clusters.
  - The "branch" ENIs get created whenever tasks get placed into a host. It gets deleted whenever these tasks are removed.
  - Limitations: Only certain compute types support ENI trunking. See <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-instance-eni.html#eni-trunking-supported-instance-types>.
<br />

- Launch Types
  - AWS has the capability to launch tasks on EC2-backed instances, serverless compute platforms (aka Fargate) or external compute instances (e.g. on-premise).
  - In this POC, we've chosen EC2 as the backing infrastructure as research suggested that Fargate is an expensive option due to the convenience it provides.
<br />

- ECS Service
  - Runs and maintains a specified number of tasks in the cluster using a scheduler.
  - Registers tasks into a specified Target Group so that the load balancer can route incoming traffic into them.
  - Handles autoscaling of tasks across the ECS cluster (if enabled).
  - Handles task replacement when an update of a task definition is detected. If Blue/Green deployment strategy is used, it communicates with Amazon CodeDeploy to facilitate the task replacement.
<br />

- Auto Scaling Group
  - Logical grouping of EC2 instances for the purpose of autoscaling.
  - Defines the number of EC2 instances running at any point in time as specified by a given desired/min/max which gets evaluated according to specified scaling policies.
<br />

- Capacity Provider
  - ECS cluster coordinates with Autoscaling groups through Capacity Providers to scale out (or in) according to scaling policies set in the ECS Service level.
  - In other words, if the cluster detects that more capacity units are required to handle the current workload, it will ask the Capacity Provider to relay the information to Autoscaling Groups to provision more EC2 instances (scale-out). Likewise, if the cluster does not require that many capacity units, it would ask the Capacity Provider to relay scale-in requests to the Autoscaling Group.
<br />

- Blue/Green Deployment strategy
  - Allows for verifying/testing an application prior to routing production traffic into it.
  - Two identical environments would exist called "blue" and "green" during a software update. The "blue" environment receives production traffic while the "green" environment is where the newly updated application resides.
  - The "green" environment is then promoted to "blue" to start receiving production traffic either by manually triggering a "reroute" or automatically as soon as certain conditions have been met.
  - In this POC
    - ECS Services are configured during setup to use Amazon CodeDeploy to facilitate Blue/Green Deployments.  This would create the necessary CodeDeploy components, such as "Application" and "Deployment Groups", automatically after completing a particular ECS Service's setup.
    - Rerouting production traffic is done by invoking AWS API from the CI / CD pipeline.
<br />

## Steps to build the ECS cluster

### Set up the network that the cluster will use
NOTE: The network mode chosen for the ECS Cluster setup is `awsvpc` and by default, tasks (containers) will NOT have outbound internet access. Some of ActivityRight's backend API services require internet access (e.g. connecting to 3rd party APIs) therefore, the following VPC components need to be set up to allow for this: NAT Gateway, Public and Private Subnets, and a Route Table pointing to the NAT Gateway.

- Login to AWS Console.
- Under **Networking & Content Delivery**, select **VPC.**
- On the left nav menu, click **Subnets** then **Create subnet.**
  - Enter the following info for the "public subnet"
    - VPC ID = `activityright-vpc`
    - Subnet name = `activityright-vpc-ecs-pub-subnet1`
    - IPv4 CIDR block = `172.33.3.0/24`
  - Click **Add new subnet.**
  - Enter the following info for the "private subnet"
    - Subnet name = `activityright-vpc-ecs-private-subnet1`
    - IPv4 CIDR block = `172.33.4.0/24`
  - Click **Create subnet.**
  - Repeat the steps above to create two more "private subnets" using the following IPv4 CIDR blocks consecutively: `172.33.5.0/24` and `172.33.6.0/24`
  - NOTE:
    - Subnets are "public" when associated with a route table that routes to an AWS **Internet Gateway**.
    - By default, the subnets that will be created above are "public" because when ActivityRight's VPC was originally created, a route table that routes to an AWS **Internet Gateway** was set as the main route table. Thus, any new subnets created will be assigned to this route table automatically and must be adjusted (see below) to become "private".
- On the left nav menu, click **NAT Gateways** then **Create NAT gateway.**
  - Enter the following info:
    - Name = `devactivityright-nat-gateway`
    - Subnet = `activityright-vpc-ecs-pub-subnet1`
    - Connectivity type = **Public**
    - Elastic IP = <select an available EIP>
  - Click **Create NAT gateway.**
    - NOTE: This may take some time to get activated.
- On the left nav menu, click **Route Tables** then **Create route table.**
  - Enter the following info
    - Name = `activityright-vpc-ecs-nat-route-tbl`
    - VPC = `activityright-vpc`
  - Click **Create route table.**
  - While on the **Routes** page, click the **Edit routes.**
  - Click **Add route** then enter the following
    - Under **Destination**, enter: `0.0.0.0/0`
    - Under **Target,** select **NAT Gateway** then the name of the NAT gateway created above.
  - Click **Save changes.**
- On the left nav menu, click **Subnets**
  - Select `activityright-vpc-ecs-private-subnet1`
  - Click the **Route table** tab then **Edit route table association.**
  - For **Route table ID**, select the route table created above.
  - Click **Save.**
  - Repeat the steps above for the other two subnets that are designated to be "private".
<br />

### Set up Amazon Target Groups
NOTE: This POC uses the Blue/Green Deployment strategy. As a requirement, two target groups for each ECS Service must be created with their names suffixed with `-target1` and `-target2`

- Login to AWS Console.
- Under Compute, select EC2.
- On the left nav menu, select **Target Groups** under **Load Balancing.**
- Select **Create target group.**
  - Set the following
    - Target type = **IP addresses**
    - Target group name = `dev-ar-ecs-frontend-target1`
    - Protocol/Port = HTTPS/443
    - VPC = `activityright-vpc`
    - Under **Advanced health check settings**, set Interval to `120` seconds.
    - Click **Next.**
    - Skip registering any targets as it will be handled by Amazon ECS.
  - Click **Create target group.**
- Repeat the steps above to create the target group for `-target2`
- Repeat the steps above to create the two target groups for the other services. In the end, the following target group names will exist
  - `dev-ar-ecs-frontend-target1`
  - `dev-ar-ecs-frontend-target2`
  - `dev-ar-ecs-backend-lara-target1`
  - `dev-ar-ecs-backend-lara-target2`
  - `dev-ar-ecs-backend-node-target1`
  - `dev-ar-ecs-backend-node-target2`
- NOTE: The target group names have 32 alphanumeric character limit.
<br />

### Set up Amazon Application Load Balancer
NOTE: This POC uses the Blue/Green Deployment strategy. As a requirement, an additional listener needs to be created for the "green" environment. In addition to this, another listener will be responsible for forwarding all requests to HTTPS.

- Login to AWS Console.
- Under Compute, select EC2.
- On the left nav menu, select **Load Balancers** under **Load Balancing.**
- Click **Create Load Balancer.**
-  Select **Application Load Balancer.**
  - Set the following
    - Load Balancer name = `ActivityRight-DEV-ALB-ECS`
    - Under **Network Mapping**
      - Set VPC to `activityright-vpc`
      - Select the two Availability Zones shown.
    - Under **Security groups**
      - Deselect the one that's preselected and replace it with `ActivityRight Staging Webservers`
    - Under **Listeners and routing,** create the following rules
      - **HTTP/80**, **Default action** to **Forward to** `dev-ar-ecs-frontend-target1`
      - **HTTPS/443, Default action** to **Forward to** `dev-ar-ecs-frontend-target1`
      - **HTTP/8080**, **Default action** to **Forward to** `dev-ar-ecs-frontend-target2`
      - **HTTPS/8443, Default action** to **Forward to** `dev-ar-ecs-frontend-target2`
      - NOTE: The rules above are TEMPORARY because further listener rules need to be set after the load balancer is created.
    - Under **Secure listening settings**
      - For the Default SSL certificate: select **From ACM** then `*.`[devactivityright.com](http://devactivityright.com)
  - Click **Create Load Balancer.**
- Select the newly created load balancer then **Listeners** tab.
- Edit **Listener ID = HTTP : 80** by clicking **View/edit rules** with the following
  - HTTP 80: default action
    - **IF** Requests otherwise not routed
    - **THEN** Redirect to...
      - `https://#{host}:443/#{path}?#{query}`
      - `301 - Permanently moved`
- Edit **Listener ID = HTTPS : 443** by clicking **View/edit rules** with the following
  - Rule 1:
    - **IF** `Host is api.devactivityright.com` **THEN** Forward to `dev-ar-ecs-backend-lara-target1`
  - Rule 2:
    - **IF** `Path is /api` **THEN** Forward to `dev-ar-ecs-backend-lara-target1`
  - Rule 3:
    - **IF** `Path is /node-api` **THEN** Forward to `dev-ar-ecs-backend-node-target1`
  - HTTPS 443 : default action
    - **IF** Requests otherwise not routed
    - **THEN** Forward to `dev-ar-ecs-frontend-target1`
- Edit **Listener ID = HTTP : 8080** by clicking **View/edit rules** with the following
  - HTTP 8080: default action
    - **IF** Requests otherwise not routed
    - **THEN** Redirect to...
      - `https://#{host}:8443/#{path}?#{query}`
      - `301 - Permanently moved`
- Edit **Listener ID = HTTP : 8443** by clicking **View/edit rules** with the following
  - Rule 1:
    - **IF** `Host is api.devactivityright.com` **THEN** Forward to `dev-ar-ecs-backend-lara-target2`
  - Rule 2:
    - **IF** `Path is /api` **THEN** Forward to `dev-ar-ecs-backend-lara-target2`
  - Rule 3:
    - **IF** `Path is /node-api` **THEN** Forward to `dev-ar-ecs-backend-node-target2`
  - HTTPS 8443 : default action
    - **IF** Requests otherwise not routed
    - **THEN** Forward to `dev-ar-ecs-frontend-target2`
<br />

### Add an IAM Role for Amazon CodeDeploy
NOTE: This POC uses the Blue/Green Deployment strategy via **Amazon CodeDeploy**. An IAM Role needs to be created as it will be used during ECS Service creation later below.

- Login to AWS Console.
- Under **Security, Identity & Compliance**, select **IAM.**
- On the left nav menu, select **Roles** then **Create role.**
- Under the **Use cases for other AWS services,** choose **CodeDeploy** in the dropdown then choose **CodeDeploy - ECS** radio button.
- Click **Next**
- Keep the selected Permission policies as is then click **Next**
- Set the **Role name** to `codedeploy-devactivityright-service-role`
- Click **Create role**
<br />

### Point the app's domain name to the Application Load Balancer
- Login to AWS Console.
- Under **Networking & Content Delivery**, select **Route53.**
- On the left nav menu > Hosted zones, select the app's domain name. In this case, it's `devactivityright.com`
- Click **Create record.**
- Beside the **Value** box, toggle **Alias** to **On** then set the following
  - Select **Alias to Application and Classic Load Balancer.**
  - Select **ca-central-1** region.
  - Select the load balancer that was created above. It should look like `dualstack.<LoadBalancerName>...`
- Click **Create records.**
- Wait for a couple of minutes for it to propagate.
- Repeat the steps above but this time, add a wildcard `*` into the **Record name** text field so that it can support subdomains (e.g. `api.devactivityright.com` )
<br />

### Enable AWSVPC Trunking
- Login to AWS Console.
- Under **Containers**, select **Elastic Container Service.**
- On the left nav menu, select **Account Settings** under **Amazon ECS**
  - Under **AWSVPC Trunking**, check off the box for **AWSVPC Trunking.**
- Click **Save**.
- For troubleshooting (after the ECS Cluster has been fully set up):
  - When container instances do not have ENI trunking, launching many tasks into these hosts would usually fail. For these tasks' ECS Service, under **Events tab**, the errors would look like this: `service _service_name_ was unable to place a task because no container instance met all of its requirements. The closest matching container-instance _container_id_ encountered error "RESOURCE:ENI".`
  - When this occurs
    - Check the steps above to make sure AWSVPC Trunking is enabled.
      - Alternatively, run the following command in the terminal to see if there are any containers that have ENI trunking enabled (which would mean the settings above is correctly set):
```
aws ecs list-attributes --target-type container-instance --attribute-name ecs.awsvpc-trunk-id --cluster your-cluster-name --region your-aws-region
```
        - The result of this command should give a list (array) of `ecs.awsvpc-trunk-id` attributes for each ECS container instance.
    - Try enabling the **AWSVPC Trunking** again using the AWS CLI:
```
aws ecs put-account-setting-default --name awsvpcTrunking --value enabled --region your-aws-region
```
    - Make sure the EC2 Launch Configuration being used by Amazon ECS uses any of the supported Compute types (see the list at https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-instance-eni.html#eni-trunking-supported-instance-types )
    - To find out which EC2 Launch Configuration is being used
      - Login to AWS Console.
      - Under Compute, select EC2.
      - On the left nav menu, select **Auto Scaling Groups** under **Auto Scaling.**
      - Find the Auto Scaling Group being used by Amazon ECS then select it. The group name will have the following format: `EC2ContainerService-your-cluster-name-EcsInstanceAsg-...`
      - Under **Launch Configuration**, copy the name then on the left nav menu, select **Launch Configurations.**
      - Find the Launch Configuration above then check the **Instance type** used.
    - If the EC2 containers instances currently running are using an **Instance type** that doesn't support ENI trunking, terminate them manually and let Auto Scaling instantiate the new instances according to the Launch Configuration above.
<br />

### Create the ECS cluster
NOTE: The steps below were done using the "classic" AWS console experience.

- Login to AWS Console.
- Under **Containers**, select **Elastic Container Service** then **Create Cluster**
  - Set the following
    - Cluster template = **EC2 Linux + Networking**
    - Cluster name = `devactivityright`
    - Instance type = `m5.large`
      - NOTE: This instance type supports ENI trunking
    - Number of instances = 3
      - NOTE: This is a temporary value. With **Capacity Providers**, the number of instances will be driven by the Auto Scaling Group it's associated with.
    - Set **Root EBS Volume Size** to `100GB`
    - Set **Key pair** to `Internal_rightlabs_canada_zone`
    - For VPC, select `activityright-vpc`
    - For subnets, select ALL the subnets whose name starts with `activityright-vpc-ecs-`
    - Set **Auto assign public IP** to **Enabled.**
      - IMPORTANT:
        - If this is NOT enabled, the "container agents" within the EC2 instances that are created will NOT be able to communicate with ECS and therefore, will NOT get registered as container instances.
        - If EC2 instances are not registered as container instances, tasks will get stuck in `PROVISIONING` status
        - It IS EXPECTED that once the cluster is set up, the number of EC2 instances that are created will be shown in the **Registered container instances** field as well as under the **ECS Instances** tab
    - Security Group = ActivityRight Staging WebServers
    - Enable Container Insights = Yes
  - Click **Create**
- NOTE: When an ECS cluster is created, a corresponding AWS Cloudformation stack is also created. The stack will show that a Launch Configuration and Autoscaling Group are also created.
<br />

### Setup an ECS Capacity Provider

- While in the ECS dashboard, select the cluster created above.
- Click the **Capacity Providers** tab.
  - Set the following
    - Capacity provider name = `devactivityright-capacity-provider-1`
    - Auto Scaling group = <the name of the Autoscaling Group created when the cluster was created above>
    - Target capacity = `100%`
    - Managed termination protection = Disabled
      - NOTE: If an EC2 container instance doesn't have any tasks running, it should be scaled back in to save costs.
  - Click **Create.**
- Go back to the cluster details page then select **Update Cluster.**
- Set the **Default capacity provider strategy** to the capacity provider name set above.
- Click **Update.**
- IMPORTANT:
  - Capacity Providers will modify the cluster's Autoscaling Group **Desired capacity** depending on the current task workloads of the cluster.
  - If for whatever reason, there are no tasks running in the cluster, the Autoscaling Group will scale back in and set **Desired capacity** with the **Minimum capacity** value.
  - It's important to appropriately set the **Minimum capacity** to minimize "cold starts" (i.e. set Autoscaling Group Min. capacity > 0).
<br />

## Upload the container images for** `**frontend**` **,** `**backend-laravel**` **and** `**backend-nodejs**` **to Amazon ECR**
NOTE: Setting up an ECS Service requires a Task Definition pointing to a container image from a registry. This step is just for uploading the "initial" container images.

*   Launch a Bash terminal and navigate to this POC's Git project repository.
*   Build the "initial" `frontend` container image then push it to **Amazon ECR** by running the following commands:
    *   `docker build -t _your_ECR_registry_name_/demo-github-aws-ci-cd:frontend-initial -f ci-cd/frontend-release.dockerfile .`
    *   `docker push _your_ECR_registry_name_/demo-github-aws-ci-cd:frontend-initial`
*   Build the "base" and "initial" `backend-laravel` container image then push it to **Amazon ECR.**
    *   NOTE: Installing PHP and dependencies take a really long time so having a "base" image speeds up the build for the "initial" and subsequent "release" images.
    *   Run the following
        *   `docker build -t _your_ECR_registry_name_/demo-github-aws-ci-cd:laravel-base -f ci-cd/laravel-base.dockerfile .`
        *   `docker push _your_ECR_registry_name_/demo-github-aws-ci-cd:laravel-base`
        *   `docker build -t _your_ECR_registry_name_/demo-github-aws-ci-cd:laravel-initial -f ci-cd/laravel-release.dockerfile .`
        *   `docker push _your_ECR_registry_name_/demo-github-aws-ci-cd:laravel-initial`
*   Build the "initial" `backend-nodejs` container image then push it to **Amazon ECR**
    *   `docker build -t _your_ECR_registry_name_/demo-github-aws-ci-cd:node-initial -f ci-cd/node-release.dockerfile .`
    *   `docker push _your_ECR_registry_name_/demo-github-aws-ci-cd:node-initial`

****
**Create the "initial" Task Definitions**

*   Login to AWS Console.
*   Under **Containers**, select **Elastic Container Service.**
*   On the left nav menu, select **Task Definitions** then **Create new Task Definition.**
    *   Set the following
        *   Task definition name = `frontend`
        *   Network mode = awsvpc
    *   Click **Add Container** under **Container definitions.**
        *   Set the following
            *   Container name = `ar-frontend-nginx`
            *   Image = `_your_ECR_registry_name_/demo-github-aws-ci-cd:frontend-initial`
            *   Memory Limit = Hard Limit of 500MB.
            *   Port mappings:
                *   Container port: 443
            *   Under **Advanced container configuration > Storage and Logging**
                *   Enable **Log configuration** and keep the defaults
                *   NOTE: Having this enabled will log container outputs to **AWS Cloudwatch** under **Logs** \> **Log groups** \> `/ecs/_task_Definition_Name_above_`\> **Log streams**
        *   Click **Add**
    *   Click **Create**
*   Repeat the steps above for the other "initial" container images


**Create the ECS Services**

*   Login to AWS Console.
*   Under **Containers**, select **Elastic Container Service.**
*   Select the `devactivityright` cluster created above.
*   Under **Services** tab, click **Create**
    *   Do the following
        *   Underneath **Capacity provider strategy** dropdown, click **Switch to launch type** then click **EC2** as the **Launch type.**
            *   NOTE: This has to be done as AWS has a bug with their UI where **Blue/green deployment** option couldn't be selected when using **Capacity providers.**
        *   Scroll down under **Deployments** section and select **Deployment type** as **Blue/green deployment.**
        *   Scroll back up on the screen and clicked **Switch to capacity provider strategy.**
            *   NOTE: At this point, the **Deployment type** should remain in **Blue/green deployment** and the radio button should still be greyed out.
        *   Set the following fields:
            *   **Task Definition = <**selected one of the names of the task definitions  (e.g. frontend) that were created previously>
            *   **Cluster** = `devactivityright`
            *   **Service name** = <set according to the task definition name but suffixed with `-svc` (e.g. backend-nodejs-svc)>
            *   **Number of tasks** = `1`
            *   Under **Deployments**, set **Service role for CodeDeploy** to the role created above `codedeploy-devactivityright-service-role`
            *   Click **Next step**
        *   Set the following fields
            *   **Cluster VPC** \= `activityright-vpc`
            *   Select ALL the "private subnets" whose names are prefixed with `activityright-vpc-ecs-private-`
            *   **Security Groups** = `ActivityRight Staging Webservers`
            *   Load Balancer type = Application Load Balancer
            *   Load Balancer Name = `ActivityRight-DEV-ALB-ECS`
            *   Under **Container to load balance,** click **Add to load balancer** then set the following:
                *   Production listener port = 443:HTTPS
                *   Test listener port = 8443:HTTPS
            *   Under **Additional configuration**
                *   Select the **Target group 1 name** according to the service's `-target1` target group name created above (e.g. `dev-ar-ecs-frontend-target1` )
                *   Select the **Target group 2 name** according to the service's `-target2`target group name created above (e.g. `dev-ar-ecs-frontend-target2` )
                *   NOTE: If BOTH target group names expected are NOT appearing in the dropdowns, do the following
                    *   Open a new browser tab.
                        *   Go to the Application Load Balancer used for this cluster.
                        *   Make sure the target groups are assigned as listeners to any of the Rules.
                    *   Go back to the original tab.
                    *   Click **Previous** then immediately proceed forward.
        *   Click **Next Step.**
        *   Skip Auto Scaling for now. Click **Next Step.**
        *   Clicked **Create Service.**
            *   NOTE: At this point, a **CodeDeploy application** along with a **Deployment Group** was also created.
        *   Repeat the steps above for the other ECS services.
*   NOTE: The next time the task definition of any of these services gets updated and assigned to them, a CodeDeploy process will get triggered.


**Update Amazon CodeDeploy Deployment Groups' Reroute settings**
NOTE: This POC uses the Blue/Green Deployment strategy. Right after creating the ECS Services above, corresponding **Deployment Groups** were also created in Amazon CodeDeploy. However, the settings being used are the default. These need to be adjusted so that traffic doesn't get rerouted automatically to the replacement tasks upon deployment.

*   Login to AWS Console.
*   Under **Developer Tools**, select **CodeDeploy.**
*   On the left nav menu, select **Applications.**
*   For each of these applications, select the **Deployment Group.**
*   Click **Edit.**
*   Under **Deployment settings**, do the following
    *   Select **Specify when to reroute traffic** and set it to `1 day`
    *   Under **Original revision termination**, set to `5 minutes`
*   Click **Save changes.**
*   NOTE: By doing this, the rerouting of production traffic can be controlled so that additional verification (such as manual UI testing) can be done. Since the max wait time is `1 day` only, failure to reroute within that specified time will trigger a rollback of the deployment. A rollback means that the ECS Service will be restored to the previous Task Definition versions and the "green" tasks will be terminated without the need to switch load balancer production traffic.


**Additional notes**

*   During deployments, the **GitHub Action** used in the workflow requires two types of files: **Task Definition** file and **Appspec** file.
*   For this POC, these files are located under the `ci-cd` directory with the following filename formats:
    *   For task definitions,`ecs-x-task-definition.json`
    *   For Appspec, `codedeploy-x-appspec.json`
    *   _where_ `_x_` _is the name of the software component being deployed._