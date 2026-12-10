# DevOps

[Course index](../README.md)

Use a separate sandbox repository and disposable hosts. Verify the target cluster with `kubectl config current-context` before Kubernetes commands. For version-specific installation, use the upstream requirements for your OS and chosen release.

## Session 1 · DevOps and version control

### Points to remember

DevOps connects development and operations through shared delivery, feedback and ownership. Git is distributed version control. CI, IaC, orchestration and monitoring support different stages.

### Lab steps

Configure your Git identity as shown in Session 2, then initialize a lab repository, commit a file, and use the log to trace changes.

### Commands

```bash
mkdir iit-git && cd iit-git
git init -b main
printf 'IIT lab\n' > README.md
git add README.md
git commit -m 'Start lab'
git log --oneline
```

## Session 2 · Git basics and GitHub

### Points to remember

The working tree, staging area, local commits and remote refs are distinct. Keep credentials outside the repository.

### Lab steps

Install Git for Windows or use your Linux package manager. Configure identity, create an empty GitHub repository, authenticate with SSH or HTTPS, and push the Session 1 repo.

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

## Session 3 · Branching, stashing and rollback

### Points to remember

Merge joins histories. Rebase rewrites commits. Cherry-pick reapplies one commit. Revert records an inverse commit. Restore edits files or the index. Reset moves a branch when given a commit.

### Lab steps

Work on a disposable branch. Make a change, stash it, restore it, then commit. Rebase onto main and practice resolving a conflict by editing, staging and continuing. Use revert for a shared commit and try reset --soft only on a private scratch branch.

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

## Session 4 · Docker basics

### Points to remember

VMs virtualize hardware. Containers isolate processes and share an OS kernel. Kubernetes uses a CRI-compatible runtime. Monoliths ship together while microservices have independently deployable components.

### Lab steps

Install Docker Desktop or Docker Engine on the lab host. Start Docker, verify server access, pull an image, run a container, inspect logs and remove it.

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

## Session 5 · Docker images, registries, network and storage

### Points to remember

A Dockerfile provides a repeatable build. docker commit captures a container change for experimentation. Bridge networks provide service-name lookup on user-defined networks. host shares networking where supported and none isolates networking. Volumes are Docker-managed and bind mounts use host paths.

### Lab steps

Create index.html and a Dockerfile using FROM nginx:alpine and COPY index.html /usr/share/nginx/html/index.html on separate lines. Build, test on a dedicated network and push after authenticating. Try a named volume and a read-only bind mount.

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

## Session 6 · Docker Compose

### Points to remember

Compose defines multiple services and creates a default shared network. Services resolve each other by service name.

### Lab steps

Save the YAML block as compose.yaml alongside the Session 5 Dockerfile. Run docker compose config, docker compose up -d --build, docker compose ps, docker compose run --rm probe, then docker compose down.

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

## Session 7 · Kubernetes architecture

### Points to remember

The API server exposes the API, etcd stores state, the scheduler assigns Pods, and controllers reconcile desired state. Kubelet and a runtime run workloads on nodes. Services provide discovery. ConfigMaps and Secrets configure workloads.

### Lab steps

Use a working local cluster. Compare nodes, namespaces and objects, then inspect the API schema for Deployments and Services.

### Commands

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods,services,deployments,configmaps,secrets -A
kubectl explain deployment.spec
kubectl explain service.spec
```

## Session 8 · Kubernetes tools, Pods and Services

### Points to remember

Minikube is suited to local practice. kubeadm bootstraps a multi-node cluster. CRI-O provides the runtime. Services select Pods and publish EndpointSlices.

### Lab steps

On dedicated Linux hosts, prepare kernel networking and swap settings, install compatible CRI-O and Kubernetes packages, start CRI-O, initialize the control plane with a Pod CIDR matching your CNI, configure kubeconfig, install the CNI, and run the generated join command on workers. Once nodes are Ready, create and expose a Pod. Try NodePort or a platform-supported LoadBalancer after testing ClusterIP.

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

## Session 9 · Deployments, Ingress and CoreDNS

### Points to remember

Deployments own ReplicaSets and support rolling updates. StatefulSets provide stable identity. Ingress requires a controller. CoreDNS resolves Service names within the cluster.

### Lab steps

Use a cluster with an Ingress controller. Create a Deployment and Service, roll out a validated image, and test a rollback. Add networking.k8s.io/v1 Ingress with your installed ingressClassName and a host or path rule targeting Service port 80. Test the controller endpoint using the rule’s Host header.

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

## Session 10 · Amazon ECR

### Points to remember

ECR is a container registry. Registry authentication is regional and temporary. Image tags identify versions while digests identify exact content.

### Lab steps

Create a private repository, authenticate, build and push an image, then verify the tag. Use the worker architecture when building the image.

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

## Session 11 · ECR images in EKS

### Points to remember

EKS manages the Kubernetes control plane. Managed node groups provide compute. ECR pulls use node role permissions for EC2 nodes.

### Lab steps

Create a lab cluster and managed node group using eksctl. Ensure the node role can pull from ECR and the nodes have network access to the registry. Set kubeconfig, deploy the Session 10 image, and inspect events if the pull fails. Keep the cluster for Session 12 or delete it with eksctl when finished.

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

## Session 12 · Scheduling controls

### Points to remember

nodeSelector restricts eligible nodes. Tolerations permit scheduling on matching tainted nodes. NoSchedule blocks new unmatched Pods, PreferNoSchedule is advisory, and NoExecute can evict unmatched Pods.

### Lab steps

Use a dedicated lab node, create a namespace, label and taint the node, then deploy the Pod below. Validate the assigned node and remove the Pod, taint and label. Use /etc/os-release on nodes if you need to confirm the host OS.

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

## Session 13 · Ansible basics

### Points to remember

Ansible normally connects to Linux hosts over SSH and runs modules using remote Python. Inventory groups hosts and ansible.cfg sets project defaults.

### Lab steps

On the control host install Ansible in a virtual environment. Create inventory.ini with a [web] section and an entry such as web1 ansible_host=YOUR_IP ansible_user=ubuntu. Verify host keys and use your SSH agent or --private-key for authentication.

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

## Session 14 · Ansible playbooks

### Points to remember

Tasks run modules with declared parameters. Idempotent modules converge on desired state. Cloud provisioning requires the appropriate collection, SDK and credentials.

### Lab steps

Save the playbook as web.yml and target Ubuntu lab hosts from the previous session. Run ansible-playbook -i inventory.ini --syntax-check web.yml and ansible-playbook -i inventory.ini web.yml. Run it again and check changed counts.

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

## Session 15 · Ansible roles and variables

### Points to remember

Roles package tasks, handlers, defaults, files and templates. Notify handlers when configuration changes. Keep secrets in Ansible Vault or an approved credential store.

### Lab steps

Initialize roles/web, move installation tasks into tasks/main.yml and define a page title in defaults/main.yml. Render templates/index.html.j2 with ansible.builtin.template. Add a handler for configuration changes and reference web under roles in the playbook.

### Commands

```bash
mkdir -p roles
ansible-galaxy role init roles/web
ansible-playbook -i inventory.ini --syntax-check site.yml
ansible-playbook -i inventory.ini site.yml -e 'page_title=IIT'
```

## Session 16 · Terraform and IaC

### Points to remember

Terraform uses declarative configuration and provider plugins. CloudFormation focuses on AWS. Ansible commonly configures hosts after provisioning.

### Lab steps

Install the official Terraform CLI for Linux, macOS or Windows and add it to PATH. On macOS with Homebrew use brew tap hashicorp/tap and brew install hashicorp/tap/terraform. Authenticate to the selected sandbox cloud.

### Commands

```bash
terraform version
aws sts get-caller-identity
# For Azure or GCP labs, verify with az account show or gcloud auth list.
```

## Session 17 · Terraform providers and workflow

### Points to remember

Provider plugins manage specific APIs. init downloads providers, plan previews changes, apply reconciles infrastructure and destroy removes managed resources.

### Lab steps

Save the HCL below as main.tf in a new directory. Run terraform init, terraform fmt, terraform validate and terraform plan -out=lab.tfplan. Review it, run terraform apply lab.tfplan, then review terraform plan -destroy before terraform destroy. The built-in provider keeps this first exercise local. AWS, Azure and Google Cloud examples use hashicorp/aws, hashicorp/azurerm and hashicorp/google.

### Configuration

```hcl
resource "terraform_data" "iit" {
  input = "IIT Terraform lab"
}

output "lab_value" {
  value = terraform_data.iit.output
}
```

## Session 18 · Terraform variables, outputs and state

### Points to remember

State maps resources to deployed objects and may contain secrets. Remote backends enable sharing and locking where configured. Commit the provider lockfile and keep state, plans and secrets out of Git.

### Lab steps

Add a variable course of type string with default "IIT" to main.tf and change the terraform_data input to var.course. Apply and use terraform output. For collaboration configure an existing versioned, restricted S3 backend with use_lockfile = true, then follow the migration prompts. Never migrate state during an active apply.

### Commands

```bash
terraform fmt -check
terraform validate
terraform plan -var='course=IIT'
terraform output
# After configuring and checking the remote backend
terraform init -migrate-state
```

## Session 19 · Maven

### Points to remember

The POM defines dependencies, plugins and build metadata. The default lifecycle includes compile, test, package and verify. clean and site are separate lifecycles.

### Lab steps

Install a supported JDK and Maven. Generate a sample Java project, inspect src/main/java and src/test/java, then build and verify the JAR in target. Maven uses XML and conventions while Gradle uses build scripts and Ant uses explicit targets.

### Commands

```bash
java -version
mvn -version
mvn -B archetype:generate -DgroupId=edu.iit -DartifactId=hello -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
cd hello
mvn clean verify
ls target/*.jar
```

## Session 20 · SonarQube

### Points to remember

SonarQube reports bugs, security findings and maintainability issues. A quality gate applies thresholds. Store tokens in a secret store.

### Lab steps

Run the lab container locally on a supported host. Open localhost:9000, change the initial password, create a local project and generate a token. Export SONAR_TOKEN in your shell without adding it to Git. From the Session 19 project run the scanner and inspect the quality gate.

### Commands

```bash
docker run -d --name iit-sonar -p 127.0.0.1:9000:9000 sonarqube:community
docker logs -f iit-sonar
# In a second terminal from the Maven project
mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=iit-lab -Dsonar.qualitygate.wait=true
# After the lab
docker rm -f iit-sonar
```

## Session 21 · Prometheus and Grafana

### Points to remember

Prometheus scrapes time-series metrics. Grafana queries them and renders panels. The up metric shows scrape health.

### Lab steps

Start the tools on the same Docker network. Use Prometheus’s bundled self-scrape configuration and verify /targets. Set the Grafana Prometheus data source to http://iit-prom:9090, create a panel for up, then add a sample node_exporter target to a mounted prometheus.yml and verify it becomes UP.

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

## Session 22 · Jenkins installation and dashboard

### Points to remember

Jenkins controllers schedule builds and agents execute them. A job defines work, a build is one execution, and a pipeline versions the steps.

### Lab steps

Run a local controller, unlock it using the initial password, install suggested plugins, create an admin user, and review Manage Jenkins and Build History. Use a lab agent with the required tools for later jobs.

### Commands

```bash
docker volume create iit-jenkins
docker run -d --name iit-jenkins -p 127.0.0.1:8080:8080 -v iit-jenkins:/var/jenkins_home jenkins/jenkins:lts
docker exec iit-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

## Session 23 · Jenkins freestyle jobs and webhooks

### Points to remember

Plugins add SCM integration and build steps. GitHub webhooks notify a reachable Jenkins endpoint. A loopback-only controller requires a separately configured reachable HTTPS endpoint for webhook delivery.

### Lab steps

Create a Freestyle project, set Git SCM to your repository and branch, and use Jenkins Credentials if authentication is required. Add an Execute shell step, click Build Now, then inspect Console Output. With the GitHub plugin enabled and HTTPS configured, set a push webhook to /github-webhook/ and test its delivery.

### Commands

```bash
git rev-parse --short HEAD
printf 'Jenkins build %s\n' "$BUILD_NUMBER"
ls -la
```

## Session 24 · Jenkins pipelines and credentials

### Points to remember

Declarative pipelines use pipeline, stages and steps. Scripted pipelines use Groovy flow. Build Now, cron, pollSCM and webhooks are different triggers. Bind credentials only where needed.

### Lab steps

Create a Pipeline job from SCM with the following Jenkinsfile. Start manually then test a cron or webhook trigger. For authenticated stages use withCredentials with the matching Jenkins credential type and avoid printing secrets.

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
