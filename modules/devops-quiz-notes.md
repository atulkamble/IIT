# DevOps Assessment • Revision notes

**Before you start** — Work through the [24 sessions](devops.md) in a disposable lab. Use Bash and replace example names with your resources. Check the AWS account, region and Kubernetes context before changes. Cloud resources can incur charges.

Enter your **Full Name** and **Email**, then choose one option for each of 60 questions. Each carries one mark. Select **View Results** after submission to review your work.

## 1. DevOps and version control

DevOps brings development and operations together to own releases and reliability. Small changes, automated checks and production feedback make failures easier to isolate. Centralized version control keeps shared history on a server. Git is distributed. A full clone has local history, so you can commit offline. GitHub hosts repositories and reviews.

~~~mermaid
flowchart TD
  A[Commit] --> B[Build and test]
  B --> C{Quality gate passes?}
  C -->|Yes| D[Publish image]
  D --> E[Deploy and monitor]
  E --> F[Review feedback]
  C -->|No| F
  F --> A
~~~

## 2. Git workflow

Install Git for Windows or use your Linux package manager. Verify with `git --version`. Set your author name and email with `git config --global user.name "Lab Student"` and `git config --global user.email student@example.org`. Authentication is separate. Use an authorized SSH key or credential manager.

~~~bash
git clone https://github.com/atulkamble/IIT.git
cd IIT
git switch -c lab
echo "Deployment checklist" > checklist.md
git add checklist.md
git diff --staged
git commit -m "Start deployment checklist"
git log --oneline -3
~~~

For a new project, use `git init` and `git remote add origin URL` with your own empty repository. Check `git remote -v`. Fetch downloads history. Pull also integrates it. Push publishes commits, for example `git push -u origin lab` on your writable remote. Keep secrets out of commits.

## 3. Branches and recovery

A branch points to a commit. Merge integrates another line of work. Rebase replays commits on a new base and changes their IDs. Avoid rebasing shared history. Cherry-pick applies a selected commit. For conflicts, inspect `git status`, edit markers, stage the resolution and continue the operation.

| Situation | Tool | Effect |
| --- | --- | --- |
| Interrupt work | `git stash push -u` then `git stash pop` | Shelve and reapply work including untracked files |
| Unstage a file | `git restore --staged file` | Keep edits in the working tree |
| Undo a published change | `git revert SHA` | Record an inverse commit |
| Rework the last local commit | `git reset --soft HEAD~1` | Move the branch back with changes staged |

Plain `git restore file` can discard unstaged edits. Inspect the diff first.

## 4. Containers and applications

A monolith ships as one unit. Microservices can deploy separately but introduce network dependencies. A VM boots a guest OS. Linux containers isolate processes sharing a Linux kernel. Install Docker Engine or Desktop, start it and check `docker info`. Docker daemon access is powerful.

~~~bash
docker pull nginx:alpine
docker run -d --name web -p 127.0.0.1:8080:80 nginx:alpine
curl http://127.0.0.1:8080
docker ps -a
docker logs web
~~~

The host listens on 8080 and forwards to container port 80. If the port is busy, change the host side.

## 5. Images, networks and storage

An image is a template. A container adds a writable layer. A Dockerfile makes builds repeatable. A manual commit captures layer changes and excludes mounted volume data.

~~~dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
~~~

Build with `docker build -t site:v1 .`. EXPOSE documents the port. Publish it at runtime. Tag with `docker tag site:v1 USER/site:v1`, authenticate and push to your Docker Hub namespace.

A user-defined bridge supports name discovery. Host networking shares the host network on Linux. None isolates external networking. Use a named volume for persistent database files or a read-only bind mount for host configuration. Back up the volume separately.

## 6. Compose

Save as `compose.yaml`. Services on the default project network can use service names as DNS names. From a peer, use `http://web:80`.

~~~yaml
services:
  web:
    build: .
    ports: ["127.0.0.1:8081:80"]
  cache:
    image: redis:alpine
~~~

Validate with `docker compose config`, launch with `docker compose up -d --build`, inspect with `docker compose ps` and `docker compose logs web`. Stop preserves containers. Down removes project containers and ordinary project networks. Avoid deleting volumes containing needed data.

## 7. Kubernetes architecture

Kubernetes reconciles actual state with declared state. The API server receives requests, etcd stores cluster state, controllers reconcile objects and the scheduler selects nodes. Each node's kubelet uses the Container Runtime Interface (CRI) to run Pods through a runtime such as CRI-O. A Pod groups containers sharing networking. Use ConfigMaps for ordinary configuration and Secrets for confidential values. Base64 alone provides no encryption.

## 8. Pods and Services

Minikube offers a local lab. For a kubeadm cluster, prepare compatible runtime and Kubernetes packages, initialize the control plane, configure kubectl, install a compatible network plugin and join workers. Check `kubectl get nodes`.

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
  labels: {app: web}
spec:
  containers:
    - name: web
      image: nginx:alpine
~~~

Run `kubectl apply -f pod.yaml`, then `kubectl describe pod demo` for events. Pending may indicate scheduling issues. Running does not guarantee readiness. ClusterIP provides internal access, NodePort opens a node port and LoadBalancer requests an implementation from the environment. If a Service has no ready backends, compare its selector with `kubectl get pods --show-labels` and inspect EndpointSlices and readiness.

## 9. Rollouts and routing

A Deployment manages ReplicaSets, which maintain Pod counts. A StatefulSet supplies stable identities for stateful workloads. Three replicas with two containers each mean six application containers at steady state.

~~~bash
kubectl create deployment shop --image=nginx:alpine --replicas=3
kubectl expose deployment shop --port=80
kubectl rollout status deployment/shop
~~~

After a faulty template update, check rollout history before `kubectl rollout undo deployment/shop`. CoreDNS resolves Service names. An Ingress controller implements host and path rules.

~~~mermaid
flowchart TD
  A[HTTPS request] --> B[Ingress controller]
  B -->|/shop| C[Shop Service backend]
  B -->|/api| D[API Service backend]
  C --> E[Ready shop Pods]
  D --> F[Ready API Pods]
~~~

## 10. Amazon ECR

ECR stores images. With authorized AWS credentials, set REGISTRY to your account's ECR registry hostname in the same region. Create the private repository once.

~~~bash
aws ecr create-repository --repository-name site --region ap-south-1
aws ecr get-login-password --region ap-south-1 |
  docker login --username AWS --password-stdin "$REGISTRY"
docker tag site:v1 "$REGISTRY/site:v1"
docker push "$REGISTRY/site:v1"
~~~

Check the repository, tag and digest before deploying to ECS or EKS. A digest identifies exact content.

## 11. Amazon EKS

AWS manages the Kubernetes control plane. A managed node group supplies EC2 workers. Configure cluster access and run `aws eks update-kubeconfig --region ap-south-1 --name lab`. Verify `kubectl config current-context`. Reference the full ECR image URI in the Pod. For ImagePullBackOff check events, tag, network connectivity and node role pull permissions. Local Docker login does not grant worker access.

## 12. Scheduling controls

Namespaces scope names. Use `kubectl create namespace lab` and `kubectl get pods -n lab`. Label a lab node with `kubectl label node NODE pool=batch`. A matching nodeSelector requires that label. A toleration permits placement despite a matching taint but does not attract a Pod.

~~~yaml
# Under the Pod spec
nodeSelector: {pool: batch}
tolerations:
  - key: dedicated
    operator: Equal
    value: batch
    effect: NoSchedule
~~~

For unmatched Pods, NoSchedule blocks new placement, PreferNoSchedule discourages it and NoExecute can also evict existing Pods. Remove a lab taint with `kubectl taint nodes NODE dedicated:NoSchedule-`.

## 13. Ansible inventory

Configuration management makes desired settings repeatable. Install Ansible on the control host, check `ansible --version` for the active configuration and put authorized SSH hosts under a group such as [web] in inventory.ini. Run `ansible-inventory -i inventory.ini --graph` then `ansible web -i inventory.ini -m ansible.builtin.ping`. This tests remote execution and Python availability on typical Linux targets.

## 14. Playbooks

A play targets hosts and runs ordered module tasks. Save as web.yml for a RHEL lab.

~~~yaml
- hosts: web
  become: true
  tasks:
    - name: Ensure Apache is installed
      ansible.builtin.package:
        name: httpd
        state: present
~~~

Run `ansible-playbook -i inventory.ini web.yml --check` before applying without --check. Check mode support varies. An unchanged second run illustrates idempotence. Installing a package alone does not ensure its service is running. Cloud provisioning modules also require suitable credentials and SDKs.

## 15. Roles and variables

Create a skeleton with `ansible-galaxy role init webserver`. Put tasks in tasks/main.yml, static assets in files, Jinja files in templates and overrideable values in defaults/main.yml. A template such as `Listen {{ web_port }}` uses a variable. Notify a restart handler only on configuration change.

## 16. Infrastructure as code

Terraform describes desired resources in versioned files and builds a dependency graph. Install the CLI for your OS, add it to PATH and run `terraform version`. Use a sandbox account and temporary credentials. Terraform commonly provisions machines while Ansible configures their software.

## 17. Providers and workflow

Providers translate resource actions into API calls. AWS, AzureRM and Google target different platforms. A local example needs no cloud account.

~~~hcl
variable "course" {
  type    = string
  default = "DevOps"
}
resource "local_file" "note" {
  filename = "${path.module}/course.txt"
  content  = var.course
}
output "location" {
  value = local_file.note.filename
}
~~~

Save as main.tf in an empty directory. Run `terraform init` to install dependencies, `terraform validate`, then `terraform plan -out=lab.tfplan`. Review before `terraform apply lab.tfplan`. Use destroy only for verified disposable resources.

## 18. State and reuse

Inputs customize modules. Outputs expose results. State maps resource addresses to real IDs. Use an access-controlled encrypted remote backend supporting locks to prevent simultaneous writes. Never commit state, credentials or saved plans. If locked, check for an active run before intervening. Format with `terraform fmt` and reuse modules for repeated environments.

## 19. Maven

Install a JDK and Maven, check `mvn -version` and inspect pom.xml for coordinates, dependencies and plugins. Put application code in src/main/java and tests in src/test/java. In a typical JAR project `mvn clean package` clears previous output, compiles, tests and creates a JAR under target. Install adds it to the local Maven repository. Check target/surefire-reports for test failures.

## 20. SonarQube

Use a supported Java and database combination for the server release. Start the server, open the web UI, create a project and configure the scanner with server URL, project key and a protected token. Run analysis from CI and inspect the report. A bug risks incorrect behavior, a vulnerability exposes a security weakness and a code smell affects maintainability. A quality gate evaluates thresholds. Import coverage from a test coverage tool. A successful scan can still produce a failed gate.

## 21. Prometheus and Grafana

Prometheus scrapes time series. Start it with a prometheus.yml containing a reachable exporter target, for example on the same lab host.

~~~yaml
scrape_configs:
  - job_name: node
    scrape_interval: 15s
    static_configs:
      - targets: ["localhost:9100"]
~~~

Check Targets and query `up{job="node"}`. Zero indicates a failed scrape. At 15-second intervals expect about 240 attempts per hour per target. Start Grafana, add the reachable Prometheus URL as a data source, test it and add a time-series panel. For an empty panel check time range, labels and data source connectivity.

## 22. Jenkins basics

CI checks frequent integrations. Continuous delivery keeps builds releasable with possible manual approval. Continuous deployment automatically releases passing changes. Install a supported Java runtime and Jenkins, start the service, complete setup and configure an agent. The controller schedules work. Agents run steps. A job defines work and a build is one execution.

## 23. Freestyle jobs

Create a Freestyle project, configure Git URL, credentials and branch, then add a shell build step such as `mvn test`. Save and select Build Now. Open the build number and Console Output. If checkout fails, check branch and permissions before debugging Maven. Plugins extend integrations. For a GitHub webhook verify event delivery, job trigger and branch filters.

## 24. Pipelines

A Jenkinsfile stores the pipeline with the code. Declarative syntax uses a structured pipeline block. Scripted pipelines use Groovy control flow. On a Linux agent with Maven and a checked-out project, run this example.

~~~groovy
pipeline {
  agent any
  stages {
    stage('Verify') {
      steps {
        sh 'mvn clean verify'
      }
    }
  }
}
~~~

Use Jenkins credential IDs and scoped bindings. Never print tokens. A scheduled build runs on a timer, SCM polling checks for changes and a webhook delivers events.

## Quick revision

| Symptom | First check | What to look for |
| --- | --- | --- |
| Missing Git edit | `git status` | Unstaged or untracked file |
| Container exited | `docker logs web` | Startup error |
| Pod restarting | `kubectl logs POD --previous` | Previous process failure |
| Ansible unreachable | `ansible-inventory --graph -i inventory.ini` | Host group and connection settings |
| Unexpected replacement | `terraform plan` | Attribute forcing replacement |
| CI failure | Console Output | First failing step and exit code |

## Practice and self-check

1. Stage a file, edit it again and compare `git diff` with `git diff --staged`. Which version will the next ordinary commit include?
2. Run two web containers with the same internal port. How can both listen on the same host IP?
3. Create a Service in a lab and change its selector to a nonexistent label. Predict the ready endpoint count, inspect EndpointSlices and restore the selector.
4. Run the playbook twice. Explain a second run with zero changes.
5. A build passes tests but fails the quality gate. Which report would you inspect before releasing?
6. With four targets scraped every 30 seconds, estimate the hourly attempts. Check your calculation using 4 × 3600 ÷ 30.
