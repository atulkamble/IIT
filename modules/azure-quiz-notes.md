# Microsoft Azure Assessment • Revision notes

[Course index](../README.md) · **Instructor** Atul Kamble

**Before you start** — The assessment has 60 single-choice questions worth one mark each. For each example, identify the requirement, choose a service and name a check that would confirm your choice.

## Prerequisite • Set up your lab

Create an Azure account using the portal, complete identity and payment verification as prompted, check free offer limits and enable MFA. Choose the correct directory and subscription. Use Cloud Shell in Bash mode or install Azure CLI locally and run `az login`. VS Code provides an editor, terminal and Git integration. Never commit credentials.

```bash
az account list -o table
az account set --subscription "<subscription-id>"
az account show --query "[name,id,tenantId]" -o json
git status
git add main.bicep
git diff --cached
git commit -m "Define lab infrastructure"
```

The first three commands select and verify the billing context. Git stages files in the index, commits locally and publishes commits with `git push`.

- IP identifies an interface on a network. DNS resolves names. A CIDR suffix counts fixed network bits. Ports identify services such as SSH (TCP 22), HTTPS (typically TCP 443) and RDP (TCP 3389).
- Linux uses `pwd`, `ls -la` and `systemctl status nginx`. In Windows PowerShell try `Get-Location`, `Get-ChildItem` and `Get-Service W3SVC` on an IIS host.
- A VM runs a guest OS. Linux containers on the same Linux host share its kernel and isolate processes. An image packages the application and dependencies.

## 1. Cloud and Azure fundamentals

Rent capacity on demand to avoid buying for peak demand. Elasticity adjusts capacity as demand changes. Public cloud uses provider infrastructure, private cloud serves one organisation and hybrid connects private and public environments.

| Model | Example | Customer manages |
|---|---|---|
| IaaS | Azure VM | Guest OS, patches, app and data |
| PaaS | App Service | App code, settings and data |
| SaaS | Microsoft 365 | Users, access and content |

A region is a geographic deployment area. Availability zones isolate power, cooling and networking within a region. Check residency, latency, SKU availability and the service-level agreement (SLA). At 99.9% availability over 30 days, the arithmetic downtime allowance is 43,200 × 0.001 = **43.2 minutes**. Actual SLA terms define measurement and exclusions.

**Try it** — In the portal open Subscriptions, then compare with `az account show`. Use `az group list -o table` to find resource groups.

## 2. Governance and cost management

```mermaid
flowchart TD
  M["Management group"] --> S["Subscription"]
  S --> R["Resource group"]
  R --> V["Virtual machine"]
  R --> D["Managed disk"]
  M --> P["Policy assignment"]
  P -.-> V
  P -.-> D
```

Group subscriptions for common governance. A subscription establishes a billing and quota boundary. Group resources with a shared lifecycle. **RBAC** grants a principal a role at a scope. **Policy** evaluates resource properties and can audit or deny noncompliant deployments. A Contributor can still be blocked by an allowed-locations policy.

Use names such as `rg-orders-dev-ci` and tags such as `CostCenter=Training`. Resource group tags need explicit propagation. In Cost Analysis group by service and tag. An 80% alert on ₹5,000 fires at ₹4,000 of measured spend. A budget alone does not stop resources. Right-size idle VMs and consider reservations for stable demand.

## 3. Core storage

| Requirement | Choose | Remember |
|---|---|---|
| Images, exports, logs | Blob Storage | Objects live in containers within storage accounts |
| Shared file paths | Azure Files | Mount SMB or supported NFS shares |
| VM OS or data volume | Managed Disk | Block storage attached to a VM |

Hot suits frequent access. Cool suits less frequent online reads. Archive is offline and requires rehydration before reading. Balance capacity, retrieval and early deletion charges. Use lifecycle rules to tier old block blobs or expire disposable logs.

Prefer Entra authorisation. Account keys provide broad access. A shared access signature (SAS) can limit resource, permissions and expiry. For one download, grant short-lived read access to one blob over HTTPS. Keep the URL private.

## 4. Storage protection and delivery

| Redundancy | Where copies go | Failure to consider |
|---|---|---|
| LRS | Synchronously within one physical location | Site loss |
| ZRS | Synchronously across zones in one region | Region loss |
| GRS | LRS locally plus asynchronous replication to another region | Recent writes may lag |

Soft delete retains deleted data for a recovery window. Versioning keeps previous blob states after overwrites. Object replication asynchronously copies eligible block blobs between accounts using rules. Replication alone cannot guarantee recovery from application mistakes.

A private endpoint provides a private IP for a storage subresource. Check private DNS and separately restrict public access. For a static site enable website hosting, set the index document and upload files to `$web`. A CDN caches content near readers. Check origin content and cache expiry if updates appear stale. In Azure Monitor compare transactions, availability, latency and response types. For 403 errors inspect network restrictions, SAS validity and data roles.

## 5. Virtual machines

In **Virtual machines → Create**, choose a group, region, image, size, authentication, disk and subnet. Review cost before creating. The following Bash example creates billable resources in an authorised lab.

```bash
az group create -n rg-azure-lab -l centralindia
az vm create -g rg-azure-lab -n labvm --image Ubuntu2204 \
  --admin-username labuser --generate-ssh-keys --public-ip-address "" --nsg-rule NONE
az vm get-instance-view -g rg-azure-lab -n labvm --query instanceView.statuses -o table
az vm deallocate -g rg-azure-lab -n labvm
```

Use Bastion with network reachability for browser-based SSH/RDP. Deallocation releases compute allocation. Disks can still incur charges. Configure auto-shutdown and clean up lab resources after checking ownership.

- An image provides a deployment baseline. A snapshot captures one disk at a point in time. Compare disk and VM IOPS and throughput limits when storage is slow.
- Availability sets spread VMs across fault and update domains. Zones separate physical sites. VM Scale Sets manage a fleet and can autoscale. Inspect CPU, disk queues and network metrics before resizing.

## 6. Virtual networks

A VNet defines private address space. Subnets divide it. A public IP supports internet addressing, while a private IP requires a reachable private path. For an ordinary Azure IPv4 subnet, subtract five reserved addresses (first four and last). A /27 gives 2^(32−27) − 5 = **27 assignable addresses**.

```bash
az network vnet create -g rg-azure-lab -n vnet-study \
  --address-prefixes 10.42.0.0/16 --subnet-name web --subnet-prefixes 10.42.1.0/24
nslookup app.example.com
```

Replace the example hostname. An NSG filters traffic by address, port, protocol and direction. Lower priority numbers are evaluated first. Stateful rules allow return traffic. ASGs group NIC IP configurations by application role. Allow web-to-database traffic only on the required port. Check effective rules at both subnet and NIC.

## 7. Advanced networking

- Peering privately connects non-overlapping VNets. A–B and B–C do not automatically provide A–C transit. Inspect effective routes and next hops. A user-defined route can send traffic to Azure Firewall for inspection. Verify the return path.
- A service endpoint extends subnet identity to a supported service over the Azure backbone using its public endpoint. Private Link uses a private endpoint IP. If a storage hostname resolves publicly from a private client, check zone links and DNS forwarding.
- Point-to-site VPN connects an individual client. Site-to-site VPN connects networks over an encrypted tunnel. ExpressRoute offers private provider connectivity. Evaluate encryption separately.

## 8. Load balancing and traffic

| Need | Service | Diagnostic |
|---|---|---|
| Regional TCP/UDP distribution | Load Balancer, layer 4 | Probe port and backend membership |
| Regional HTTP path routing and WAF | Application Gateway, layer 7 | Host header, certificate and probe path |
| Global HTTP delivery and regional failover | Front Door | Origin health, priority and caching |
| DNS-based endpoint selection | Traffic Manager | DNS TTL and routing method |

Use priority for standby destinations and weighted routing for proportional traffic where supported. Separate replicas across zones. A failed probe can remove a healthy process from rotation if its health URL requires authentication.

## 9. Microsoft Entra ID

A tenant is a directory of identities. Assign roles to groups to simplify onboarding. Authentication verifies identity. Authorisation determines permitted actions. Reader can inspect resource configuration. Blob reads require suitable data permissions such as Storage Blob Data Reader when using Entra ID.

MFA combines independent factors. Conditional Access evaluates signals such as device compliance before granting access. PIM lets eligible users activate privileged roles temporarily. Apply Zero Trust by verifying explicitly, granting least privilege and planning for compromise. Check sign-in logs for access policy failures and **Access control (IAM)** for scope or role mistakes.

## 10. App Service

An App Service plan supplies compute and determines available features. Scale up for a larger worker and out for more instances. Configure autoscale with thresholds and cooldowns on supported plans. Apps sharing a plan can compete for capacity.

```mermaid
flowchart TD
  G["GitHub push"] --> B["Build and test"]
  B --> S["Deploy to staging slot"]
  S --> H{"Health check passes?"}
  H -->|Yes| P["Swap into production"]
  H -->|No| L["Inspect deployment logs"]
  L --> B
```

Use GitHub Actions or Azure Pipelines. Mark environment-specific settings as slot settings. Validate custom domain DNS and bind a matching TLS certificate. Enable managed identity and grant it the required role on the target service. Monitor HTTP 5xx, response time and deployment logs after a swap.

## 11. Monitoring and observability

Metrics are numerical time series. Logs contain queryable events. Azure Monitor collects signals, Log Analytics workspaces store log data and Application Insights connects requests, dependencies and exceptions. An alert rule evaluates a condition. An action group defines notifications or automation. Pin related charts to a dashboard.

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastSeen=max(TimeGenerated) by Computer
| order by LastSeen asc
```

This KQL query shows the last heartbeat per reporting computer. A VM silent for the full hour will be absent. Compare with inventory, widen the time range and check the agent, data collection rule and workspace. For slow requests, correlate dependency duration with CPU and recent releases.

## 12. Backup and disaster recovery

Azure Backup stores recovery points for restores. Configure a Recovery Services vault, select Azure VMs, set frequency and retention, then test a restore. Azure Site Recovery replicates workloads for failover. Test in an isolated network, verify dependencies and DNS, then plan reprotection and failback.

**RPO** is tolerable data loss in time. **RTO** is tolerable interruption. If the last recoverable write was 09:52, failure occurred at 10:00 and service returned at 10:35, actual loss exposure is 8 minutes and recovery took 35 minutes. Compare each separately with its target.

## 13. Azure SQL

| Platform | Best fit |
|---|---|
| Azure SQL Database | Managed relational application databases |
| SQL Managed Instance | Migrations needing supported instance-level features such as SQL Agent |
| SQL Server on Azure VMs | Guest OS control and custom software |

Use point-in-time restore from automated backups for accidental changes. Active geo-replication provides an asynchronous readable secondary. Restrict connectivity, use Entra authentication and encrypt connections. Transparent data encryption protects data at rest. Compare compute, storage and backup costs. For a slow query inspect Query Store, execution plans, index use and blocking before buying more compute.

## 14. Cosmos DB

Relational databases suit joins and structured relationships. Cosmos DB for NoSQL stores JSON items and supports multi-region distribution. Choose a high-cardinality partition key that spreads traffic and appears in common queries. A popular tenant may cause a hot partition even with many tenant IDs.

Request units (RUs) measure operation cost. Provisioned throughput reserves RU/s. Serverless bills consumed RUs. At 5 RU per read × 80 reads/s, reads alone require **400 RU/s**. For HTTP 429 inspect partition load, query cost and retry guidance.

From strongest to weakest, consistency choices are strong, bounded staleness, session, consistent prefix and eventual. Session supports reading your own writes within a session. Use data-plane roles and private connectivity where appropriate.

## 15. Infrastructure as code

ARM templates describe desired resources in JSON. Bicep compiles to ARM JSON. Parameters let one definition serve multiple environments. Save as `main.bicep`.

```bicep
param location string = resourceGroup().location
resource network 'Microsoft.Network/virtualNetworks@2023-11-01' = {
  name: 'vnet-review'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.55.0.0/16'
      ]
    }
  }
}
```

Run `az deployment group what-if -g rg-azure-lab -f main.bicep` to preview changes. Use `az deployment group create` with the same arguments after review. Terraform uses providers and state. Run `terraform init`, `terraform validate`, `terraform plan` and then approved `terraform apply`. Protect remote state, review deletions in CI and keep secrets out of source control.

## 16. Containers and AKS

Build an image with `docker build -t study:v1 .`, run it with `docker run --name study -d study:v1`, inspect `docker logs study` and stop it with `docker stop study`. Push tagged images to Azure Container Registry (ACR). Grant the cluster pull access.

AKS manages the Kubernetes control plane. Worker nodes run pods. A Deployment reconciles replicas and a Service supplies a stable endpoint. With an authorised lab context and namespace selected, try the following.

```bash
kubectl config current-context
kubectl create deployment demo --image=nginx:alpine
kubectl scale deployment demo --replicas=3
kubectl rollout status deployment/demo
kubectl get pods -o wide
kubectl describe deployment demo
kubectl logs deployment/demo
```

For ImagePullBackOff check image name, tag, registry permissions and connectivity. For CrashLoopBackOff inspect previous container logs with `kubectl logs <pod> --previous`. Use Container Insights for trends.

## 17. Serverless and integration

Functions executes code on events. One trigger starts each function. Input and output bindings connect it to data. Logic Apps orchestrates connector-based workflows such as requesting approval and sending a notification.

```python
import azure.functions as func
app = func.FunctionApp()

@app.route(route="health", auth_level=func.AuthLevel.FUNCTION)
def health(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse("Ready", status_code=200)
```

In a Python v2 Functions project the decorator defines an HTTP trigger. A deployed request needs a valid function key. Check the route and key for authorisation errors, then inspect invocation traces in Application Insights. Use event IDs to prevent duplicate processing on retries.

## 18. Security, messaging and architecture

Key Vault stores secrets, keys and certificates. Use managed identity for access. Platform-managed keys delegate key management to the provider. Customer-managed keys give the customer rotation and access responsibilities. Check key availability before disabling an old version. Defender for Cloud surfaces posture recommendations and security alerts under applicable plans.

| Message pattern | Service | Example |
|---|---|---|
| Durable work queue or topic subscriptions | Service Bus | Order processing with dead-letter handling |
| Partitioned stream with consumer groups | Event Hubs | Replay device telemetry within retention |
| Event notification to subscribers | Event Grid | Notify a function when a blob arrives |

Apply all five Well-Architected pillars to an order API. Test recovery (**reliability**), minimise privileges (**security**), remove idle capacity (**cost optimisation**), automate deployments (**operational excellence**) and load-test scaling (**performance efficiency**).

## Quick revision and practice

| Symptom | First check |
|---|---|
| CLI cannot find a resource | Subscription, resource group and spelling |
| Private app times out | DNS → routes → effective NSG rules → listening port |
| Login succeeds but data access fails | Principal, data role, scope and service firewall |
| Gateway reports unhealthy backend | Probe path, protocol, host and expected status |
| Cost continues after shutdown | Allocation state, disks, backups and other resources |

1. Design a subnet for 40 VM addresses. Show why a /27 falls short and calculate the next larger block.
2. Draw an order flow with global HTTP routing, a regional web app, a queue and a worker. Mark where retries could duplicate a payment.
3. A 15-minute RPO and 30-minute RTO apply to the outage in session 12. Which target needs improvement?
4. Compare a monthly archive export with a frequently read product catalogue. Explain how retrieval delay affects your storage choice.
5. Change the Bicep network range and run what-if. Explain the proposed change before deploying.
6. A deployment succeeds but the app gets 403 from storage. Describe one identity check and one network check.

**Further reading** — [Azure networking FAQ](https://learn.microsoft.com/azure/virtual-network/virtual-networks-faq) · [Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy) · [Cosmos DB consistency](https://learn.microsoft.com/azure/cosmos-db/consistency-levels) · [Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)

---

## 19. Azure assessment roadmap — all 60 scored questions

The Microsoft Azure Test has two required identity fields and **60 scored MCQs** (questions 3–62). Use these study objectives to prepare, not simply memorise answer choices.

| Assessment questions | Coverage | Questions | Revision focus |
|---|---|---:|---|
| 3–5 | Git, containers, DNS | 3 | Stage one file; Linux shared kernel; nslookup |
| 6–8 | Cloud, Azure CLI, SLA | 3 | Hybrid model; current subscription/tenant; uptime calculation |
| 9–11 | Governance and cost | 3 | Management groups; policy vs RBAC; budget alert |
| 12–17 | Azure Storage | 6 | Azure Files; archive; SAS; ZRS; blob versions; static website |
| 18–20 | Compute | 3 | Deallocate; Bastion; VM Scale Sets |
| 21–28 | Networking | 8 | CIDR, NSG, ASG, non-overlap, peering, Private Link, VPN, UDR |
| 29–31 | Traffic | 3 | Load Balancer, Application Gateway WAF, Front Door |
| 32–34 | Entra ID | 3 | Authorisation, PIM, Conditional Access |
| 35–37 | App Service | 3 | Deployment slots, managed identity, scale out |
| 38–40 | Monitoring | 3 | KQL, action groups, Application Insights |
| 41–43 | Recovery | 3 | RPO, Site Recovery, file recovery |
| 44–46 | SQL | 3 | SQL on VM, PITR, active geo-replication |
| 47–49 | Cosmos DB | 3 | RU/s, hot partition, session consistency |
| 50–52 | IaC | 3 | Bicep what-if, Terraform init, parameters |
| 53–55 | Containers and AKS | 3 | ACR, kubectl scale, ImagePullBackOff |
| 56–58 | Serverless | 3 | Function triggers, Logic Apps, idempotency |
| 59–61 | Messaging | 3 | Service Bus, Event Hubs, Event Grid |
| 62 | Key management | 1 | Customer-managed key for Storage |

## 20. Core terms, differences and key facts

| Term | Definition | Exam clue |
|---|---|---|
| Management group | Governance scope for related subscriptions | Common inherited policy across subscriptions |
| Azure RBAC | Who can perform which action at what scope | Successfully signed in but cannot create VM |
| Azure Policy | Audits or restricts resource configuration | RequestDisallowedByPolicy |
| Resource group | Logical lifecycle/management container | Not a network isolation boundary |
| NSG | Stateful network filter at subnet/NIC scope | Lower matching priority number wins |
| ASG | Group NIC IP configurations by workload role | Avoid maintaining IP lists in NSG rules |
| SAS | Scoped, time-bounded signed storage access | Share one private blob temporarily |
| Private endpoint | Private VNet IP for supported service | Blob hostname must resolve to private IP |
| Service endpoint | Secure subnet access to supported public service endpoint | Does not allocate a private endpoint IP |
| RPO | Maximum tolerated data loss in time | 15 minutes of writes may be lost |
| RTO | Maximum tolerated interruption | Restore service within 30 minutes |
| Idempotency | Repeated request produces no duplicate business effect | Prevent duplicate order charging |

**Identity vs governance:** authentication verifies the identity; authorisation determines what it can do; Azure Policy can deny a noncompliant deployment even when Contributor RBAC grants resource-write permissions. Check principal, scope and applicable role, followed by policy assignment, allowed regions/SKUs, and resource constraints.

### Azure scopes and policy inheritance

~~~mermaid
flowchart TD
  MG["Management group"] --> SU["Subscription"]
  SU --> RG["Resource group"]
  RG --> VM["Virtual machine"]
  RG --> ST["Storage account"]
  MG -. "Inherited Policy" .-> SU
~~~

## 21. Git, Linux and DNS — questions 3–5

~~~bash
git status
git diff -- main.bicep
git add main.bicep
git diff --cached -- main.bicep
git commit -m "Update infrastructure"
git log -- main.bicep

nslookup app.example.com
dig app.example.com
curl -I https://app.example.com
~~~

- `git add main.bicep` stages **only that path**, not every modified file.
- `git status` reports state; `git log` shows commit history; `git diff` inspects changes.
- Ordinary Linux containers on one host share the **host kernel**, not each container's writable layer or environment by default.
- If an application works by IP but not hostname, check DNS resolution first with `nslookup`. A successful IP ping does not prove DNS is healthy.

## 22. Cloud, CLI, SLA, Policy and budgets — questions 6–11

| Model | Description | Example |
|---|---|---|
| Public cloud | Provider-hosted shared cloud infrastructure | Azure subscription resources |
| Private cloud | Cloud infrastructure dedicated to one organisation | Organisation-managed private platform |
| Hybrid cloud | Integrated private and public environments | On-prem private cloud linked to Azure |

~~~bash
az login
az account list -o table
az account set --subscription "<subscription-id>"
az account show --query "{name:name,subscription:id,tenant:tenantId}" -o json
az group list -o table
~~~

**SLA arithmetic:** 30 days × 24 × 60 = **43,200 minutes**. For 99.9% availability, maximum mathematical unavailable minutes = 43,200 × 0.001 = **43.2 minutes**. For 99.99%, it is **4.32 minutes**. These are arithmetic illustrations; contractual Azure SLAs can have exclusions and their own measurement rules.

**Budget example:** ₹10,000 × 80% = ₹8,000. At that actual-cost threshold, configured email notifications can fire once reported costs meet the alert conditions. **A budget does not automatically shut off or deallocate cloud resources.** Cost reporting may lag usage.

## 23. Storage choices, recovery and encryption — questions 12–17 and 62

| Requirement | Service/feature | Why |
|---|---|---|
| Several Windows VMs mount a shared managed SMB location | Azure Files | Managed shared file system |
| Rarely read object, retrieval delay acceptable | Blob Archive | Offline tier, requires rehydration |
| Read one private blob for 15 minutes | Short-lived read-only blob SAS | Resource-specific delegated access |
| Synchronise copies across zones, same region only | ZRS | Synchronous zone redundancy |
| Keep earlier state after blob overwrites | Blob versioning | Stores previous object versions |
| Publish static HTML website | Storage static website with `$web` | Special website container |
| Customer controls storage encryption key rotation | Customer-managed key with Key Vault | Managed identity needs key permissions |

**Blob access tiers:** Hot and Cool are online. Cold is another infrequent-access online tier where supported. Archive is offline: rehydrate to an online tier before attempting to access content. Account keys have broad reach; prefer scoped Entra identities or short-lived SAS. Keep SAS URLs confidential.

| Redundancy | Replication | Main distinction |
|---|---|---|
| LRS | Copies at one physical location | No protection from site loss |
| ZRS | Synchronous replicas across zones in one region | No cross-region copy |
| GRS | Local copies plus asynchronous second region | Replication lag possible |
| RA-GRS | GRS with read access to secondary | Secondary reads supported |

**Overwrite vs deletion:** versioning helps preserve past blob content after writes; soft delete supports recovering deleted content within configured retention. Container soft delete by itself is not an overwrite version-history mechanism.

**Storage CMK checklist:** create/configure a supported Key Vault/Managed HSM key, enable protection features required by the storage integration, assign the storage account managed identity the necessary key operations (for example Key Vault Crypto Service Encryption User with Azure RBAC), configure storage encryption to use the customer-managed key, plan version rotation and monitoring. Do not disable/delete a key relied on by live data.

## 24. Virtual machines and scale — questions 18–20

~~~bash
az vm list -g rg-azure-lab -d -o table
az vm get-instance-view -g rg-azure-lab -n labvm
az vm stop -g rg-azure-lab -n labvm
az vm deallocate -g rg-azure-lab -n labvm
~~~

**Stop vs deallocate:** stopping the guest does not necessarily release its compute allocation. `az vm deallocate` releases compute allocation; managed disks and other retained resources can still be billed. Verify actual allocation state.

| Requirement | Correct choice |
|---|---|
| Browser-based SSH/RDP to private VM without per-VM public IP | Azure Bastion |
| Fleet of equivalent VMs with CPU-driven capacity change | VM Scale Sets with autoscale |
| Isolate workloads across physical datacenter infrastructure | Availability zones (where supported) |
| Preserve disk point-in-time contents | Managed disk snapshot |

VM Scale Sets use desired instance counts, a common instance model and scaling rules. Configure minimum/maximum capacity, scale-out and scale-in signals, and cooldown, and monitor the health and statefulness of the application.

## 25. VNet addressing, NSGs, routes and endpoints — questions 21–28

**Formula:** total IPv4 addresses for /p = 2^(32−p). Azure reserves the **first four and last address** of a standard subnet (five total). Therefore /27 means 32 − 5 = **27 assignable**.

| CIDR | Total | Azure assignable |
|---|---:|---:|
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 |

**Worked overlap example:** Given VNet `10.42.0.0/16` and existing subnet `10.42.1.0/24`, choose `10.42.2.0/24` as a non-overlapping subnet. `10.42.1.128/25` overlaps, `10.43.2.0/24` lies outside VNet, and `10.42.0.0/23` overlaps.

**NSG priority example:** deny inbound TCP 443 with priority 100 and allow TCP 443 at priority 200 → matching new traffic is **denied**, because priority 100 is evaluated first. Check effective rules at both NIC and subnet.

| Feature | Critical exam difference |
|---|---|
| ASG | Match NSG rules by application role rather than hard-coded IP lists |
| VNet peering | **Not transitive**: A↔B plus B↔C does not provide A↔C direct peering |
| Blob private endpoint | Private IP + correct private DNS resolution |
| Service endpoint | Still uses a supported service's public endpoint |
| Point-to-site VPN | One remote client to Azure network |
| Site-to-site VPN | Site/network to site/network |
| UDR for Azure Firewall | Default route `0.0.0.0/0`, next-hop type **Virtual appliance**, firewall private IP |

~~~mermaid
flowchart LR
    Laptop["Remote laptop"] -->|"P2S VPN"| VNet["Azure VNet"]
    VNet --> Web["Web subnet"]
    Web -->|"UDR 0.0.0.0/0"| Firewall["Azure Firewall"]
    Firewall --> Internet["Internet"]
    Web --> PE["Blob private endpoint"]
    PE --> Blob["Storage"]
~~~

~~~bash
az network vnet list -g rg-azure-lab -o table
az network nsg list -g rg-azure-lab -o table
az network route-table list -g rg-azure-lab -o table
nslookup mystorageacct.blob.core.windows.net
~~~

The hostname is a placeholder. Run DNS checks from the **actual client network** to verify the private DNS zone link, DNS forwarding, routing and access controls.

## 26. Traffic, Entra ID and App Service — questions 29–37

| User requirement | Azure solution | Layer or special feature |
|---|---|---|
| Regional raw TCP/UDP backend distribution | Azure Load Balancer | Layer 4 |
| Regional /shop and /api routing plus WAF | Application Gateway WAF | Layer 7 path-based routing |
| Global HTTP caching and regional origin failover | Azure Front Door | Edge routing and caching |
| DNS-based global endpoint selection | Traffic Manager | DNS response routing |
| Eligible admin activates elevated role for an hour | Entra PIM | Time-bound privileged role |
| Require MFA outside trusted locations | Conditional Access | Sign-in policy/location signal |
| Release test at separate URL prior to production swap | App Service staging deployment slot | Supported App Service plan |
| Access Key Vault secrets without storing a password | Managed identity | Needs target secret permissions |
| Two same-sized workers become five | Scale out | Instance count increases |

**Scale up** means larger worker size; **scale out** means more workers. App Service plan pricing and slot support depend on tier. A deployment slot gets a dedicated hostname and allows testing before swap. Mark environment-specific settings as slot settings.

**Authorisation troubleshooting:** identity signs in successfully → inspect applicable RBAC scope and role permissions; then check policy-deny and service-specific data permissions. Conditional Access is an identity access policy, not a VM provisioning policy.

## 27. Azure Monitor, backups and disaster recovery — questions 38–43

~~~kusto
Heartbeat
| where TimeGenerated > ago(1h)
| project TimeGenerated, Computer
| order by TimeGenerated desc
~~~

~~~kusto
Heartbeat
| where TimeGenerated > ago(1d)
| summarize LastHeartbeat=max(TimeGenerated), Samples=count() by Computer
| order by LastHeartbeat desc
~~~

`take 60` selects records rather than filtering to sixty minutes. Alert **rules** specify evaluated conditions; **action groups** specify email, webhook and other supported actions. In Application Insights use **end-to-end transaction details** to identify slow downstream database or HTTP dependencies.

**RPO/RTO example:** failure occurs at 10:00; last recoverable write at 09:45; service available again at 10:30. Actual possible data-loss window = **15 min**; observed restoration time = **30 min**.

| Purpose | Feature |
|---|---|
| Recovery points for VM and files | Azure Backup |
| Replication, failover and isolated test failover for VMs | Azure Site Recovery |
| Restore an accidentally deleted protected VM file | File recovery from backup recovery point in Recovery Services vault |

RPO and RTO are *business objectives*, not automatic guarantees of any Azure service. Test the full recovery path.

## 28. Azure SQL and Cosmos DB — questions 44–49

| Need | Choose |
|---|---|
| Managed SQL database for application | Azure SQL Database |
| Supported instance-level SQL compatibility | Azure SQL Managed Instance |
| Custom database server OS drivers/settings | SQL Server on Azure VM |
| Undo a widespread mistaken update within backup retention | Point-in-time restore into a **separate** database |
| Cross-region readable async SQL secondary | Active geo-replication |

**PITR steps:** identify the time just before incorrect UPDATE → select a valid backup retention point → restore to separate database → validate data and perform controlled cutover. PITR does not directly roll back the original in-place database.

**Cosmos RU calculation:** 80 reads/second × 5 RU/read = **400 RU/s** for those reads, excluding other operations. A poor partition key can concentrate nearly all requests on one logical partition (hot partition), producing throttling even if other partitions are idle.

**Cosmos consistency (strongest to weakest):** Strong → Bounded staleness → Session → Consistent prefix → Eventual. **Session** consistency provides read-your-writes to clients retaining the correct session token.

## 29. Bicep and Terraform lab — questions 50–52

**Example parameter-driven Bicep** (outputs values only; does not create a VM):

~~~bicep
@description('Use separate instance sizes for dev and production')
param vmSize string = 'Standard_B2s'
param location string = resourceGroup().location

output selectedVmSize string = vmSize
output selectedLocation string = location
~~~

~~~bash
# Preview Resource Manager changes without deploying
az deployment group what-if -g rg-azure-lab -f main.bicep --parameters vmSize=Standard_B2s

# Apply only after reviewing changes
az deployment group create -g rg-azure-lab -f main.bicep --parameters vmSize=Standard_B2s

terraform init       # Initialises backend and installs providers
terraform fmt        # Formats .tf files
terraform validate   # Checks syntax and configuration
terraform plan       # Previews changes
terraform apply      # Applies the reviewed changes
~~~

Distinguish **Bicep build** (compiles to JSON), **what-if** (previews operations), and **create** (deploys). Use an approved remote Terraform state configuration and avoid committing secrets.

## 30. Azure Container Registry and AKS — questions 53–55

~~~mermaid
flowchart LR
    Git["Source/CI"] -->|"Build and push"| ACR["Azure Container Registry"]
    ACR -->|"Authenticated image pull"| AKS["AKS nodes"]
    AKS --> Pod["Kubernetes Pods"]
    Deploy["Deployment replicas=3"] --> Pod
    Svc["Service"] --> Pod
~~~

~~~bash
kubectl config current-context
kubectl get deployments,pods,services -o wide
kubectl scale deployment demo --replicas=3
kubectl rollout status deployment/demo
kubectl describe pod <pod-name>
kubectl get events --sort-by=.lastTimestamp
kubectl logs <pod-name> --previous
~~~

**ImagePullBackOff:** verify image registry/repository name, tag, existence, registry reachability and AKS node/kubelet pull permissions or image pull secret. **CrashLoopBackOff:** inspect previous logs, environment variables, command and probes. **Pending:** inspect scheduling, quotas, node resources and PVCs.

## 31. Azure Functions, Logic Apps and messaging — questions 56–61

| Pattern | Service | Reason |
|---|---|---|
| Execute Python/Java/C# on HTTP, timer or storage event | Azure Functions | Trigger initiates invocation |
| Approval with email and business-system connectors | Azure Logic Apps | Low-code workflow |
| Reliable order work queue, locks and dead-letter queue | Service Bus | Brokered message handling |
| Sensor telemetry stream with consumer groups and replay | Event Hubs | Retained partitioned event stream |
| Notify subscribers of a storage BlobCreated event | Event Grid | Event subscriptions and routing |

**Trigger vs binding:** a Function's trigger defines what starts it; input/output bindings integrate with other services.

**Exactly-once business effect design:** choose a stable `orderId`, atomically record/deduplicate processing, use a downstream payment provider's idempotency key if offered, and safely reconcile unclear outcomes after retries. Simply increasing timeout or adding workers does not prevent duplicate charges.

~~~mermaid
flowchart TD
  M["Order message with orderId"] --> Check{"Processed already?"}
  Check -->|"Yes"| Ack["Acknowledge"]
  Check -->|"No"| Lock["Atomic claim / deduplication"]
  Lock --> Pay["Payment with stable idempotency key"]
  Pay --> Save["Persist final outcome"]
  Save --> Ack
~~~

Message locks have expiration and messages can be redelivered. **Service Bus** uses DLQs for unprocessable messages; **Event Hubs** supports independent consumer-group replay within retention; **Event Grid** distributes notifications to subscribers and is not a durable consumer-group replay log.

## 32. Guided instructor practicals

| Lab | Duration | Instructions | Check |
|---|---:|---|---|
| Account/Git | 10 min | Select subscription, run `az account show`, stage main.bicep | Correct tenant and one-file staging |
| Governance/cost | 15 min | Examine Policy assignments and set up a budget alert in portal | Know deny vs RBAC; alert ≠ spending stop |
| Storage | 20 min | Compare Azure Files and Blob; inspect tier, SAS, versioning, static website | Identify SMB, archive rehydration and `$web` |
| CIDR/NSG | 20 min | Calculate /27 capacity and compare priority 100/200 | 27 addresses; lower priority number checked first |
| Private networking | 20 min | Compare DNS for service/private endpoints; inspect effective route | Private address and firewall next hop |
| IaC | 15 min | Use Bicep what-if and Terraform init in lab | Preview vs initialise vs deploy |
| AKS | 20 min | Examine deployments, pod events and logs on existing lab cluster | Troubleshoot ImagePullBackOff |
| Monitoring/integration | 20 min | KQL last hour; match three event services to scenarios | Correct time filter and messaging selection |

All resource-creation labs can incur Azure charges. Use a dedicated authorised lab subscription, check current prices/SKU availability, and clean up resources only after confirming no shared data or services depend on them.

### Reference architecture: order processing

~~~mermaid
flowchart TD
    Customer["Customer"] --> Front["Front Door"]
    Front --> API["App Service API"]
    API --> DB["Azure SQL Database"]
    API --> Bus["Service Bus order queue"]
    Bus --> Fn["Azure Function consumer"]
    Fn --> DB
    Fn --> Vault["Key Vault using managed identity"]
    API --> Insights["Application Insights"]
    Fn --> Insights
~~~

Discuss regional resilience, authentication, tracing, retry/idempotency, RPO/RTO, message DLQ and least privilege. A routing service or WAF by itself is not a full availability or security plan.

## 33. Quick revision: self-test with explanations

| Check yourself | Key fact |
|---|---|
| Stage one file | `git add main.bicep` |
| Diagnose name failure | `nslookup app.example.com` |
| Share of same-host Linux containers | Host kernel |
| Show active subscription + tenant | `az account show` |
| 30-day 99.9% downtime | 43.2 minutes |
| 80% of ₹10,000 budget | ₹8,000 warning threshold (if configured) |
| Azure /27 assignable count | 27 addresses |
| NSG allow 200 vs deny 100 | Deny 100 evaluated first |
| A↔B, B↔C | Not automatically A↔C |
| VM compute release | `az vm deallocate` |
| Windows SMB share | Azure Files |
| Static Azure Storage website | `$web` |
| Previous overwritten blob states | Blob versioning |
| Global edge HTTP routing/caching | Front Door |
| Regional path-based routing + WAF | Application Gateway WAF |
| Browser SSH/RDP private VM | Bastion |
| Temporary eligible administrator access | PIM |
| Key Vault from App Service without secret | Managed identity and appropriate permissions |
| KQL last hour | `where TimeGenerated > ago(1h)` |
| Email + webhook for alert | Action group |
| Test VM failover | Site Recovery |
| Custom SQL guest OS requirement | SQL Server on Azure VM |
| PITR of bad update | Restore separate database |
| Reads at 80/s, 5 RU each | 400 RU/s |
| Cosmos read-your-writes with token | Session consistency |
| Bicep preview | `az deployment group what-if` |
| Install Terraform providers | `terraform init` |
| Private Kubernetes images | Azure Container Registry |
| Three Deployment replicas | `kubectl scale deployment demo --replicas=3` |
| Function invocation starts with | Trigger |
| Low-code approval connectors | Logic Apps |
| Atomic dedup on order ID | Prevent duplicate business operations |
| Message locks and DLQ | Service Bus |
| Telemetry replay + consumer groups | Event Hubs |
| BlobCreated subscription routing | Event Grid |
| Storage encryption keys controlled by customer | CMK in Key Vault with managed identity |

## 34. Further reference and safe lab practices

- [Microsoft Learn: Azure documentation](https://learn.microsoft.com/azure/)
- [Microsoft Learn: Azure Policy](https://learn.microsoft.com/azure/governance/policy/overview)
- [Microsoft Learn: IP address planning](https://learn.microsoft.com/azure/networking/design-guide/ip-planning)
- [Microsoft Learn: Azure Storage CMKs](https://learn.microsoft.com/azure/storage/common/customer-managed-keys-overview)
- [Microsoft Learn: Azure Functions triggers and bindings](https://learn.microsoft.com/azure/azure-functions/functions-triggers-bindings)
- [Microsoft Learn: Cosmos DB consistency](https://learn.microsoft.com/azure/cosmos-db/consistency-levels)
- [Kubernetes: kubectl reference](https://kubernetes.io/docs/reference/kubectl/)

**Safety:** use a training subscription and check costs before deployment; do not paste secrets, account keys or SAS URLs into repositories. Validate any deletion/deallocation against ownership and dependencies first. Review Microsoft Learn for current limits, service availability, pricing and configuration details.
