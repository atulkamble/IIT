# Azure DevOps Assessment (AZ-400) • Revision notes

[Course index](../README.md) · **Instructor** Atul Kamble

**Before you start** — 60 single-choice questions, one mark each. Follow a checkout API from its first commit to a production incident. For each step, identify the owner, evidence of success and safe recovery action.

## Prerequisite • Environment and access

Activate an eligible trial or use an approved subscription. Check budget, region and IAM in the portal. A resource group collects related resources for management. Install Git, VS Code and Azure CLI. Create a Linux VM with an SSH key. For direct public SSH, restrict the NSG inbound TCP rule on port 22 to your public IP (/32). Keep the private key local.

```bash
az login
az account show --query '{name:name,id:id}' -o table
ssh -i ~/.ssh/lab azureuser@HOST
ls -l deploy.sh
chmod u+x deploy.sh
ps -ef | grep nginx
```

Replace HOST with the VM address. A timeout suggests checking routing, NSG and host firewall. For permission denied, check username, key and file permissions. Remove unused lab resources after practice.

## 1 • Foundations

DevOps combines shared ownership, automation and feedback. Map a value stream from plan through code, build, release and monitoring. Measure waiting time separately from work time. A platform team can offer a tested self-service template as teams mature from manual releases to repeatable delivery. AZ-400 practice should connect tools to design decisions.

| Measure | Example |
|---|---|
| Change lead time | Commit Monday 10 am to production Tuesday noon = 26 hours |
| Deployment frequency | 15 deployments in 5 days = 3/day |
| Change failure rate | 2 failed changes out of 20 = 10% |
| Mean recovery time (MTTR) | Recoveries of 15 and 45 minutes average 30 minutes. Specify which incidents count. |

CI integrates and tests changes frequently. Continuous delivery keeps a releasable build ready. Continuous deployment automatically releases changes that pass checks.

## 2 • Azure DevOps platform

Create a project within an organization. Open Boards for work, Repos for code review, Pipelines for automation, Test Plans for managed testing and Artifacts for packages. GitHub can host the code while Azure Pipelines builds it. Check licensing and access level for feature availability, then effective permissions for the action. Authorize service connections only for pipelines that need them.

## 3 • Identity and access

Entra ID authenticates users and workloads. Conditional Access evaluates signals such as location and can require MFA. Azure RBAC grants a role to a principal at a scope. Azure DevOps permissions separately govern repos and pipelines.

- A service principal represents an application in a tenant. Federated credentials let an authorized pipeline exchange a trusted token without a stored client password.
- Azure manages credentials for a managed identity. Grant the app only the data access it needs. Review assignments periodically and remove stale access.

## 4 • Boards

In Agile, break an epic into features, user stories and tasks. Scrum plans work in sprints. Kanban limits work in progress. Query active stories by iteration and assignee. Use a rule to require a field on transition. Link story → PR → build → release for traceability.

**Dashboard exercise** — Compare completed story points across sprints (velocity) with remaining work over time (burndown). Use Delivery Plans to spot cross-team dependencies.

## 5 • Git strategy

Commits reference snapshots and parents. Branches move with new commits. Trunk-based teams integrate frequently using short branches and flags. GitFlow adds dedicated development and release branches.

```bash
git clone https://github.com/atulkamble/IIT.git
cd IIT
git switch -c docs/review
# Edit README.md in your own practice copy
git add README.md
git commit -m "Document lab checks"
git log --oneline -3
```

In a writable fork, use `git push -u origin docs/review` and open a PR. Merge preserves existing ancestry. Rebase replays commits and can change IDs, so avoid rewriting shared history. After review, tag a release with `git tag -a v1.0.0 -m Release`. Inspect staged changes for credentials.

## 6 • GitHub

Projects tracks work. Codespaces provides a cloud development environment. Webhooks send event notifications. Actions discovers workflows under `.github/workflows/`. Protect main with reviews and status checks. Dependabot can propose dependency upgrades. If secret scanning flags a real credential, revoke or rotate it promptly. Link GitHub PRs to Boards items using an authorized integration and an AB# reference.

## 7 • Azure Repos

A monorepo simplifies coordinated edits. Separate repos allow independent permissions and release cycles. During migration compare branches, tags and commit IDs, then recreate policies and audit access. Require build validation and use path filters for specialist reviewers. Inspect bypass permissions if a protected branch accepts unexpected changes.

## 8 • Artifacts

A feed hosts versioned packages. Upstream sources allow consumption and caching from other registries. Restrict publishers, authenticate restores, pin dependencies with lockfiles and review retention before removing old versions.

| From 1.3.4 | Next version |
|---|---|
| Compatible fix | 1.3.5 |
| Compatible feature | 1.4.0 |
| Breaking API change | 2.0.0 |

## 9 • Pipeline fundamentals

A stage groups jobs. An agent runs the steps of an agent-based job. Match demands with agent capabilities. Use typed parameters for template expansion, variables for values and protected secret stores for credentials. Use branch policies for Azure Repos PR validation.

## 10 • Continuous integration

Example for a connected Node.js repo with a lockfile and test script. A main push starts a build. A failed install or test stops later default steps.

```yaml
trigger: [main]
pool:
  vmImage: ubuntu-latest
steps:
  - script: npm ci
  - script: npm test
  - script: npm pack --pack-destination "$(Build.ArtifactStagingDirectory)"
  - publish: $(Build.ArtifactStagingDirectory)
    artifact: package
```

Cache downloaded dependencies by OS and lockfile hash. Publish exact outputs separately for deployment. Run independent tests in parallel when capacity permits. Notify owners and inspect the first failing log entry before retrying.

## 11 • Advanced pipelines

A matrix repeats a job for multiple versions. Reuse reviewed YAML templates. Protect signing material in Secure Files. Set production approvals on the environment outside the editable YAML. Preserve the success check when adding a branch condition.

```yaml
condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
```

## 12 • DevSecOps

| Check | Evidence |
|---|---|
| SAST | Source findings before deployment |
| DAST | Observed behavior of a running test application |
| Dependency and image scans | Affected libraries and OS package versions |
| Secret scanning | Potential exposed credentials |
| Policy as code | Versioned rules and compliance results |

Run SonarQube analysis, wait for the quality gate and make failed validation block promotion. Retain reports for review.

## 13 • Secrets

Key Vault stores secret values and manages certificates for identity and TLS. Use managed identity and a scoped data role such as Key Vault Secrets User. Map pipeline secrets into only the consuming step and avoid printing them. For access errors check identity, role scope, DNS and firewall. Rotate, refresh consumers, verify and only then retire the old version. Pinned references need updating.

## 14 • Continuous delivery

```mermaid
flowchart TD
  A[Build and test] --> B[Publish versioned artifact]
  B --> C[Deploy to staging]
  C --> D{Checks pass?}
  D -->|No| E[Inspect logs and halt]
  D -->|Yes| F[Production approval]
  F --> G[Promote same artifact]
  G --> H{Healthy?}
  H -->|Yes| I[Monitor]
  H -->|No| J[Restore compatible release]
```

Record the run ID, artifact hash, target environment and approver. Check dependencies and schema compatibility before rollback.

## 15 • Applications

Deploy to an App Service staging slot, mark environment-specific connection strings as slot settings and validate health before swapping. For VMs, automate repeatable configuration and check service status. For Azure SQL, add compatible fields, migrate data and consumers, then remove old columns once rollback no longer needs them.

## 16 • Release strategies

| Strategy | Choose when | Recovery |
|---|---|---|
| Blue-green | Two full environments are affordable | Route back to healthy blue |
| Canary | Measure impact on a small audience | Reduce new traffic to zero |
| Rolling | Replace replicas in batches | Pause or undo rollout |
| Feature flag | Separate code deployment from exposure | Disable feature |

At 2% of 15,000 requests expect 300 canary requests. Compare error rates by version. Zero downtime also needs spare capacity, readiness checks and compatible data.

## 17 • Bicep

Bicep compiles to ARM JSON. Share modules and pass environment parameters. Compare proposed changes with deployed resources to investigate drift. In a lab with an existing group and template, run these before deployment.

```bash
az bicep build --file main.bicep
az deployment group validate -g lab -f main.bicep
az deployment group what-if -g lab -f main.bicep
```

Review unexpected replacements and test in a sandbox. Preview alone cannot prove application health.

## 18 • Terraform

Providers communicate with APIs. Resources declare desired objects and modules group reusable configuration. State maps declarations to deployed objects. Use restricted remote storage with locking. Workspaces separate state within a configuration but need independent access controls for strong isolation.

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
# Only after reviewing and approving the plan in your lab
terraform apply tfplan
```

Protect saved plans and state as sensitive. Stop and investigate an existing lock before starting another apply.

## 19 • Docker and ACR

Use a builder stage for compilers and copy only runtime files into the final stage. For a static site built by a stage named build, the final stage could contain:

```dockerfile
FROM nginx:alpine
COPY --from=build /app/dist/ /usr/share/nginx/html/
```

Pin approved base digests for reproducibility. Use .dockerignore, scan images and use a non-root runtime where supported. Substitute your registry name below.

```bash
az acr login --name mylabregistry
docker build -t mylabregistry.azurecr.io/web:42 .
docker push mylabregistry.azurecr.io/web:42
```

## 20 • AKS

Azure manages the control plane. Worker nodes run pods. Deployment YAML declares replicas, a selector and a matching pod template. Services select pods by label. Ingress needs a controller to route HTTP requests. ConfigMaps store ordinary settings. Restrict access to Secrets because base64 encoding provides no confidentiality.

HPA adjusts replicas using metrics. For CPU utilization, check CPU requests and metrics availability. Cluster autoscaling adjusts node capacity.

## 21 • Container delivery

Build once, scan, push to ACR and deploy the verified image digest. Helm packages manifests and values. GitOps controllers reconcile a cluster with desired state stored in Git. For blue-green, check green readiness before switching the Service selector.

```bash
helm lint ./chart
helm upgrade --install web ./chart
kubectl rollout status deployment/web
kubectl get pods --show-labels
kubectl get endpointslices
kubectl describe pod POD_NAME
kubectl logs POD_NAME --previous
```

Replace POD_NAME. Check image name, tag, registry connectivity and pull rights for ImagePullBackOff. For empty endpoints compare selectors with labels and readiness. Previous logs help explain a restarted container.

## 22 • Observability

Azure Monitor collects metrics and logs. Use Application Insights traces to follow a request across services. Compare latency, failures, pod restarts and release timestamps on a dashboard. Alert on sustained symptoms and route to an action group.

```kusto
Heartbeat
| where TimeGenerated > ago(30m)
| summarize Samples=count(), LastSeen=max(TimeGenerated) by Computer
```

Run in a Log Analytics workspace collecting Heartbeat. A silent host may be absent entirely, so compare with inventory.

## 23 • Governance

RBAC controls who can act. Azure Policy evaluates resource configuration and can audit or deny. PIM lets eligible users activate temporary privileges. Defender for Cloud highlights posture issues. Apply Zero Trust by verifying access, limiting privilege and assuming compromise. Correlate Azure Activity Log changes with DevOps audit events and pipeline approvals.

## 24 • Testing and final project

Unit tests isolate logic. Integration tests exercise boundaries such as SQL. End-to-end tests follow a user journey. Publish automated results, block failed gates and record recovery evidence.

**Lab** — Link a checkout story to a PR. Run unit and database tests, publish a scanned image, deploy green and run a checkout smoke test. Simulate a missing setting in the lab. Keep blue serving, diagnose green, fix through review and record the successful run. Explain how you would recover if errors rose after switching.

## Quick revision • Diagnose before changing

| Symptom | First evidence |
|---|---|
| PR blocked | Policy evaluation and reviewer paths |
| Job queued | Pool capacity and demands |
| Wrong release | Build ID, image digest and deployed version |
| Vault denied | Caller identity, data permissions and network rules |
| Slow checkout | Trace spans grouped by dependency |

**Self-check**

1. A build succeeds but no deployable file is available on the next agent. What must cross the job boundary?
2. How would you prove a production approval survives a YAML edit?
3. A canary receives 600 requests with 12 failures. Calculate its error rate and compare it with a 0.5% baseline.
4. Why might swapping slots back fail to recover from a dropped database column?
5. Which evidence separates a pod that never pulled its image from one that started and crashed?
