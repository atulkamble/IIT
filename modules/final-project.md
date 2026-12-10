# Final project · Automated application delivery

[Course index](../README.md)

**Recorded lab · 4 hours**

Deploy a small web app to Kubernetes using infrastructure managed by Terraform, a Jenkins build agent configured through Ansible, and an image published to GitHub Container Registry.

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
