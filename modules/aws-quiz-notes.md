# AWS Cloud Computing Assessment • Revision notes

[Course index](../README.md) · [AWS session labs](aws.md) · **Instructor** Atul Kamble

**Before you start** — Review all 18 sessions. For each scenario, explain what you expect to happen and which observation would confirm it. The assessment has 60 single-choice questions worth one mark each.

**Lab setup** — Use an authorised account. When creating an account, verify the email and contact details, complete billing verification and secure the root account with MFA. Use a separate role for routine access. Set a budget alert and check the Region before launching resources. Alerts do not cap spending. Replace sample names and addresses with your lab values.

## 1. Cloud computing and Windows EC2

Cloud computing lets you provision resources on demand and release them when demand falls. A Region is a geographic area containing multiple isolated Availability Zones (AZs). If a server disappears from the console, check the account, Region and filters.

Launch a Windows Server AMI, choose a size, key pair and subnet, and restrict RDP (TCP 3389) to your IP. For a standard password-based Windows launch, decrypt the Administrator password with the private key. Connect with Remote Desktop. In elevated PowerShell run

```powershell
Install-WindowsFeature Web-Server
Get-Service W3SVC
Invoke-WebRequest http://localhost -UseBasicParsing
```

The first command installs IIS. The next two check service state and HTTP response. Put the site in `C:\inetpub\wwwroot`. Test `http://PUBLIC_IP` from an allowed client. If only localhost works, inspect the binding, Windows firewall, security group, public address and route.

## 2. Linux EC2 and reusable images

Use SSH (TCP 22). PuTTY uses a PPK private key, which PuTTYgen can import from PEM. The default user depends on the AMI. For Amazon Linux 2023 try

```bash
chmod 400 lab.pem
ssh -i lab.pem ec2-user@PUBLIC_IP
sudo dnf install -y httpd
sudo systemctl enable --now httpd
echo 'AWS lab' | sudo tee /var/www/html/index.html
curl -I http://localhost
```

On recent RHEL use dnf and httpd. On Ubuntu use the ubuntu user, `sudo apt update && sudo apt install -y apache2` and the apache2 service. Enabling a service configures boot behaviour. Starting it affects the current boot.

For a compatible standalone EBS-backed instance, stop, change type and start to resize. An automatically assigned public IPv4 address can change. Create an Amazon Machine Image (AMI) to repeat the setup. Remove secrets first. Copy the AMI for another Region. Grant launch permission to a specific account for sharing and check customer-managed KMS key access for encrypted images.

## 3. Load balancing

An Application Load Balancer (ALB) routes HTTP and HTTPS by host or path. A Network Load Balancer handles transport traffic such as TCP and UDP. A Gateway Load Balancer distributes traffic through virtual appliances.

```mermaid
flowchart TD
  A[Client] --> B[ALB listener]
  B -->|/orders/*| C[Orders target group]
  B -->|Default| D[Web target group]
  C --> E[Healthy orders servers]
  D --> F[Healthy web servers]
```

Choose subnets in two AZs, register servers, configure a listener and test the ALB DNS name. Allow the application port from the ALB security group. If checks return 404, test the exact health path and expected status code. For timeouts inspect the port, listener on the server and network rules.

## 4. Auto Scaling and SNS

A launch template specifies the AMI, instance type and other launch settings. An Auto Scaling group maintains desired capacity within minimum and maximum bounds. With unit weights, minimum 2, desired 4 and maximum 6, a request for three more can add at most two.

Target tracking adjusts capacity toward a metric target. Scheduled scaling suits predictable peaks. Scale out adds servers. Scale in removes them. Configure group notifications to an SNS topic, add an email subscription and confirm it from the inbox. Check scaling activity before diagnosing missing mail.

## 5. EBS on Windows

EBS provides persistent block storage in one AZ. Choose capacity and performance, create a volume in the instance AZ and attach it. Open `diskmgmt.msc`. For a **new blank disk only**, bring it online, initialise it, create a simple volume, format as NTFS and assign a letter. Verify with `Get-Volume`.

Data survives stop/start. Termination depends on DeleteOnTermination. Detached volumes can still incur costs. Use snapshots to recover in another AZ.

## 6. Linux disks and snapshots

```bash
lsblk -f
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
findmnt /data
df -h /data
```

Identify the actual device or partition first. This example assumes it already has a filesystem. Formatting destroys existing data. For a confirmed empty disk only, create a filesystem before mounting. Use its UUID for persistent mounts in `/etc/fstab`.

Quiesce writes for application consistency, take a snapshot, create a replacement volume in the target AZ and verify files. Snapshots are incremental after the initial backup. Copy across Regions or grant a specific account snapshot permissions. Sharing encrypted snapshots requires a shareable customer-managed key and appropriate key permissions.

## 7. S3 objects and static sites

A bucket holds objects identified by keys. In the following lab the first command uploads a page and the second grants temporary download access for up to 15 minutes (900 seconds).

```bash
aws s3 cp index.html s3://YOUR-BUCKET/index.html
aws s3 presign s3://YOUR-BUCKET/index.html --expires-in 900
```

Treat the URL as a secret. Access can end earlier if signing credentials expire. S3 website endpoints serve static content over HTTP. Configure the exact index filename. A public website endpoint needs anonymous read access to intended files. Keep private material separate. For HTTPS with a private bucket use CloudFront with an S3 REST origin and origin access control.

## 8. S3 protection and cost

Versioning preserves earlier values under the same key. Copy an older version to the same key to make it current. A normal delete in a versioned bucket usually adds a delete marker. Cross-Region Replication needs versioning on both buckets, a rule and an authorised role. Plan Batch Replication for existing objects.

| Access pattern | Candidate | Check first |
| --- | --- | --- |
| Frequent reads | Standard | Storage volume |
| Infrequent, immediate reads | Standard-IA | Retrieval charges |
| Re-creatable data in one AZ | One Zone-IA | Loss of the AZ |
| Long retention with hours to restore | Glacier Deep Archive | Restore delay and minimum duration |

Change an individual object's class by copying it with the new class. Use lifecycle rules for age-based transitions and expiration. Configure noncurrent versions separately. Estimate savings as GB × monthly rate difference minus transition and retrieval costs.

## 9. RDS and MySQL

Relational databases organise rows in tables with defined columns and keys. RDS manages infrastructure for engines such as MySQL. Create a private DB instance, allow TCP 3306 from the application security group and connect from an authorised host with `mysql -h DB_ENDPOINT -P 3306 -u student -p`. Enter the password at the prompt. In a selected lab database run

```sql
CREATE TABLE students (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO students (id, name) VALUES (12, 'Mira');
SELECT name FROM students WHERE id = 12;
```

Expect one row containing Mira. A duplicate primary key fails. A timeout suggests a connectivity issue. Access denied suggests credentials or grants.

## 10. IAM and MFA

| Term | Purpose |
| --- | --- |
| User | Identity for a specific account principal |
| Group | Common permissions for IAM users |
| Role | Assumed identity with temporary credentials |
| Policy | Rules specifying actions, resources and conditions |

Prefer short-lived access. For a user lab, create a group, attach a least-privilege managed policy, add users and enrol MFA. Managed policies are reusable. Inline policies belong to one identity. An applicable explicit deny overrides an allow. Remove access keys, memberships and other dependencies when retiring lab users. Remove group members and policies before deleting the group.

## 11. Monitoring and auditing

CloudWatch metrics describe behaviour. Graph EC2 CPUUtilization or daily S3 BucketSizeBytes. A metric alarm evaluates periods against a threshold and can notify SNS. CloudTrail records API activity, including who stopped an instance and when. Object-level events such as GetObject require data event logging. EventBridge rules match events such as an EC2 state change and route them to a target.

## 12. VPC routing

Create a VPC, allocate non-overlapping subnets, attach an internet gateway (IGW) and explicitly associate route tables. A subnet without an explicit association uses the main table.

```mermaid
flowchart TD
  A[Private EC2] -->|Default route| B[Public NAT gateway with Elastic IP]
  B --> C[Internet gateway]
  D[Public EC2 with public IPv4] -->|Default route| C
  C --> E[Internet]
```

For IPv4, use `0.0.0.0/0` to the IGW in the public table and to the public NAT gateway in the private table. The NAT gateway belongs in the public subnet. It permits outbound connections and their replies. Keep the local route for internal traffic.

## 13. VPC peering

Choose disjoint CIDRs, request peering and accept it. For A (10.10.0.0/16) and B (10.20.0.0/16), route B's range through the peering connection in A and A's range through it in B. Permit the application traffic and test its private address with `curl -I http://10.20.1.10`. Check both route tables and both subnet ACLs if it times out. A–B and B–C peerings do not connect A to C.

## 14. CIDR and packet filtering

IPv4 total addresses = 2^(32 − prefix). In a standard AWS subnet subtract five reserved addresses. A /27 has 32 total and 27 assignable. A /24 splits into 2^(27 − 24) = 8 such blocks. Their last octets start at 0, 32, 64 and so on.

| Feature | Security group | Network ACL |
| --- | --- | --- |
| Scope | Network interface | Subnet |
| Rules | Allow only | Allow and deny, lowest number first |
| Replies | Stateful, automatically allowed | Stateless, permit both directions |

For incoming HTTPS, the client sends to server port 443. Replies go to the client's ephemeral port. A custom ACL must allow that outbound destination range.

## 15. Route 53 and domains

Register a domain with Route 53 or another registrar. Create a public hosted zone and delegate using its assigned name servers at the registrar. A records map to IPv4, AAAA to IPv6, MX to mail servers and CNAME to another name below the zone apex. Use an A record for an EC2 Elastic IP or a Route 53 A alias to an IPv4 ALB at the apex. Check `dig NS example.com` then `dig +short example.com`. Allow for cached answers until TTL expiry.

## 16. CloudFormation and Lightsail

A template declares infrastructure. A stack manages the deployed resources together. Save this minimal template as `lab.yaml`.

```yaml
Resources:
  LabBucket:
    Type: AWS::S3::Bucket
```

Run `aws cloudformation validate-template --template-body file://lab.yaml` to check the template before deployment. Validation alone creates no bucket. For Windows or Linux use AWS::EC2::Instance with a matching regional ImageId, instance type and network configuration. Inspect stack events for failures. Lightsail bundles a virtual server plan with optional website blueprints. Select a blueprint, configure the web ports and test the site using its public address.

## 17. DynamoDB and Lambda

DynamoDB is a managed NoSQL database. A simple key uses a partition key. A composite key uniquely identifies an item by partition and sort key together. For a table named Scores with string keys student and course, try

```bash
aws dynamodb put-item --table-name Scores --item '{"student":{"S":"S12"},"course":{"S":"AWS"},"marks":{"N":"48"}}'
```

PutItem can replace the item at that key. Use a condition to prevent overwrites. GetItem reads a specific key. Query uses a partition key value. Scan examines the table or index.

Create a Python Lambda function, set the handler to `lambda_function.lambda_handler` for a file named lambda_function.py and test with `{"marks":48}`.

```python
def lambda_handler(event, context):
    return round(event["marks"] * 100 / 60, 1)
```

Expect 80.0. The execution role grants runtime permissions. If the function later reads Scores, grant only the required table actions. Check CloudWatch Logs for runtime errors.

## 18. Elastic Beanstalk

An application groups versions and environments. A version identifies a code bundle. An environment runs a version on provisioned resources. Deploy a supported bundle, check health and open its URL. Clone the environment for a separate test deployment. Verify database settings and external dependencies independently. Deploy the candidate version there, test it and swap environment URLs for a blue/green release. Keep the prior environment healthy during DNS propagation and rollback checks.

## Quick revision and practice

| Symptom | First checks |
| --- | --- |
| Website fails remotely | Local HTTP response → listener → firewall → route and public IP |
| ALB target unhealthy | Health path → status code → target port → source security group |
| Missing disk | AZ → attachment → device → filesystem → mount |
| AWS action denied | `aws sts get-caller-identity` → policy → resource and key permissions |
| Private server cannot update | DNS → private default route → NAT state → public route |

1. Draw the path from a browser to two web servers behind an ALB. Which security group should each server trust?
2. Split a /24 into four equal subnets. Calculate assignable addresses per subnet and explain the difference from total addresses.
3. Upload two versions of a small file. Recover the first and compare the contents without deleting either version.
4. A server stopped during a CPU spike. Which two sources would you correlate and what timestamps would you compare?
5. Explain why a successful Beanstalk deployment may still require a database rollback plan.

**Finish the lab** — Remove only your lab resources. Check Auto Scaling groups, load balancers, NAT gateways, public IPs, databases, snapshots, object versions and cloned environments for ongoing charges.
