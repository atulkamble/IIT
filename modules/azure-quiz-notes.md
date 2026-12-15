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
