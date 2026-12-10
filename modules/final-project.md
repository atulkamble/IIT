# Final project · Automated application delivery

[Course index](../README.md)

*Recorded lab · 4 hours*

Deploy a small web app to Kubernetes using infrastructure managed by Terraform, a Jenkins build agent configured through Ansible, and an image published to GitHub Container Registry.

## Delivery flow

### Capstone architecture

Terraform provisions the cluster and agent host. Ansible configures the agent. During a build, the agent publishes an image to GitHub Container Registry, updates the Kubernetes Deployment, and verifies the application through its Service.

```mermaid
flowchart TD
  TF["Terraform"] --> Cluster["Kubernetes cluster"]
  TF --> Agent["Jenkins build agent"]
  Ansible["Ansible"] -->|configure tooling| Agent
  Repo["GitHub repository"] -->|source and Jenkinsfile| Agent
  Agent -->|push image tagged with commit SHA| Registry["GitHub Container Registry"]
  Agent -->|update Deployment| Cluster
  Cluster -->|pull image| Registry
  Cluster -->|expose workload| Service["Application Service"]
  Agent -->|port-forward and smoke test| Service
```

| Stage | Input | What to verify |
| --- | --- | --- |
| **Provision** | Terraform configuration and sandbox cloud credentials | The cluster is reachable and the agent host is available. |
| **Configure** | Ansible inventory and agent playbook | The Jenkins agent can run Git, Docker, and kubectl. |
| **Package** | Git commit and Dockerfile | GitHub Container Registry has an image tagged with the source commit. |
| **Deploy** | Registry image, Deployment and Service | Kubernetes completes the rollout and the Service has ready endpoints. |
| **Test** | Application endpoint | The request succeeds and the response contains the expected page text. |

## Points to remember

- Use an immutable image tag based on the source commit. Roll back by restoring a known-good Deployment revision.
- Keep Terraform state and credentials out of the application repository. Give Jenkins credentials scoped access to the registry and Kubernetes namespace.
- The CI smoke test should validate the response body as well as HTTP success.

## Lab steps

1. Create a GitHub repository with the application, Dockerfile, Kubernetes Deployment and Service manifests, Terraform configuration, Ansible playbook, and Jenkinsfile. For a static app reuse the Nginx Dockerfile from DevOps Session 5.
2. Provision the sandbox cluster and Jenkins agent host using Terraform. Review the plan before applying and configure the agent to reach the Kubernetes API.
3. Run the Ansible playbook against the agent host to install Git, Docker and kubectl. Enroll it as a Jenkins agent and confirm its build user can run all three tools.
4. Configure a Jenkins SCM pipeline with stages for checkout, image build, registry push, deployment and smoke test. Supply GitHub Container Registry credentials through Jenkins Credentials. Grant the cluster pull access if the package is private.
5. Create namespace `iit` and apply the manifests with Deployment `web`, container `web`, and a Service selecting its Pod labels. Configure a readiness probe on the application route. Then run the following from the authenticated agent workspace after setting `GHCR_USER` to the lowercase package owner and logging Docker in to ghcr.io with a package-write credential.
6. Check the Jenkins build, deployed image, rollout status and response. Revert a failed deployment with `kubectl -n iit rollout undo deployment/web` and verify the restored revision. Review the Terraform destroy plan before cleaning up project resources.

## Commands

```bash
terraform -chdir=infra init
terraform -chdir=infra plan -out=capstone.tfplan
terraform -chdir=infra apply capstone.tfplan
ansible-playbook -i inventory.ini agent.yml
```

```bash
set -e
TAG=$(git rev-parse HEAD)
IMAGE="ghcr.io/$GHCR_USER/iit-web:$TAG"
docker build -t "$IMAGE" .
docker push "$IMAGE"
kubectl -n iit set image deployment/web "web=$IMAGE"
kubectl -n iit rollout status deployment/web --timeout=180s
kubectl -n iit port-forward svc/web 18080:80 &
forward_pid=$!
trap 'kill "$forward_pid" 2>/dev/null || true' EXIT
curl --retry 5 --retry-connrefused -fsS http://127.0.0.1:18080/ | grep -F 'IIT'
```

## Verify and troubleshoot

- **Provisioning fails.** Check the Terraform error against the active cloud account, Region, and permissions. Review the plan again before retrying.
- **The image push fails.** Verify the registry hostname, package owner and Jenkins credential scope. Compare the image tag with the checked-out Git revision.
- **The rollout stalls.** Inspect the Deployment and Pods with `kubectl -n iit get deploy,pods` and use `kubectl -n iit describe pod POD_NAME` to check pull errors, scheduling events or failed readiness probes.
- **The smoke test fails after rollout.** Check the Service selector and target port, then inspect EndpointSlices with `kubectl -n iit get endpointslices`. If the endpoint responds, compare the response text with the expected marker in the smoke test.
- **The new revision is unhealthy.** Roll back, repeat the same smoke test, and record the failing and restored commit tags with the Jenkins build links.
