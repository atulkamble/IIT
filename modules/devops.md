# DevOps

[Course index](../README.md)

Read the concepts first, then follow the lab in order. Use the verification section to check your result and narrow down failures.

Use a separate sandbox repository and disposable hosts. Verify the target cluster with `kubectl config current-context` before Kubernetes commands. For version-specific installation, use the upstream requirements for your OS and chosen release.

## Sessions

| Session | Topic |
| ---: | --- |
| 1 | [DevOps and version control](#session-1--devops-and-version-control) |
| 2 | [Git basics and GitHub](#session-2--git-basics-and-github) |
| 3 | [Branching, stashing and rollback](#session-3--branching-stashing-and-rollback) |
| 4 | [Docker basics](#session-4--docker-basics) |
| 5 | [Docker images, registries, network and storage](#session-5--docker-images-registries-network-and-storage) |
| 6 | [Docker Compose](#session-6--docker-compose) |
| 7 | [Kubernetes architecture](#session-7--kubernetes-architecture) |
| 8 | [Kubernetes tools, Pods and Services](#session-8--kubernetes-tools-pods-and-services) |
| 9 | [Deployments, Ingress and CoreDNS](#session-9--deployments-ingress-and-coredns) |
| 10 | [Amazon ECR](#session-10--amazon-ecr) |
| 11 | [ECR images in EKS](#session-11--ecr-images-in-eks) |
| 12 | [Scheduling controls](#session-12--scheduling-controls) |
| 13 | [Ansible basics](#session-13--ansible-basics) |
| 14 | [Ansible playbooks](#session-14--ansible-playbooks) |
| 15 | [Ansible roles and variables](#session-15--ansible-roles-and-variables) |
| 16 | [Terraform and IaC](#session-16--terraform-and-iac) |
| 17 | [Terraform providers and workflow](#session-17--terraform-providers-and-workflow) |
| 18 | [Terraform variables, outputs and state](#session-18--terraform-variables-outputs-and-state) |
| 19 | [Maven](#session-19--maven) |
| 20 | [SonarQube](#session-20--sonarqube) |
| 21 | [Prometheus and Grafana](#session-21--prometheus-and-grafana) |
| 22 | [Jenkins installation and dashboard](#session-22--jenkins-installation-and-dashboard) |
| 23 | [Jenkins freestyle jobs and webhooks](#session-23--jenkins-freestyle-jobs-and-webhooks) |
| 24 | [Jenkins pipelines and credentials](#session-24--jenkins-pipelines-and-credentials) |

## Session 1 · DevOps and version control

### Points to remember

- **Delivery and version control.** DevOps connects development and operations through shared delivery, feedback and ownership. Git is distributed version control. CI, IaC, orchestration and monitoring support different stages.
- Continuous integration checks frequent changes against a shared codebase. Continuous delivery keeps verified changes ready to release. Operations feedback, such as failed deployments or latency changes, helps teams improve the next iteration.
- A centralized version control system relies on a central server for its shared history. A Git clone stores repository history locally, so developers can compare versions and commit while offline.

### Lab steps

1. Configure your Git identity as shown in Session 2.
2. Initialize a lab repository and commit a file.
3. Use the log to inspect the commit history.

### Commands

```bash
mkdir iit-git && cd iit-git
git init -b main
printf 'IIT lab\n' > README.md
git add README.md
git commit -m 'Start lab'
git log --oneline
```

### Verify your result

> **Check.** Run `git log --oneline` and use `git show HEAD` to see which files the latest commit changed.

## Session 2 · Git basics and GitHub

### Points to remember

- **Git states.** The working tree, staging area, local commits and remote refs are distinct. Keep credentials outside the repository.
- A local commit records staged changes. A push publishes commits to a remote. A fetch updates remote-tracking refs, while a pull fetches and integrates them. `--ff-only` fails when local and remote branches have diverged.
- GitHub hosts the shared repository and supports collaboration through branches and pull requests. SSH uses a key pair, while HTTPS commonly uses a credential helper. A `.gitignore` keeps generated files and local config out of new commits.

### Lab steps

1. Install Git for Windows or use your Linux package manager.
2. Configure identity, create an empty GitHub repository, authenticate with SSH or HTTPS, and push the Session 1 repo.

### Commands

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git remote add origin "$REPOSITORY_URL"
git push -u origin main
git pull --ff-only
git status
```

### Verify your result

> **Check.** Check `git remote -v`, then use `git branch -vv` to confirm `main` tracks `origin/main`. Compare the latest local commit with GitHub.

## Session 3 · Branching, stashing and rollback

### Points to remember

- **History operations.** Merge joins histories. Rebase rewrites commits. Cherry-pick reapplies one commit. Revert records an inverse commit. Restore edits files or the index. Reset moves a branch when given a commit.
- A rebase replays commits on a new base and can change their IDs. A merge preserves the original commits and may add a merge commit. If both edit the same part of a file, resolve the conflict markers and stage the result.
- `git revert HEAD` adds a commit that reverses the latest commit. `git reset --soft HEAD~1` moves the branch while preserving staged changes. `git restore --staged FILE` clears the staged version while preserving working edits.

### Choose a Git command

| Goal | Command |
| --- | --- |
| Undo a shared commit with an inverse commit | `git revert` |
| Move a private branch to an earlier commit | `git reset` |
| Discard working-file changes or unstage a file | `git restore` with the relevant option |
| Copy a specific commit onto the current branch | `git cherry-pick` |

### Lab steps

1. Work on a disposable branch.
2. Make a change, stash it, restore it, then commit.
3. Rebase onto main and practice resolving a conflict by editing, staging and continuing.
4. Use revert for a shared commit and try reset --soft only on a private scratch branch.

### Commands

```bash
git switch -c lab/branching
printf 'branch practice\n' >> README.md
git stash push -m lab
git stash pop
git add README.md && git commit -m 'Practice branching'
git rebase main
# git add README.md && git rebase --continue
# git cherry-pick <commit>
# git restore --staged README.md
# git reset --soft HEAD~1
git revert HEAD
```

### Verify your result

> **Check.** Inspect `git log --graph --oneline --all`. After the revert, use `git show HEAD` to confirm the inverse change appears as a new commit.

## Session 4 · Docker basics

### Points to remember

- **Runtime isolation.** VMs virtualize hardware. Containers isolate processes and share an OS kernel. Kubernetes uses a CRI-compatible runtime. Monoliths ship together while microservices have independently deployable components.
- An image contains application files and runtime dependencies as layers. When Docker creates a container, it adds a writable layer and starts a process. That process determines whether the container stays running.
- A port mapping has a host side and a container side. `127.0.0.1:8080:80` makes container port 80 available only through the host loopback address on port 8080.

### Lab steps

1. Install Docker Desktop or Docker Engine on the lab host.
2. Start Docker, verify server access, pull an image, run a container, inspect logs and remove it.

### Commands

```bash
docker version
docker pull nginx:alpine
docker run -d --name iit-web -p 127.0.0.1:8080:80 nginx:alpine
docker ps
curl -fsS http://localhost:8080/
docker logs iit-web
docker rm -f iit-web
```

### Verify your result

> **Check.** Confirm `docker ps` shows the port mapping and `curl` returns an Nginx page. If a container immediately exits, inspect `docker ps -a` and its logs.

## Session 5 · Docker images, registries, network and storage

### Points to remember

- **Repeatable images.** A Dockerfile provides a repeatable build. docker commit captures a container change for experimentation. Bridge networks provide service-name lookup on user-defined networks. host shares networking where supported and none isolates networking. Volumes are Docker-managed and bind mounts use host paths.
- A registry stores repositories, each with versions identified by tags or digests. Use a build context containing only required project files, and exclude local credentials and generated output with `.dockerignore`.
- A bind mount exposes a host file or directory. A named volume is managed separately from a container and can survive container replacement. A read-only bind mount limits writes through that container mount.

### Lab steps

1. Create index.html and a Dockerfile using FROM nginx:alpine and COPY index.html /usr/share/nginx/html/index.html on separate lines.
2. Build, test on a dedicated network and push after authenticating.
3. Try a named volume and a read-only bind mount.

### Commands

```bash
docker build -t iit-web:1 .
docker network create iit-net
docker run -d --name iit-web --network iit-net -p 127.0.0.1:8080:80 iit-web:1
docker run --rm --network iit-net busybox wget -qO- http://iit-web
docker volume create iit-data
docker run --rm -v iit-data:/data busybox ls /data
docker run --rm -v "$PWD:/src:ro" busybox ls /src
docker login
docker tag iit-web:1 "$DOCKERHUB_USER/iit-web:1"
docker push "$DOCKERHUB_USER/iit-web:1"
docker rm -f iit-web
docker network rm iit-net
docker volume rm iit-data
```

### Verify your result

> **Check.** Check that the user-defined network resolves `iit-web`, verify the tag in Docker Hub, and try recreating a container with the same named volume to check persistence.

## Session 6 · Docker Compose

### Points to remember

- **Multi-container services.** Compose defines multiple services and creates a default shared network. Services resolve each other by service name.
- A service in `compose.yaml` describes how to build or pull an image and run its containers. Compose gives services in one project a shared default network. Projects may declare additional networks for backend separation.
- Profiles enable optional services. Here `probe` runs on demand and requests the `web` service by its internal DNS name on port 80. The host port is for access from the host.

### Compose service discovery

The host reaches Nginx through the published port. The probe reaches the same service by its Compose DNS name on the project network.

```mermaid
flowchart TD
  Browser["Host browser"] -->|localhost:8080| Port["Published port mapping"]
  Port --> Web["web · Nginx port 80"]
  subgraph Network["Compose project network"]
    Probe["probe · BusyBox"] -->|http://web| Web
  end
```

### Lab steps

1. Save the YAML block as compose.yaml alongside the Session 5 Dockerfile.
2. Run docker compose config, docker compose up -d --build, docker compose ps, docker compose run --rm probe, then docker compose down.

### Configuration

```yaml
services:
  web:
    build: .
    ports:
      - '127.0.0.1:8080:80'
  probe:
    image: busybox
    profiles: [test]
    command: [wget, -qO-, 'http://web']
```

### Verify your result

> **Check.** `docker compose config` should resolve to two service definitions. The probe should print the same page you see at `http://localhost:8080`.

## Session 7 · Kubernetes architecture

### Points to remember

- **Cluster components.** The API server exposes the API, etcd stores state, the scheduler assigns Pods, and controllers reconcile desired state. Kubelet and a runtime run workloads on nodes. Services provide discovery. ConfigMaps and Secrets configure workloads.
- Kubernetes clients submit desired state to the API. The scheduler finds a suitable node for a pending Pod, and kubelet works with the container runtime to start it. Controllers continually reconcile observed state with requested state.
- A Pod groups containers that share networking. A Deployment manages replicated Pods through ReplicaSets. A Service provides a stable endpoint, and ConfigMaps and Secrets inject configuration. Base64 representation alone does not encrypt a Secret.

### Kubernetes control plane and workers

The API server is the entry point for clients, the scheduler, controllers, and kubelet. On a worker, kubelet uses the container runtime to start and manage the containers in assigned Pods.

```mermaid
flowchart TD
  CLI["kubectl"] --> API["API server"]
  subgraph CP["Control plane"]
    API <--> Etcd["etcd"]
    Scheduler["Scheduler"] --> API
    Controllers["Controllers"] --> API
  end
  subgraph Node["Worker node"]
    Kubelet["Kubelet"] --> Runtime["CRI runtime"]
    Runtime --> Pods["Pod containers"]
  end
  Kubelet <--> API
```

### Lab steps

1. Use a working local cluster.
2. Compare nodes, namespaces and objects, then inspect the API schema for Deployments and Services.

### Commands

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods,services,deployments,configmaps,secrets -A
kubectl explain deployment.spec
kubectl explain service.spec
```

### Verify your result

> **Check.** Use `kubectl get nodes` to check Ready status, then use `kubectl explain` to map the Deployment selector and Pod template fields.

## Session 8 · Kubernetes tools, Pods and Services

### Points to remember

- **Cluster setup and exposure.** Minikube is suited to local practice. kubeadm bootstraps a multi-node cluster. CRI-O provides the runtime. Services select Pods and publish EndpointSlices.
- `kubeadm` bootstraps the control plane and joins nodes. `kubelet` runs on every node and `kubectl` is the client. The CNI configures Pod networking, and the CRI runtime starts the containers.
- A ClusterIP Service stays internal. NodePort exposes a port on cluster nodes. LoadBalancer depends on a provider implementation. Service selectors control which ready Pod addresses appear in EndpointSlices.

### Service types

| Type | Access path |
| --- | --- |
| `ClusterIP` | Cluster-internal endpoint |
| `NodePort` | Port on each node |
| `LoadBalancer` | External endpoint when the platform provides a load balancer |

### Lab steps

1. On dedicated Linux hosts, prepare kernel networking and swap settings, install compatible CRI-O and Kubernetes packages, start CRI-O, initialize the control plane with a Pod CIDR matching your CNI, configure kubeconfig, install the CNI, and run the generated join command on workers.
2. Once nodes are Ready, create and expose a Pod.
3. Try NodePort or a platform-supported LoadBalancer after testing ClusterIP.

### Commands

```bash
# Control plane after package and host preparation
sudo systemctl enable --now crio
sudo kubeadm init --pod-network-cidr="$POD_CIDR"
mkdir -p "$HOME/.kube"
sudo install -o "$(id -u)" -g "$(id -g)" -m 600 /etc/kubernetes/admin.conf "$HOME/.kube/config"
kubectl apply -f "$CNI_MANIFEST"
kubectl get nodes
kubectl run iit-web --image=nginx:alpine --labels=app=iit-web
kubectl expose pod iit-web --port=80
kubectl get pods,svc,endpointslices
kubectl port-forward svc/iit-web 8080:80
```

### Verify your result

> **Check.** Confirm the node is Ready, the Pod is Running, and the Service has a populated EndpointSlice. In another terminal, request `http://localhost:8080` during the port-forward.

## Session 9 · Deployments, Ingress and CoreDNS

### Points to remember

- **Workload controllers.** Deployments own ReplicaSets and support rolling updates. StatefulSets provide stable identity. Ingress requires a controller. CoreDNS resolves Service names within the cluster.
- Scaling a Deployment changes replicas. Updating the Pod template creates a new ReplicaSet and rollout. Readiness determines when updated Pods can accept Service traffic.
- Ingress needs a reachable controller that implements the rules. The controller routes HTTP to Services based on host and path. CoreDNS separately resolves names such as `iit-app.default.svc.cluster.local` within the cluster.

### Ingress and workload traffic

The Ingress resource configures the controller’s routing rules. Client traffic goes through the controller and Service to ready Pods. CoreDNS handles the separate path for internal Service name lookups.

```mermaid
flowchart TD
  Client["HTTP client"] --> Controller["Ingress controller"]
  Rules["Ingress resource"] -.->|host and path rules| Controller
  Controller --> Service["ClusterIP Service"]
  Service --> Pods["Ready Pods"]
  App["In-cluster client"] --> DNS["CoreDNS"]
  DNS -.->|returns Service address| App
  App --> Service
```

### Lab steps

1. Use a cluster with an Ingress controller.
2. Create a Deployment and Service, roll out a validated image, and test a rollback.
3. Add networking.k8s.io/v1 Ingress with your installed ingressClassName and a host or path rule targeting Service port 80.
4. Test the controller endpoint using the rule’s Host header.

### Commands

```bash
kubectl create deployment iit-app --image=nginx:alpine --replicas=2
kubectl expose deployment iit-app --port=80
kubectl set image deployment/iit-app "nginx=$VALIDATED_IMAGE"
kubectl rollout status deployment/iit-app
kubectl rollout undo deployment/iit-app
kubectl get rs,ingress
kubectl run dns-test --rm -i --restart=Never --image=busybox -- nslookup iit-app
```

### Verify your result

> **Check.** Inspect the rollout revision and ReplicaSets, then query the Service from the DNS test Pod. Send the Ingress rule’s host header to the controller and check the expected backend response.

## Session 10 · Amazon ECR

### Points to remember

- **Image registry.** ECR is a container registry. Registry authentication is regional and temporary. Image tags identify versions while digests identify exact content.
- An ECR image URI includes AWS account ID, Region, repository name and tag. Docker authenticates to that exact registry using a short-lived password from the AWS CLI.
- A build on an ARM laptop can target amd64 for an x86 worker group. Multi-architecture builds publish a manifest that lets compatible clients select a platform image.

### Lab steps

1. Create a private repository, authenticate, build and push an image, then verify the tag.
2. Use the worker architecture when building the image.

### Commands

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY="$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
aws ecr create-repository --repository-name iit-web --region "$AWS_REGION"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$REGISTRY"
docker build --platform linux/amd64 -t "$REGISTRY/iit-web:1" .
docker push "$REGISTRY/iit-web:1"
aws ecr describe-images --repository-name iit-web --region "$AWS_REGION"
```

### Verify your result

> **Check.** Check `describe-images` for the intended tag and digest. If push is denied, verify the account and Region, registry login, repository URI and IAM permissions.

## Session 11 · ECR images in EKS

### Points to remember

- **Managed Kubernetes.** EKS manages the Kubernetes control plane. Managed node groups provide compute. ECR pulls use node role permissions for EC2 nodes.
- The kubeconfig entry identifies the EKS endpoint and uses AWS credentials to get a client token. Cluster access controls decide which AWS identities can operate Kubernetes resources.
- The kubelet pulls an ECR image before the Pod runs. For EC2 nodes, check the node IAM role and network path. Workload IAM credentials used inside a running Pod serve a different purpose.

### Image publishing and pulls from EKS

The build host publishes a versioned image to ECR. The EC2 worker node uses its node role to pull the referenced image before starting the workload.

```mermaid
flowchart TD
  Build["Docker build host"] -->|push tagged image| ECR["Private ECR repository"]
  CLI["kubectl"] --> API["EKS control plane"]
  API -->|Pod assigned to node| Worker["EC2 worker node"]
  Worker -->|pull using node role| ECR
  Worker --> Pod["Application Pod"]
```

### Lab steps

1. Create a lab cluster and managed node group using eksctl.
2. Ensure the node role can pull from ECR and the nodes have network access to the registry.
3. Set kubeconfig, deploy the Session 10 image, and inspect events if the pull fails.
4. Keep the cluster for Session 12 or delete it with eksctl when finished.

### Commands

```bash
eksctl create cluster --name iit-eks --region "$AWS_REGION" --managed --node-type t3.medium --nodes 2
aws eks update-kubeconfig --name iit-eks --region "$AWS_REGION"
kubectl get nodes
kubectl create deployment ecr-web --image="$REGISTRY/iit-web:1"
kubectl rollout status deployment/ecr-web
kubectl get events --sort-by=.metadata.creationTimestamp
# After Session 12, clean up the cluster and node group
# eksctl delete cluster --name iit-eks --region "$AWS_REGION" --wait
```

### Verify your result

> **Check.** Check deployment rollout and Pod events. `ErrImagePull` or `ImagePullBackOff` should lead you to the URI, tag, node permissions, connectivity and CPU platform.

## Session 12 · Scheduling controls

### Points to remember

- **Placement rules.** nodeSelector restricts eligible nodes. Tolerations permit scheduling on matching tainted nodes. NoSchedule blocks new unmatched Pods, PreferNoSchedule is advisory, and NoExecute can evict unmatched Pods.
- A namespace scopes names and helps organize lab resources. Labels are key/value metadata. Label selectors match a set of objects or nodes with the stated labels.
- A taint repels Pods that lack a matching toleration. A toleration allows placement on a tainted node, while `nodeSelector` requires a matching label. Using both targets a dedicated node pool.

### Lab steps

1. Use a dedicated lab node, create a namespace, label and taint the node, then deploy the Pod below.
2. Validate the assigned node and remove the Pod, taint and label.
3. Use /etc/os-release on nodes if you need to confirm the host OS.

### Commands

Save as `pod.yaml` before applying it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scheduled-web
  namespace: iit
spec:
  nodeSelector:
    tier: lab
  tolerations:
    - key: dedicated
      operator: Equal
      value: iit
      effect: NoSchedule
  containers:
    - name: nginx
      image: nginx:alpine
```

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl create namespace iit
kubectl label node "$NODE" tier=lab
kubectl taint node "$NODE" dedicated=iit:NoSchedule
kubectl apply -f pod.yaml
kubectl -n iit get pod scheduled-web -o wide
kubectl -n iit delete pod scheduled-web
kubectl taint node "$NODE" dedicated=iit:NoSchedule-
kubectl label node "$NODE" tier-
```

### Verify your result

> **Check.** Check that `scheduled-web` is placed on the labeled node. Remove the toleration in a scratch copy, create a different Pod name, and compare the scheduler events.

## Session 13 · Ansible basics

### Points to remember

- **Agentless configuration.** Ansible normally connects to Linux hosts over SSH and runs modules using remote Python. Inventory groups hosts and ansible.cfg sets project defaults.
- The control host runs Ansible. The inventory names managed hosts and groups, with connection information such as user and host address. Use a local project `ansible.cfg` to set common defaults.
- `ansible.builtin.ping` tests login and module execution. It is an Ansible connectivity check distinct from ICMP. Ad-hoc commands suit one-off checks, while playbooks record repeatable steps.

### Lab steps

1. On the control host install Ansible in a virtual environment.
2. Create inventory.ini with a [web] section and an entry such as web1 ansible_host=YOUR_IP ansible_user=ubuntu.
3. Verify host keys and use your SSH agent or --private-key for authentication.

### Commands

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ansible
ansible --version
ansible-inventory -i inventory.ini --graph
ansible web -i inventory.ini -m ansible.builtin.ping
ansible web -i inventory.ini -a 'uptime'
```

### Verify your result

> **Check.** Expect `pong` from the lab host. For an unreachable result, test SSH and verify the inventory user, host key, and remote Python.

## Session 14 · Ansible playbooks

### Points to remember

- **Declarative tasks.** Tasks run modules with declared parameters. Idempotent modules converge on desired state. Cloud provisioning requires the appropriate collection, SDK and credentials.
- A play targets one or more host groups and defines tasks. Modules such as `apt` and `service` report whether they changed a resource, so the recap helps test convergence.
- `become: true` elevates tasks that install software and manage services. Scope the inventory to lab hosts. Provisioning cloud resources also needs its collection and cloud API identity.

### Lab steps

1. Save the playbook as web.yml and target Ubuntu lab hosts from the previous session.
2. Run ansible-playbook -i inventory.ini --syntax-check web.yml and ansible-playbook -i inventory.ini web.yml.
3. Run it again and check changed counts.

### Configuration

```yaml
- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600
    - name: Enable and start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

### Verify your result

> **Check.** Syntax-check the playbook, run it twice, and compare the recap. With the same state and a fresh package cache the second run should normally show zero changes.

## Session 15 · Ansible roles and variables

### Points to remember

- **Reusable roles.** Roles package tasks, handlers, defaults, files and templates. Notify handlers when configuration changes. Keep secrets in Ansible Vault or an approved credential store.
- Roles move tasks and variables into reusable directories. Defaults are easy to override. Handlers run when a task reports a change and sends a notification, which avoids needless restarts.
- Files can be copied as-is. Jinja templates render variables into files such as HTML or server configuration. Role variables can come from inventory or explicitly provided values.

### Lab steps

1. Initialize roles/web, move installation tasks into tasks/main.yml and define a page title in defaults/main.yml.
2. Render templates/index.html.j2 with ansible.builtin.template.
3. Add a handler for configuration changes and reference web under roles in the playbook.

### Commands

```bash
mkdir -p roles
ansible-galaxy role init roles/web
ansible-playbook -i inventory.ini --syntax-check site.yml
ansible-playbook -i inventory.ini site.yml -e 'page_title=IIT'
```

### Verify your result

> **Check.** Run the role twice with the same title and confirm no page replacement on the second run. Change the title and confirm the page changes.

## Session 16 · Terraform and IaC

### Points to remember

- **Infrastructure as code.** Terraform uses declarative configuration and provider plugins. CloudFormation focuses on AWS. Ansible commonly configures hosts after provisioning.
- Infrastructure as code captures infrastructure intent in versioned files. Reviewing a plan lets a team see the effects of a proposed change before applying it.
- Terraform providers translate resource definitions into API requests. The CLI handles the workflow, while provider credentials and permissions determine where it can act.

### Lab steps

1. Install the official Terraform CLI for Linux, macOS or Windows and add it to PATH.
2. On macOS with Homebrew use brew tap hashicorp/tap and brew install hashicorp/tap/terraform.
3. Authenticate to the selected sandbox cloud.

### Commands

```bash
terraform version
aws sts get-caller-identity
# For Azure or GCP labs, verify with az account show or gcloud auth list.
```

### Verify your result

> **Check.** Check `terraform version` and the current cloud identity from the same terminal that will run Terraform. Confirm it is the intended training account or project.

## Session 17 · Terraform providers and workflow

### Points to remember

- **Provider workflow.** Provider plugins manage specific APIs. init downloads providers, plan previews changes, apply reconciles infrastructure and destroy removes managed resources.
- `terraform init` prepares the working directory and providers. `validate` checks configuration structure. `plan` compares desired configuration with state and the real resources, and `apply` carries out proposed changes.
- A saved plan captures a specific run and may include sensitive values. The example uses `terraform_data` so learners can observe state changes without a cloud API or resource charges.

### Lab steps

1. Save the HCL below as main.tf in a new directory.
2. Run terraform init, terraform fmt, terraform validate and terraform plan -out=lab.tfplan.
3. Review it, run terraform apply lab.tfplan, then review terraform plan -destroy before terraform destroy.
4. The built-in provider keeps this first exercise local.
5. AWS, Azure and Google Cloud examples use hashicorp/aws, hashicorp/azurerm and hashicorp/google.

### Configuration

```hcl
resource "terraform_data" "iit" {
  input = "IIT Terraform lab"
}

output "lab_value" {
  value = terraform_data.iit.output
}
```

### Verify your result

> **Check.** After applying, check `terraform output lab_value` and `terraform state list`. After destroying, verify the example resource is gone from state.

## Session 18 · Terraform variables, outputs and state

### Points to remember

- **State and collaboration.** State maps resources to deployed objects and may contain secrets. Remote backends enable sharing and locking where configured. Commit the provider lockfile and keep state, plans and secrets out of Git.
- Input variables accept parameters and can declare types and validation. Outputs publish values for other components or operators. Divide reusable code into modules with descriptive inputs and outputs.
- State links resource addresses to real identities. Remote storage supports shared workflows. Locking prevents concurrent writes where the backend supports it. Restrict access and enable versioning for recovery.

### Lab steps

1. Add a variable course of type string with default "IIT" to main.tf and change the terraform_data input to var.course.
2. Apply and use terraform output.
3. For collaboration configure an existing versioned, restricted S3 backend with use_lockfile = true, then follow the migration prompts.
4. Never migrate state during an active apply.

### Commands

```bash
terraform fmt -check
terraform validate
terraform plan -var='course=IIT'
terraform output
# After configuring and checking the remote backend
terraform init -migrate-state
```

### Verify your result

> **Check.** Check the output after changing `course`. For a remote backend, verify the state is readable by the intended operators and check that a lab plan can acquire its lock.

## Session 19 · Maven

### Points to remember

- **Build lifecycle.** The POM defines dependencies, plugins and build metadata. The default lifecycle includes compile, test, package and verify. clean and site are separate lifecycles.
- `pom.xml` declares coordinates, dependencies and plugins. Maven downloads artifacts into its local repository and writes build output under `target`. Standard source paths let tools locate production and test code.
- A lifecycle phase runs earlier phases in order. `test` runs tests, `package` creates the artifact, and `verify` runs checks configured through that phase. `clean` removes earlier output.

### Lab steps

1. Install a supported JDK and Maven.
2. Generate a sample Java project, inspect src/main/java and src/test/java, then build and verify the JAR in target.
3. Maven uses XML and conventions while Gradle uses build scripts and Ant uses explicit targets.

### Commands

```bash
java -version
mvn -version
mvn -B archetype:generate -DgroupId=edu.iit -DartifactId=hello -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
cd hello
mvn clean verify
ls target/*.jar
```

### Verify your result

> **Check.** Confirm `BUILD SUCCESS` and a JAR in `target`. Read the test summary to verify tests actually ran.

## Session 20 · SonarQube

### Points to remember

- **Quality gates.** SonarQube reports bugs, security findings and maintainability issues. A quality gate applies thresholds. Store tokens in a secret store.
- The scanner sends analyzed source measurements to the server. Quality profiles define analysis rules. A quality gate checks conditions that can determine whether a pipeline passes.
- Repeated analysis under the same project key tracks changes. Review findings in context and use a separate demo token scoped to the project.

### Lab steps

1. Run the lab container locally on a supported host.
2. Open localhost:9000, change the initial password, create a local project and generate a token.
3. Export SONAR_TOKEN in your shell without adding it to Git.
4. From the Session 19 project run the scanner and inspect the quality gate.

### Commands

```bash
docker run -d --name iit-sonar -p 127.0.0.1:9000:9000 sonarqube:community
docker logs -f iit-sonar
# In a second terminal from the Maven project
mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=iit-lab -Dsonar.qualitygate.wait=true
# After the lab
docker rm -f iit-sonar
```

### Verify your result

> **Check.** Check that analysis appears under `iit-lab` and compare the command exit status with the displayed quality gate result.

## Session 21 · Prometheus and Grafana

### Points to remember

- **Metrics and visualization.** Prometheus scrapes time-series metrics. Grafana queries them and renders panels. The up metric shows scrape health.
- Prometheus pulls metrics from scrape targets. Labels identify instances and dimensions. PromQL filters and aggregates the resulting time series.
- Grafana queries the data source from its own server context. Containers on the same Docker network can use container names for addressing. `up=1` means that the last scrape succeeded.

### Metrics collection and dashboards

Prometheus scrapes each target on its configured interval. Grafana queries Prometheus when rendering dashboard panels.

```mermaid
flowchart TD
  Prom["Prometheus"] -->|scrape| Exporter["Node exporter"]
  Prom -->|self-scrape| Metrics["Prometheus metrics endpoint"]
  Grafana["Grafana"] -->|PromQL query| Prom
  Reader["Dashboard viewer"] --> Grafana
```

### Lab steps

1. Start the tools on the same Docker network.
2. Use Prometheus’s bundled self-scrape configuration and verify /targets.
3. Set the Grafana Prometheus data source to http://iit-prom:9090, create a panel for up, then add a sample node_exporter target to a mounted prometheus.yml and verify it becomes UP.

### Commands

```bash
docker network create iit-monitor
docker run -d --name iit-prom --network iit-monitor -p 127.0.0.1:9090:9090 prom/prometheus
docker run -d --name iit-grafana --network iit-monitor -p 127.0.0.1:3000:3000 grafana/grafana
curl -fsSG http://localhost:9090/api/v1/query --data-urlencode 'query=up'
# After the lab
docker rm -f iit-prom iit-grafana
docker network rm iit-monitor
```

### Verify your result

> **Check.** Check Prometheus `/targets`, query `up`, and compare the labels with the Grafana panel. An empty result calls for checking target status, time range and query labels.

## Session 22 · Jenkins installation and dashboard

### Points to remember

- **Controllers and agents.** Jenkins controllers schedule builds and agents execute them. A job defines work, a build is one execution, and a pipeline versions the steps.
- Jenkins can run builds on agents selected by labels. Agents need the runtime and CLI dependencies used by the job. Build history and console logs help trace changes and failures.
- The persistent Jenkins volume stores configuration and history. The initial admin password unlocks setup. Use your configured admin account after initialization.

### Lab steps

1. Run a local controller, unlock it using the initial password, install suggested plugins, create an admin user, and review Manage Jenkins and Build History.
2. Use a lab agent with the required tools for later jobs.

### Commands

```bash
docker volume create iit-jenkins
docker run -d --name iit-jenkins -p 127.0.0.1:8080:8080 -v iit-jenkins:/var/jenkins_home jenkins/jenkins:lts
docker exec iit-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### Verify your result

> **Check.** Open the Jenkins dashboard, confirm the controller is online, and check that an agent with the expected tools is connected before assigning a job.

## Session 23 · Jenkins freestyle jobs and webhooks

### Points to remember

- **Jobs and integrations.** Plugins add SCM integration and build steps. GitHub webhooks notify a reachable Jenkins endpoint. A loopback-only controller requires a separately configured reachable HTTPS endpoint for webhook delivery.
- Freestyle jobs combine SCM checkout, triggers and build steps through the UI. Git plugins clone the repository into a workspace. Webhook integrations respond to events such as a push.
- A webhook requires network reachability and appropriate endpoint configuration. Use GitHub’s delivery history to distinguish requests that never reached Jenkins from events that did not match the job.

### GitHub push to Jenkins build

A push delivers a webhook to the controller. Jenkins schedules the build, and the agent checks out the selected revision and runs the job.

```mermaid
sequenceDiagram
  participant GH as GitHub
  participant J as Jenkins controller
  participant A as Build agent
  GH->>J: Deliver push webhook
  J->>A: Assign build
  A->>GH: Fetch source revision
  GH-->>A: Return source
  A-->>J: Report result and logs
```

### Lab steps

1. Create a Freestyle project, set Git SCM to your repository and branch, and use Jenkins Credentials if authentication is required.
2. Add an Execute shell step, click Build Now, then inspect Console Output.
3. With the GitHub plugin enabled and HTTPS configured, set a push webhook to /github-webhook/ and test its delivery.

### Commands

```bash
git rev-parse --short HEAD
printf 'Jenkins build %s\n' "$BUILD_NUMBER"
ls -la
```

### Verify your result

> **Check.** Check the console for the Git commit and build number. Push a controlled change and verify the delivery status and corresponding Jenkins build.

## Session 24 · Jenkins pipelines and credentials

### Points to remember

- **Pipeline syntax.** Declarative pipelines use pipeline, stages and steps. Scripted pipelines use Groovy flow. Build Now, cron, pollSCM and webhooks are different triggers. Bind credentials only where needed.
- Pipeline as code keeps the build stages with the repository. Declarative syntax defines stages and agent placement. Scripted syntax uses Groovy for control flow.
- A scheduled build initiates at configured times, SCM polling checks for changes on a schedule, and webhooks notify on events. Jenkins Credentials bindings expose scoped secrets during a step.

### Lab steps

1. Create a Pipeline job from SCM with the following Jenkinsfile.
2. Start manually then test a cron or webhook trigger.
3. For authenticated stages use withCredentials with the matching Jenkins credential type and avoid printing secrets.

### Configuration

```groovy
pipeline {
  agent any
  stages {
    stage('Verify') {
      steps {
        sh 'git log -1 --oneline'
        sh 'test -f README.md'
      }
    }
  }
}
```

### Verify your result

> **Check.** Check Stage View and Console Output for the verified commit. Trigger the job after a test commit and verify that the newly checked-out revision appears in the logs.
