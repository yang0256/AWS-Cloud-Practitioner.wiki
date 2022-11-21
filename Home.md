my study notes on AWS exames

[AWS documents](https://docs.aws.amazon.com/index.html)

The following services can be used. Specific limitations apply as documented.  Services restrictions are subject to change.

AWS [Could9](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html)

Supported Instance types: nano, micro, and small.

AWS CloudFormation

Amazon [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html)

AWS [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)

AWS CloudTrail

Amazon CloudWatch

Amazon DynamoDB

Amazon EC2 Auto Scaling

Supported Instance types: t2.nano, t2.micro, t2.small, t3.nano, t3.micro, and t3.small
Read the Concurrently running instances limits details documented in the EC2 service details below to be aware of further restrictions.
Recommendation: size  to your actual need to avoid using up your cost budget.
AWS Elastic Beanstalk

To create an application: choose Create Application, give it an application name,  choose a platform, then choose Configure more options. Scroll down to the Security panel and choose Edit. For Service role, choose LabRole. If the environment is in the us-east-1 AWS Region, for EC2 key pair, choose vockey. For IAM instance profile, choose LabInstanceProfile. Choose Save, then choose Create app.
Supported Instance types: nano, micro, small, medium, and large. If you attempt to launch a larger instance type, it will be terminated.
Amazon Elastic Compute Cloud (Amazon EC2)

Amazon Machine Images (AMIs) – You can use Amazon provided Linux and Microsoft Windows AMIs
Instances – You can only launch the following instance types: t2.nano, t2.micro, t2.small, t2.medium,t3.nano, t3.micro, t3.small and t3.medium
Amazon Elastic Block Store (Amazon EBS) volumes – You can use volumes in sizes up to 35 GB and of type General Purpose SSD (gp2)
On-Demand Instances only
Maximum of 9 concurrently running EC2 instances, regardless of instance size. If you attempt to launch more, the excess instances will be terminated (and 9 will be left running).
A role named LabRole and an instance profile named LabInstanceProfile have been pre-created for you. You can attach the role (via the instance profile) to an EC2 instance when you want to access an EC2 instance (terminal in the browser) using AWS Systems Manager Session Manager. The role also grants permissions to any applications running on the instance to access many other AWS services from the instance.
Elastic Load Balancing

AWS Identity and Access Management (IAM)

Read-only access.
A role named LabRole has been pre-created for you. This role is designed to be used when you want to attach a role to a resource in an AWS service. It grants many AWS services access to other AWS services and has permissions very similar to the permissions you have as a user in the console.  
You cannot create roles, except that you can create service-linked roles.
AWS Key Management Service (AWS KMS) – You have list access

AWS Lambda

When creating a function, change the default role and use the existing LabRole.
Amazon Relational Database Service (Amazon RDS)

Supported database engines: Amazon Aurora, MySQL, PostgreSQL and MariaDB.
Multi-AZ deployments are not supported (choose Dev/Test or Free tier template if prompted and do not create a standby instance).
Supported instance types: nano, micro, small, and medium (Tip: choose Burstable classes to find these).
Supported storage types: EBS volumes - size up to 100 GB and type General Purpose SSD (gp2). PIOPS storage types are not supported.
On-Demand DB instance class types only.
Enhanced monitoring is not supported (you must uncheck this default setting in the Additional configuration / Monitoring panel).
Amazon Route 53

You cannot register a domain
Amazon Simple Notification Service (Amazon SNS)

Amazon Simple Storage Service (Amazon S3)

You cannot create a vault lock
AWS Systems Manager (SSM)

A role named LabRole and an instance profile named LabInstanceProfile have been pre-created for you. You can attach the role (via the instance profile) to an EC2 instance when you want to access an EC2 instance (terminal in the browser) using AWS Systems Manager Session Manager.
Tagging