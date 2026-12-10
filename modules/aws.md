# AWS

[Course index](../README.md)

## Prerequisite · AWS account setup

1. Create or use a sandbox account. Secure the root account with MFA and use a federated or assumed role for daily labs.
2. Pick a Region and configure the AWS CLI with your role. Set and export `AWS_REGION` for the examples and verify identity with `aws sts get-caller-identity`.
3. Create a budget alert before starting. Remove lab resources after verification, including unattached EBS volumes, snapshots and AMIs, public IPv4 allocations, load balancers, NAT gateways, RDS instances, and hosted zones created for practice. For versioned buckets remove lab object versions and delete markers before deleting the bucket.

Console labs use CLI commands for selected operations and verification. Export the actual IDs or names shown in the console before running a command that uses them.

## Session 1 · Windows EC2 and IIS

### Points to remember

A Region contains Availability Zones. EC2 is virtual compute. IIS serves HTTP on Windows.

### Lab steps

Launch Windows Server with a key pair and public IP in a public subnet. Allow RDP 3389 from your IP and HTTP 80 from your test client. Decrypt the Administrator password in EC2 Connect, log in with RDP, run PowerShell as administrator, and open the public IP from your browser.

### Commands

```powershell
Install-WindowsFeature Web-Server
Set-Content C:\inetpub\wwwroot\index.html '<h1>IIT AWS Lab</h1>'
Invoke-WebRequest http://localhost/index.html
```

## Session 2 · Linux EC2, web hosting and AMIs

### Points to remember

Amazon Linux uses ec2-user and Ubuntu uses ubuntu. Red Hat login depends on the AMI. An AMI is regional and may carry encrypted snapshots.

### Lab steps

Launch Linux with SSH and HTTP limited to your test client. Connect using OpenSSH or convert the PEM to PPK with PuTTYgen for PuTTY. Install Apache and browse the public IP. Stop the EBS-backed instance before changing instance type, then restart. Create an AMI, copy it to a second Region, and grant launch permission only to the intended account. For encrypted images, share an eligible customer-managed KMS key as required.

### Commands

```bash
# Amazon Linux 2023 or RHEL
sudo dnf install -y httpd
sudo systemctl enable --now httpd
# Ubuntu alternative
# sudo apt update && sudo apt install -y apache2
# sudo systemctl enable --now apache2
printf '<h1>IIT Linux Web Lab</h1>\n' | sudo tee /var/www/html/index.html
curl -fsS http://localhost/index.html
```

## Session 3 · Application Load Balancer

### Points to remember

ALB routes HTTP/S at layer 7, NLB handles transport traffic, and GWLB integrates virtual appliances. Listeners route requests to target groups.

### Lab steps

Launch two web servers, create an HTTP target group with path /, and register both. Create an internet-facing ALB in public subnets in two AZs with an HTTP listener. Allow backend HTTP from the ALB security group. Check healthy targets before opening the ALB DNS name.

### Commands

```bash
aws elbv2 describe-target-health --target-group-arn "$TARGET_GROUP_ARN"
curl -fsS "http://$ALB_DNS/"
```

## Session 4 · Auto Scaling, launch templates and SNS

### Points to remember

The launch template defines instances. Min and max bound capacity. Desired capacity is the target count. Target tracking adjusts capacity around a metric.

### Lab steps

Create a template with the Linux web setup as user data. Create an ASG across two AZs, attach the ALB target group, set min 1, desired 2, max 3, and add a CPU target tracking policy. Create an SNS topic, confirm the email subscription, and attach ASG launch and terminate notifications.

### Commands

```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names iit-asg
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN"
```

## Session 5 · Windows EBS

### Points to remember

EBS provides persistent block storage. An attachment requires the same AZ. Performance and cost vary by volume type and size.

### Lab steps

Create a blank gp3 volume in the instance AZ and attach it. In Disk Management identify the new disk by size, bring it online, initialize as GPT, and create an NTFS volume. Write a test file to its assigned drive and read it.

### Commands

```powershell
Get-Disk
Get-Volume
# Replace E with the newly assigned drive letter
Set-Content E:\iit-test.txt 'EBS lab'
Get-Content E:\iit-test.txt
```

## Session 6 · Linux EBS and snapshots

### Points to remember

Snapshot copies cross Regions. Sharing a snapshot grants account access subject to encryption and key permissions.

### Lab steps

Attach a new blank same-AZ volume and identify the actual device with lsblk, since Nitro may show an NVMe name. Confirm it is blank before formatting. Mount it, write a test file, quiesce writes, and snapshot. Create a new volume from the snapshot and verify recovery. For another Region copy the snapshot. For another account grant create-volume permission and any required customer-managed key access.

### Commands

```bash
lsblk -f
read -r -p 'Confirmed blank device path: ' DEVICE
sudo mkfs.ext4 "$DEVICE"
sudo mkdir -p /mnt/iit-data
sudo mount "$DEVICE" /mnt/iit-data
printf 'snapshot lab\n' | sudo tee /mnt/iit-data/test.txt
sync
sudo umount /mnt/iit-data
aws ec2 create-snapshot --volume-id "$VOLUME_ID" --description 'IIT EBS lab'
```

## Session 7 · S3 buckets, presigned URLs and websites

### Points to remember

S3 stores objects by key. Presigned URLs grant temporary access within the signer’s permissions and credential lifetime. S3 website endpoints use HTTP.

### Lab steps

Create a uniquely named bucket and upload a test page. Generate a presigned URL while private and open it. For the website exercise use a dedicated bucket with non-sensitive files, enable static website hosting with index.html, and configure the required Block Public Access settings and public s3:GetObject policy for the website objects. Open the website endpoint and clean up afterward.

### Commands

```bash
printf '<h1>IIT S3 Lab</h1>\n' > index.html
aws s3 cp index.html "s3://$BUCKET/index.html"
aws s3 presign "s3://$BUCKET/index.html" --expires-in 300
```

## Session 8 · S3 versioning, replication and lifecycle

### Points to remember

Versioning keeps object versions and delete markers. CRR is asynchronous and requires versioning on both buckets and replication permissions. Storage classes differ in access and retention costs.

### Lab steps

Enable versioning on two buckets in different Regions. Configure a replication rule and IAM role on the source, then upload a new object and check the destination. Set a lifecycle transition or expiry suited to the lab. Compare Standard, Intelligent-Tiering, IA and Glacier classes before choosing.

### Commands

```bash
aws s3api get-bucket-versioning --bucket "$SOURCE_BUCKET"
aws s3api list-object-versions --bucket "$SOURCE_BUCKET"
aws s3api head-object --bucket "$DEST_BUCKET" --key index.html
```

## Session 9 · RDS MySQL

### Points to remember

Relational databases use tables and SQL. DynamoDB is a NoSQL example. RDS manages the database instance and backups.

### Lab steps

Create a private MySQL DB in a DB subnet group spanning two AZs. Allow TCP 3306 from the lab client EC2 security group. Connect from that EC2 using a MySQL client, the RDS CA bundle and your DB credentials. Then run the SQL statements in the MySQL prompt.

### Commands

```bash
mysql -h "$RDS_ENDPOINT" -u "$DB_USER" -p --ssl-mode=VERIFY_IDENTITY --ssl-ca=global-bundle.pem
# At the MySQL prompt
# CREATE DATABASE iit;
# USE iit;
# CREATE TABLE students (id INT PRIMARY KEY, name VARCHAR(100));
# INSERT INTO students VALUES (1, 'Asha');
# SELECT * FROM students;
```

## Session 10 · IAM users, groups, policies and MFA

### Points to remember

Use federated roles and temporary credentials for routine access. IAM policies can be managed or inline. An explicit deny wins.

### Lab steps

Enable root MFA in account security settings. In a sandbox, create an IAM group and test user, add the user to the group, attach a least-privilege policy, and configure MFA if the user has console access. Test allowed and denied actions. Remove the test user’s credentials, group membership, and group policy before deleting lab identities.

### Commands

```bash
aws sts get-caller-identity
aws iam list-groups-for-user --user-name "$LAB_USER"
aws iam list-mfa-devices --user-name "$LAB_USER"
```

## Session 11 · CloudWatch and CloudTrail

### Points to remember

CloudWatch tracks metrics, logs and alarms. CloudTrail records API activity. EventBridge handles event rules. S3 request metrics and object-level CloudTrail data events need separate configuration.

### Lab steps

Inspect EC2 CPUUtilization and S3 bucket storage metrics. Create a CPU alarm and an EventBridge rule for an EC2 state change. Find a recent management API call in CloudTrail event history and identify the actor.

### Commands

```bash
aws cloudwatch describe-alarms
aws events list-rules
aws cloudtrail lookup-events --max-results 5
```

## Session 12 · VPC, subnets and gateways

### Points to remember

A public subnet routes internet traffic to an internet gateway. A private subnet can reach the internet through a NAT gateway. A public IPv4 address is needed for direct IPv4 internet access through the IGW.

### Lab steps

Create a VPC and two non-overlapping subnets. Attach an IGW. Associate the public subnet with a route table containing 0.0.0.0/0 to the IGW. Create a public NAT gateway with an Elastic IP in the public subnet, then route the private subnet’s default route to the NAT. Verify outbound access from the private instance using a configured Session Manager connection.

### Commands

```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID"
# Run on the private instance
curl -fsS https://checkip.amazonaws.com
```

## Session 13 · VPC peering

### Points to remember

Peers require non-overlapping CIDRs and routes in both directions. Peering is non-transitive.

### Lab steps

Create and accept a peering connection. Add the peer CIDR route via the peering ID to each participating subnet’s route table. Permit test traffic with security groups and NACLs, then connect to the peer instance’s private IP.

### Commands

```bash
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids "$PEERING_ID"
curl --connect-timeout 5 -fsS "http://$PEER_PRIVATE_IP/"
```

## Session 14 · CIDR, security groups and NACLs

### Points to remember

Security groups are stateful instance-interface controls. NACLs are stateless subnet controls with numbered allow and deny rules. AWS reserves five addresses per IPv4 subnet.

### Lab steps

Split a /24 into four /26 networks. Confirm 64 total and 59 assignable addresses per AWS /26. Permit HTTP from your test source in the security group. If using a custom NACL, allow the request and corresponding ephemeral response traffic, then verify HTTP.

### Commands

```bash
python3 -c 'import ipaddress as i; print(*i.ip_network("10.0.0.0/24").subnets(new_prefix=26), sep="\n")'
aws ec2 describe-network-acls --filters "Name=vpc-id,Values=$VPC_ID"
curl -I "http://$PUBLIC_IP/"
```

## Session 15 · Route 53 domains and DNS

### Points to remember

A records map names to IPv4. Alias records can target an ALB, including at the zone apex. A CNAME targets a DNS name and is used below the apex.

### Lab steps

Use an existing domain or optionally purchase one through Route 53 or a registrar. Create a public hosted zone and delegate to its assigned name servers. Create an A record for an EC2 Elastic IP and an A Alias for the ALB. Test name resolution and HTTP.

### Commands

```bash
dig +short NS "$DOMAIN"
dig +short "app.$DOMAIN"
curl -I "http://app.$DOMAIN/"
```

## Session 16 · CloudFormation and Lightsail

### Points to remember

CloudFormation provisions stacks from templates. Lightsail bundles simplified compute and networking for smaller workloads.

### Lab steps

Author a template with AWS::S3::Bucket and an AWS::EC2::Instance using parameters for a Region-specific AMI, subnet and security group. Deploy it once with Linux settings and a separate stack with Windows settings. Use OS-specific user data for web setup if needed. In Lightsail launch a Linux instance, allow HTTP, install Apache, and open its public IP.

### Commands

```bash
aws cloudformation validate-template --template-body file://lab.yml
aws cloudformation deploy --stack-name iit-lab --template-file lab.yml --parameter-overrides "AmiId=$AMI_ID" "SubnetId=$SUBNET_ID" "SecurityGroupId=$SG_ID"
aws cloudformation describe-stack-events --stack-name iit-lab
```

## Session 17 · DynamoDB and Lambda

### Points to remember

DynamoDB items are addressed by their primary key. Lambda uses an execution role for AWS API access and writes logs to CloudWatch.

### Lab steps

Create table iit-students with string partition key id. Put a test item. Create a Python Lambda with basic logging and dynamodb:GetItem scoped to this table. In the handler read event['id'], call boto3.resource('dynamodb').Table('iit-students').get_item(Key={'id': event['id']}), and return the item. Test with {"id":"1"}.

### Commands

```bash
aws dynamodb put-item --table-name iit-students --item '{"id":{"S":"1"},"name":{"S":"Asha"}}'
aws lambda invoke --function-name iit-read-student --cli-binary-format raw-in-base64-out --payload '{"id":"1"}' result.json
cat result.json
```

## Session 18 · Elastic Beanstalk

### Points to remember

Beanstalk manages application versions and the infrastructure behind environments. A CNAME swap moves the environment URLs.

### Lab steps

Create a web server environment using a sample app. Deploy a new application version, clone the environment, and verify the clone’s health and URL. Swap URLs after both are healthy and test the previous production URL. Terminate both lab environments when finished.

### Commands

```bash
aws elasticbeanstalk describe-environments --application-name "$APP_NAME"
aws elasticbeanstalk swap-environment-cnames --source-environment-name "$OLD_ENV" --destination-environment-name "$NEW_ENV"
curl -fsS "http://$ENV_CNAME/"
```
