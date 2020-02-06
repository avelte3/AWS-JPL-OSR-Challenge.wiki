# Account Setup
### 1. Create development environment in AWS Robomaker:
1. Go to [RoboMaker console](https://us-east-2.console.aws.amazon.com/robomaker/)
2. Click on Development Environments in left menu
3. Name it
4. ROS Melodic
5. Instance: t2.micro for free tier usage (may want a larger one later?)
6. VPC: defualt
7. Subnet: choose any

### Create a new role for AWS
1. Go to [IAM console](https://console.aws.amazon.com/iam/home?region=us-east-2#/home)
2. Click on Roles
3. Create new role
4. Selectt Robomaker service and simulation use case, click next
5. Add the following policies (these may be overkill, I don't know what I am doing):
* AmazonEC2ContainerRegistryFullAccess
* AmazonS3FullAccess
* AWSRoboMakerFullAccess
* AmazonAPIGatewayPushToCloudWatchLogs
* AWSCloud9Administrator
6. Skip tags, then give the role a name, and create role
7. Click on the newly created role, save the tab to copy Role ARN later

### Create an S3 Bucket 
1. Open [Amazon S3 console](https://s3.console.aws.amazon.com/s3/home?region=us-east-2)
2. Create Bucket
3. Name it a unique name
4. Select the same region as robomaker is in (US East (Ohio)) for me.
5. Keep all default settings and click through the end
6. Make note of bucket name to use later

### Setup development Environment
1. Open the Robomaker environment made before
2. Delete all files `rm -rf *` then `rm -rf .c9`
3. Verify it is empty with `ls -a` Should just show dots
4. Clone repo into home with `git clone https://github.com/christopheraburns/AWS-JPL-OSR-Challenge .` (NOTE: the dot at the end)
5. Fill in robomaker settings.json with note from next section

### RoboMakerSettings.json
* Replace [YOUR_IAM_ROLE] in lines 29, 71, 113, 165, 217
    - with Role ARN from new role made previously
* Replace [YOUR_S3_BUCKET] in lines 37, 44, 79, 86, 131, 137, 183, 189, 235, 241
    - with bucket name from new bucket made previously
* Replace burnsca...  in lines 30, 72, 114, 166, 218
    - with bucket name from new bucket made previously
* Replace [YOUR_AWS_REGION] in lines 43, 85, 139, 191, 243
    - with us-east-2 (for Ohio)
* Replace [YOUR_SUBNET_A] and [YOUR_SUBNET_B] in lines 117, 118, 169, 170, 221, 222
    - with A = subnet chosen for robomaker (can find by editing development enviroment in robomaker console)
    - B = any other subnet in your VPC (can find by going to AWS [VPC Console](https://us-east-2.console.aws.amazon.com/vpc/home?region=us-east-2#dashboard:) and clicking subnets on left menu)
* Replace [YOUR_SECURITY_GROUP] in lines 121, 173, 225
    - with security group of development environment (found through the edit menu)
* **NOTE: need to add a comma at the end of line 29**

## I have done this and am able to build, but I get an error when trying to run the sim: 
InvalidBundleSimulationApplication : Simulation bundle cannot be extracted (invalid format, bundling error, etc.)  
I have not been able to find any info on this error. Might be a setup problem
 