# AWS

[Course index](../README.md)

Read the concepts first, then follow the lab in order. Use the verification section to check your result and narrow down failures.

## Sessions

| Session | Topic |
| ---: | --- |
| 1 | [Windows EC2 and IIS](#session-1--windows-ec2-and-iis) |
| 2 | [Linux EC2, web hosting and AMIs](#session-2--linux-ec2-web-hosting-and-amis) |
| 3 | [Application Load Balancer](#session-3--application-load-balancer) |
| 4 | [Auto Scaling, launch templates and SNS](#session-4--auto-scaling-launch-templates-and-sns) |
| 5 | [Windows EBS](#session-5--windows-ebs) |
| 6 | [Linux EBS and snapshots](#session-6--linux-ebs-and-snapshots) |
| 7 | [S3 buckets, presigned URLs and websites](#session-7--s3-buckets-presigned-urls-and-websites) |
| 8 | [S3 versioning, replication and lifecycle](#session-8--s3-versioning-replication-and-lifecycle) |
| 9 | [RDS MySQL](#session-9--rds-mysql) |
| 10 | [IAM users, groups, policies and MFA](#session-10--iam-users-groups-policies-and-mfa) |
| 11 | [CloudWatch and CloudTrail](#session-11--cloudwatch-and-cloudtrail) |
| 12 | [VPC, subnets and gateways](#session-12--vpc-subnets-and-gateways) |
| 13 | [VPC peering](#session-13--vpc-peering) |
| 14 | [CIDR, security groups and NACLs](#session-14--cidr-security-groups-and-nacls) |
| 15 | [Route 53 domains and DNS](#session-15--route-53-domains-and-dns) |
| 16 | [CloudFormation and Lightsail](#session-16--cloudformation-and-lightsail) |
| 17 | [DynamoDB and Lambda](#session-17--dynamodb-and-lambda) |
| 18 | [Elastic Beanstalk](#session-18--elastic-beanstalk) |

## Prerequisite · AWS account setup

1. Create or use a sandbox account. Secure the root account with MFA and use a federated or assumed role for daily labs.
2. Pick a Region and configure the AWS CLI with your role. Set and export `AWS_REGION` for the examples and verify identity with `aws sts get-caller-identity`.
3. Create a budget alert before starting. Remove lab resources after verification, including unattached EBS volumes, snapshots and AMIs, public IPv4 allocations, load balancers, NAT gateways, RDS instances, and hosted zones created for practice. For versioned buckets remove lab object versions and delete markers before deleting the bucket.

Console labs use CLI commands for selected operations and verification. Export the actual IDs or names shown in the console before running a command that uses them.

## Session 1 · Windows EC2 and IIS

### Points to remember

- **Regions and compute.** A Region contains Availability Zones. EC2 is virtual compute. IIS serves HTTP on Windows.
- An AZ is a deployment location within a Region. An EC2 instance uses a particular AMI, instance type, subnet and security group. In this lab, the AMI supplies Windows and Server Manager supplies IIS.
- Remote Desktop and HTTP use separate listeners and rules. RDP proves you can administer Windows. IIS must be running and serving files from its web root before the browser test can succeed.

### Lab steps

1. Launch Windows Server with a key pair and public IP in a public subnet.
2. Allow RDP 3389 from your IP and HTTP 80 from your test client.
3. Decrypt the Administrator password in EC2 Connect, log in with RDP, run PowerShell as administrator, and open the public IP from your browser.

### Commands

```powershell
Install-WindowsFeature Web-Server
Set-Content C:\inetpub\wwwroot\index.html '<h1>IIT AWS Lab</h1>'
Invoke-WebRequest -UseBasicParsing http://localhost/index.html
```

### Verify your result

> **Check.** Confirm localhost responds inside Windows, then open `http://PUBLIC_IP/index.html` externally. If local works and external fails, check the public IP, IGW route, security group and Windows firewall.

## Session 2 · Linux EC2, web hosting and AMIs

### Points to remember

- **Instance access and images.** Amazon Linux uses ec2-user and Ubuntu uses ubuntu. Red Hat login depends on the AMI. An AMI is regional and may carry encrypted snapshots.
- An instance type supplies compute and memory. Changing the type of an EBS-backed instance requires stopping it and checking architecture compatibility. A public IPv4 address can change on stop/start unless an Elastic IP is associated.
- An EBS-backed AMI references snapshots and is scoped to its Region. A regional copy creates an independent image and snapshot copies. Cross-account launch permissions and access to encrypted snapshots must both be considered.

### Lab steps

1. Launch Linux with SSH and HTTP limited to your test client.
2. Connect using OpenSSH or convert the PEM to PPK with PuTTYgen for PuTTY.
3. Install Apache and browse the public IP.
4. Stop the EBS-backed instance before changing instance type, then restart.
5. Create an AMI, copy it to a second Region, and grant launch permission only to the intended account.
6. For encrypted images, share an eligible customer-managed KMS key as required.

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

### Verify your result

> **Check.** Launch a test instance from the copied image in the destination Region and check Apache. Verify the shared account can see and launch the intended AMI before removing source lab resources.

## Session 3 · Application Load Balancer

### Points to remember

- **Load balancer types.** ALB routes HTTP/S at layer 7, NLB handles transport traffic, and GWLB integrates virtual appliances. Listeners route requests to target groups.
- A listener accepts connections on a protocol and port. A listener rule selects a target group. The target group defines backend port, protocol and health checks. The ALB can route different paths or hosts to different groups.
- The load balancer security group permits traffic from clients. The web server security group permits HTTP from the load balancer security group. A health check needs a reachable target and a path returning a configured success status.

See the [load-balanced web tier](#load-balanced-web-tier) in Session 4 for the ALB, target group, and EC2 traffic path.

### Lab steps

1. Launch two web servers, create an HTTP target group with path /, and register both.
2. Create an internet-facing ALB in public subnets in two AZs with an HTTP listener.
3. Allow backend HTTP from the ALB security group.
4. Check healthy targets before opening the ALB DNS name.

### Commands

```bash
aws elbv2 describe-target-health --target-group-arn "$TARGET_GROUP_ARN"
curl -fsS "http://$ALB_DNS/"
```

### Verify your result

> **Check.** Check that each target shows `healthy`, then open the ALB DNS name. If both targets return identical pages, add a hostname to each page before testing distribution.

## Session 4 · Auto Scaling, launch templates and SNS

### Points to remember

- **Capacity settings.** The launch template defines instances. Min and max bound capacity. Desired capacity is the target count. Target tracking adjusts capacity around a metric.
- A launch template records the AMI, instance type, security group and user data. Reference a template version when you need repeatable launches. User data prepares every new server to answer the target group health check.
- Desired capacity can move within the min/max bounds. Target tracking tries to keep a metric near a target. Instance warmup gives newly launched capacity time to affect metrics.

### Load-balanced web tier

The ALB forwards client requests to healthy targets. The Auto Scaling group changes capacity and registers instances with the target group. Lifecycle notifications follow a separate path through SNS.

```mermaid
flowchart TD
  Client["Browser"] --> ALB["Application Load Balancer"]
  ALB --> TG["HTTP target group"]
  TG --> A["EC2 web server · AZ A"]
  TG --> B["EC2 web server · AZ B"]
  LT["Launch template"] --> ASG["Auto Scaling group"]
  ASG -->|manages| A
  ASG -->|manages| B
  ASG -.->|launch and terminate notifications| SNS["SNS topic"]
```

### Lab steps

1. Create a template with the Linux web setup as user data.
2. Create an ASG across two AZs, attach the ALB target group, set min 1, desired 2, max 3, and add a CPU target tracking policy.
3. Create an SNS topic, confirm the email subscription, and attach ASG launch and terminate notifications.

### Commands

```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names iit-asg
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN"
```

### Verify your result

> **Check.** Verify the ASG reaches desired capacity, health checks pass and the SNS email subscription is confirmed. Test a notification after a controlled capacity change, then restore the lab capacity.

## Session 5 · Windows EBS

### Points to remember

- **Block storage.** EBS provides persistent block storage. An attachment requires the same AZ. Performance and cost vary by volume type and size.
- EBS volumes are exposed as disks to the guest. Attaching a volume makes its block device available, while bringing it online, partitioning and formatting make it usable by Windows.
- A gp3 volume lets you select capacity, IOPS and throughput. Unattached volumes can continue accruing storage charges. Root-volume deletion behavior depends on the attachment configuration.

### Lab steps

1. Create a blank gp3 volume in the instance AZ and attach it.
2. In Disk Management identify the new disk by size, bring it online, initialize as GPT, and create an NTFS volume.
3. Write a test file to its assigned drive and read it.

### Commands

```powershell
Get-Disk
Get-Volume
# Replace E with the newly assigned drive letter
Set-Content E:\iit-test.txt 'EBS lab'
Get-Content E:\iit-test.txt
```

### Verify your result

> **Check.** After writing the file, refresh Disk Management and match the expected drive letter and size. If the drive is unavailable, confirm the EC2 attachment is `in-use` and the disk is online.

## Session 6 · Linux EBS and snapshots

### Points to remember

- **Snapshot scope.** Snapshot copies cross Regions. Sharing a snapshot grants account access subject to encryption and key permissions.
- Linux device names can differ from the EC2 attachment label, so confirm device size and filesystem before running `mkfs`. For persistent mounts, a filesystem UUID is more stable than an assigned device path.
- EBS snapshots are incremental between snapshots but can restore complete volumes. Before snapshotting, stop writes or unmount the volume to improve filesystem consistency. Restored volumes must be created in the AZ of their target instance.

### Lab steps

1. Attach a new blank same-AZ volume and identify the actual device with lsblk, since Nitro may show an NVMe name.
2. Confirm it is blank before formatting.
3. Mount it, write a test file, quiesce writes, and snapshot.
4. Create a new volume from the snapshot and verify recovery.
5. For another Region copy the snapshot.
6. For another account grant create-volume permission and any required customer-managed key access.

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

### Verify your result

> **Check.** Attach a restored volume to a lab instance, mount it read-only at a separate path, and confirm `test.txt` contains the original data.

## Session 7 · S3 buckets, presigned URLs and websites

### Points to remember

- **Object access.** S3 stores objects by key. Presigned URLs grant temporary access within the signer’s permissions and credential lifetime. S3 website endpoints use HTTP.
- The bucket is the namespace for keys, and a key is the full object name including any slash-separated prefix. The REST object endpoint serves API requests, while the website endpoint serves an index document and website errors.
- A presigned URL has the permissions of the signing identity for the signed action and can expire when its temporary credentials expire. A public S3 website is a separate exercise with bucket policies and public access settings.

### Lab steps

1. Create a uniquely named bucket and upload a test page.
2. Generate a presigned URL while private and open it.
3. For the website exercise use a dedicated bucket with non-sensitive files, enable static website hosting with index.html, and configure the required Block Public Access settings and public s3:GetObject policy for the website objects.
4. Open the website endpoint and clean up afterward.

### Commands

```bash
printf '<h1>IIT S3 Lab</h1>\n' > index.html
aws s3 cp index.html "s3://$BUCKET/index.html"
aws s3 presign "s3://$BUCKET/index.html" --expires-in 300
```

### Verify your result

> **Check.** Open the presigned URL in a private window, then open the configured website endpoint. If the website returns 403, check the bucket policy and effective Block Public Access settings at both account and bucket scope.

## Session 8 · S3 versioning, replication and lifecycle

### Points to remember

- **Version protection.** Versioning keeps object versions and delete markers. CRR is asynchronous and requires versioning on both buckets and replication permissions. Storage classes differ in access and retention costs.
- With versioning enabled, an overwrite creates another version. A normal delete creates a delete marker. Replication rules govern eligible objects and may need additional permissions for KMS-encrypted data. Existing objects can be handled with S3 Batch Replication.
- Standard suits frequent access, IA trades lower storage rates for access charges and minimum durations, and some Glacier classes require restoration before access. Lifecycle transitions need to account for minimum object sizes, retention periods, and transition costs.

### S3 replication and lifecycle

Versioning retains object versions in each bucket. The replication rule copies eligible objects across Regions, while a lifecycle rule manages versions within the bucket where it is configured.

```mermaid
flowchart TD
  Upload["Object upload"] --> Source["Versioned source bucket · Region A"]
  Source -->|replication rule and IAM role| Dest["Versioned destination bucket · Region B"]
  Source -->|source lifecycle rule| Policy["Transition or expire eligible versions"]
```

### Lab steps

1. Enable versioning on two buckets in different Regions.
2. Configure a replication rule and IAM role on the source, then upload a new object and check the destination.
3. Set a lifecycle transition or expiry suited to the lab.
4. Compare Standard, Intelligent-Tiering, IA and Glacier classes before choosing.

### Commands

```bash
aws s3api get-bucket-versioning --bucket "$SOURCE_BUCKET"
aws s3api list-object-versions --bucket "$SOURCE_BUCKET"
aws s3api head-object --bucket "$DEST_BUCKET" --key index.html
```

### Verify your result

> **Check.** Upload after enabling replication, then check source replication status and the destination object. For lifecycle rules, inspect the rule status and filters. Transitions run asynchronously.

## Session 9 · RDS MySQL

### Points to remember

- **Database models.** Relational databases use tables and SQL. DynamoDB is a NoSQL example. RDS manages the database instance and backups.
- A DB subnet group selects subnets for the DB, and security groups permit database clients. A private RDS endpoint should be reached from a network with access to those subnets.
- A table defines columns and constraints. The primary key identifies one record. `INSERT` adds data and `SELECT` verifies it. Use the DNS endpoint for TLS hostname verification and following endpoint changes.

### Private RDS connectivity

The database security group permits TCP 3306 from the EC2 client security group. The DB subnet group covers two AZs. The diagram shows one DB instance, as in a Single-AZ lab.

```mermaid
flowchart TD
  subgraph VPC["Lab VPC"]
    VM["EC2 MySQL client"] -->|TLS via RDS endpoint| SG["DB security group"]
    SG -->|TCP 3306| DB["Private RDS MySQL instance"]
    Scope["DB subnet group"] --- A["Private subnet · AZ A"]
    Scope --- B["Private subnet · AZ B"]
    DB -.->|lab placement| A
  end
```

### Lab steps

1. Create a private MySQL DB in a DB subnet group spanning two AZs.
2. Allow TCP 3306 from the lab client EC2 security group.
3. Connect from that EC2 using a MySQL client, the RDS CA bundle and your DB credentials.
4. Then run the SQL statements in the MySQL prompt.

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

### Verify your result

> **Check.** Check that RDS shows `Available`, the client can connect with verified TLS, and `SELECT` returns the student row. A connection timeout usually leads you to routing or security groups. An access-denied response leads you to MySQL credentials or grants.

## Session 10 · IAM users, groups, policies and MFA

### Points to remember

- **Identity and policies.** Use federated roles and temporary credentials for routine access. IAM policies can be managed or inline. An explicit deny wins.
- An identity-based policy lists allowed or denied actions and resource constraints. A group applies policy to its IAM users. A role gives an assumed identity temporary credentials for a session.
- Root credentials control account-level operations. Use MFA for root and avoid root access keys. Use a privileged sandbox identity only for creating and removing the lab user.

### Lab steps

1. Enable root MFA in account security settings.
2. In a sandbox, create an IAM group and test user, add the user to the group, attach a least-privilege policy, and configure MFA if the user has console access.
3. Test allowed and denied actions.
4. Remove the test user’s credentials, group membership, and group policy before deleting lab identities.

### Commands

```bash
aws sts get-caller-identity
aws iam list-groups-for-user --user-name "$LAB_USER"
aws iam list-mfa-devices --user-name "$LAB_USER"
```

### Verify your result

> **Check.** Run `aws sts get-caller-identity` before testing. With the lab identity, try one action inside the policy scope and one outside it, then check the returned identity and error.

## Session 11 · CloudWatch and CloudTrail

### Points to remember

- **Monitoring and auditing.** CloudWatch tracks metrics, logs and alarms. CloudTrail records API activity. EventBridge handles event rules. S3 request metrics and object-level CloudTrail data events need separate configuration.
- CloudWatch metrics are time series. Dimensions such as an EC2 instance ID distinguish resources. Alarms evaluate periods and thresholds and can notify an SNS topic. EventBridge rules match event payloads and route them to targets.
- CloudTrail records who called an AWS API, its time, Region and request details. Event history covers recent management events, while a trail or event data store can provide broader retention and configured event types.

### Metrics, events, and audit records

The paths answer different lab questions. Use metrics to track resource behavior, event rules to react to state changes, and audit history to identify API activity.

```mermaid
flowchart TD
  EC2["EC2 instance"] -->|CPU metrics| CW["CloudWatch"]
  CW -->|threshold evaluation| Alarm["CloudWatch alarm"]
  EC2 -->|state change| EB["EventBridge rule"]
  EB --> Target["Configured event target"]
  API["AWS API request"] -->|management event| CT["CloudTrail"]
  CT --> History["Event history"]
```

### Which service answers the question?

| Question | Service |
| --- | --- |
| How did CPU utilization change? | CloudWatch metrics |
| Did the metric cross a threshold? | CloudWatch alarm |
| What should run after this state change? | EventBridge rule |
| Who made the AWS API call? | CloudTrail event history |

### Lab steps

1. Inspect EC2 CPUUtilization and S3 bucket storage metrics.
2. Create a CPU alarm and an EventBridge rule for an EC2 state change.
3. Find a recent management API call in CloudTrail event history and identify the actor.

### Commands

```bash
aws cloudwatch describe-alarms
aws events list-rules
aws cloudtrail lookup-events --max-results 5
```

### Verify your result

> **Check.** Compare a timestamped EC2 CPU metric with a CloudTrail start or stop event. Confirm that your EventBridge rule has a target and that your alarm has data for its configured periods.

## Session 12 · VPC, subnets and gateways

### Points to remember

- **Subnet routing.** A public subnet routes internet traffic to an internet gateway. A private subnet can reach the internet through a NAT gateway. A public IPv4 address is needed for direct IPv4 internet access through the IGW.
- Route tables select the most specific matching destination. A subnet uses its explicitly associated table or the VPC main table. The local route covers traffic within the VPC.
- A public NAT gateway accepts connections initiated from private subnets and sends them through an IGW using its Elastic IP. For multi-AZ availability, consider one NAT gateway per AZ with private routes aligned by AZ.

### Public and private subnet routes

The private instance initiates outbound IPv4 traffic through the public NAT gateway. The public instance uses the internet gateway directly when it has a public IPv4 address. Route table associations determine which path applies.

```mermaid
flowchart TD
  subgraph VPC["Lab VPC"]
    Priv["Private EC2 instance"] --> PR["Private route table"]
    PR -->|default route| NAT["NAT gateway · public subnet"]
    Pub["Public EC2 instance"] --> PU["Public route table"]
    NAT --> PU
    PU -->|default route| IGW["Internet gateway"]
  end
  IGW --> Internet["Internet"]
```

### Lab steps

1. Create a VPC and two non-overlapping subnets.
2. Attach an IGW.
3. Associate the public subnet with a route table containing 0.0.0.0/0 to the IGW.
4. Create a public NAT gateway with an Elastic IP in the public subnet, then route the private subnet’s default route to the NAT.
5. Verify outbound access from the private instance using a configured Session Manager connection.

### Commands

```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID"
# Run on the private instance
curl -fsS https://checkip.amazonaws.com
```

### Verify your result

> **Check.** The private instance should report the NAT Elastic IP when calling the test endpoint. If it fails, check the private table, NAT status, public table and outbound access.

## Session 13 · VPC peering

### Points to remember

- **Peering limits.** Peers require non-overlapping CIDRs and routes in both directions. Peering is non-transitive.
- Peering lets supported traffic use private addresses between connected VPCs. An accepted connection alone creates neither the subnet routes nor the security rules needed to pass traffic.
- Both route tables must point their remote CIDR entries at the same peering connection. Network ACLs must allow both directions, and DNS resolution options may be needed if you use names instead of private IPs.

### Routes between peered VPCs

Each participating subnet needs a route for the other VPC’s CIDR. The two directions use the same peering connection, and the workload security rules still apply.

```mermaid
flowchart TD
  subgraph A["VPC A · 10.0.0.0/16"]
    Client["EC2 client"] <--> RA["Subnet route to 10.1.0.0/16"]
  end
  subgraph B["VPC B · 10.1.0.0/16"]
    RB["Subnet route to 10.0.0.0/16"] <--> Web["EC2 web server"]
  end
  RA <--> Peer["VPC peering connection"]
  Peer <--> RB
```

### Lab steps

1. Create and accept a peering connection.
2. Add the peer CIDR route via the peering ID to each participating subnet’s route table.
3. Permit test traffic with security groups and NACLs, then connect to the peer instance’s private IP.

### Commands

```bash
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids "$PEERING_ID"
curl --connect-timeout 5 -fsS "http://$PEER_PRIVATE_IP/"
```

### Verify your result

> **Check.** Test the target’s HTTP endpoint by private IP. If it works locally but times out across VPCs, check both subnet route tables and the target security group.

## Session 14 · CIDR, security groups and NACLs

### Points to remember

- **Traffic filtering.** Security groups are stateful instance-interface controls. NACLs are stateless subnet controls with numbered allow and deny rules. AWS reserves five addresses per IPv4 subnet.
- A `/26` contains 64 addresses. AWS reserves the first four and last IPv4 addresses in normal VPC subnets. This leaves 59 assignable addresses and helps explain why the prefix size matters when planning expansion.
- Security groups evaluate allow rules at attached interfaces. NACLs evaluate numbered allow and deny rules in ascending order at the subnet boundary. The first matching NACL rule wins in each direction.

### Security groups and network ACLs

| Property | Security group | Network ACL |
| --- | --- | --- |
| Scope | Network interface | Subnet |
| Rules | Allow | Numbered allow and deny |
| Return traffic | Stateful tracking | Explicit rule for the return direction |

### Lab steps

1. Split a /24 into four /26 networks.
2. Confirm 64 total and 59 assignable addresses per AWS /26.
3. Permit HTTP from your test source in the security group.
4. If using a custom NACL, allow the request and corresponding ephemeral response traffic, then verify HTTP.

### Commands

```bash
python3 -c 'import ipaddress as i; print(*i.ip_network("10.0.0.0/24").subnets(new_prefix=26), sep="\n")'
aws ec2 describe-network-acls --filters "Name=vpc-id,Values=$VPC_ID"
curl -I "http://$PUBLIC_IP/"
```

### Verify your result

> **Check.** Test the same request before and after changing one rule. For a custom NACL, remember that HTTP replies go to the client’s ephemeral port.

## Session 15 · Route 53 domains and DNS

### Points to remember

- **DNS records.** A records map names to IPv4. Alias records can target an ALB, including at the zone apex. A CNAME targets a DNS name and is used below the apex.
- A registrar controls domain delegation, and a hosted zone serves the DNS records. The records in a hosted zone matter publicly only when the domain delegates to its nameservers.
- Use an A record for a stable EC2 Elastic IP. Use an alias record for an eligible AWS target such as an ALB so DNS follows the managed endpoint. Resolvers can cache results until TTL expiry.

### Lab steps

1. Use an existing domain or optionally purchase one through Route 53 or a registrar.
2. Create a public hosted zone and delegate to its assigned name servers.
3. Create an A record for an EC2 Elastic IP and an A Alias for the ALB.
4. Test name resolution and HTTP.

### Commands

```bash
dig +short NS "$DOMAIN"
dig +short "app.$DOMAIN"
curl -I "http://app.$DOMAIN/"
```

### Verify your result

> **Check.** Use `dig NS` to confirm delegation and `dig` on both application names. If DNS resolves but HTTP fails, test the EC2 or ALB endpoint directly.

## Session 16 · CloudFormation and Lightsail

### Points to remember

- **Infrastructure templates.** CloudFormation provisions stacks from templates. Lightsail bundles simplified compute and networking for smaller workloads.
- A template describes resources, parameters take values at deployment, and outputs expose selected results. CloudFormation events help locate resource creation, update or rollback failures.
- Linux and Windows require compatible AMIs and OS-specific bootstrap syntax. Lightsail provides a simplified instance and firewall experience and uses snapshots for backups.

### Lab steps

1. Author a template with AWS::S3::Bucket and an AWS::EC2::Instance using parameters for a Region-specific AMI, subnet and security group.
2. Deploy it once with Linux settings and a separate stack with Windows settings.
3. Use OS-specific user data for web setup if needed.
4. In Lightsail launch a Linux instance, allow HTTP, install Apache, and open its public IP.

### Commands

```bash
aws cloudformation validate-template --template-body file://lab.yml
aws cloudformation deploy --stack-name iit-lab --template-file lab.yml --parameter-overrides "AmiId=$AMI_ID" "SubnetId=$SUBNET_ID" "SecurityGroupId=$SG_ID"
aws cloudformation describe-stack-events --stack-name iit-lab
```

### Verify your result

> **Check.** Check the stack status and resource events after deployment. For Lightsail, verify the service locally and from the public address after allowing HTTP in the Lightsail firewall.

## Session 17 · DynamoDB and Lambda

### Points to remember

- **Keys and execution roles.** DynamoDB items are addressed by their primary key. Lambda uses an execution role for AWS API access and writes logs to CloudWatch.
- DynamoDB uses the partition key value to locate items. A simple partition-key table can retrieve a known item with `GetItem`. Add a sort key when you need several related records under the same partition key.
- Lambda invokes the configured handler with event data. The execution role authorizes calls the handler makes, independently of the identity that invokes Lambda. Restrict the table access to the action the function needs.

### Lab steps

1. Create table iit-students with string partition key id.
2. Put a test item.
3. Create a Python Lambda with basic logging and dynamodb:GetItem scoped to this table.
4. In the handler read event['id'], call boto3.resource('dynamodb').Table('iit-students').get_item(Key={'id': event['id']}), and return the item.
5. Test with {"id":"1"}.

### Commands

```bash
aws dynamodb put-item --table-name iit-students --item '{"id":{"S":"1"},"name":{"S":"Asha"}}'
aws lambda invoke --function-name iit-read-student --cli-binary-format raw-in-base64-out --payload '{"id":"1"}' result.json
cat result.json
```

### Verify your result

> **Check.** The invoke result should contain the item for `id=1`. Check the response body and CloudWatch logs. A successful invocation call can still return a function error.

## Session 18 · Elastic Beanstalk

### Points to remember

- **Application environments.** Beanstalk manages application versions and the infrastructure behind environments. A CNAME swap moves the environment URLs.
- An application can have multiple versions and environments. An environment includes configuration and running infrastructure. A clone allows you to validate a separate environment before sending traffic to it.
- A CNAME swap switches Beanstalk environment URLs. Test the new version’s health and behavior before the swap, and keep the previous environment available temporarily for rollback.

### Lab steps

1. Create a web server environment using a sample app.
2. Deploy a new application version, clone the environment, and verify the clone’s health and URL.
3. Swap URLs after both are healthy and test the previous production URL.
4. Terminate both lab environments when finished.

### Commands

```bash
aws elasticbeanstalk describe-environments --application-name "$APP_NAME"
aws elasticbeanstalk swap-environment-cnames --source-environment-name "$OLD_ENV" --destination-environment-name "$NEW_ENV"
curl -fsS "http://$ENV_CNAME/"
```

### Verify your result

> **Check.** After the swap, request the original application URL and confirm the expected version. Use health checks and logs to diagnose 5xx errors while DNS caches refresh.
