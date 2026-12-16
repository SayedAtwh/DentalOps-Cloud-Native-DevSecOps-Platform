# DentalOps

### End-to-End Cloud-Native DevSecOps Platform on AWS

**Developed by: Sayed Atwh Sayed**

**Email:** [sayed.atwh.sayed@gmail.com](mailto:sayed.atwh.sayed@gmail.com)  
**LinkedIn:** [https://www.linkedin.com/in/sayed-atwh-sayed](https://www.linkedin.com/in/sayed-atwh-sayed)  
**GitHub:** [https://github.com/SayedAtwh](https://github.com/SayedAtwh)

> Repository: [DentalOps-Cloud-Native-DevSecOps-Platform](https://github.com/SayedAtwh/DentalOps-Cloud-Native-DevSecOps-Platform)

DentalOps is an engineering project that combines AWS infrastructure, Infrastructure as Code, Ansible automation, containerization, Kubernetes, Jenkins CI/CD, SonarQube, Trivy, Argo CD, and Prometheus/Grafana operations. The React/PHP/MySQL application is the workload used to exercise the complete platform, from source change through security validation and GitOps delivery.

## Table of Contents

- [System Architecture](#system-architecture)
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [AWS Infrastructure](#aws-infrastructure)
- [Ansible Automation](#ansible-automation)
- [Jenkins CI/CD Pipeline](#jenkins-cicd-pipeline)
- [CI/CD Pipeline Execution](#cicd-pipeline-execution)
- [Docker and Containerization](#docker-and-containerization)
- [Kubernetes and GitOps](#kubernetes-and-gitops)
- [GitOps Deployment with Argo CD](#gitops-deployment-with-argo-cd)
- [Monitoring and Observability](#monitoring-and-observability)
- [Application Features](#application-features)
- [Project Directory Structure](#project-directory-structure)
- [Installation and Deployment](#installation-and-deployment)
- [Security and Operational Notes](#security-and-operational-notes)
- [Author & Contact](#author--contact)

## System Architecture

![DentalOps system architecture](infographic/infograph-photo.png)

The architecture separates public access, automation infrastructure, private EKS workloads, shared storage, and monitoring. Terraform provisions the VPC and AWS resources. Ansible configures EC2-managed services and Kubernetes add-ons. Jenkins validates code, builds and scans images, publishes artifacts, updates Kubernetes manifests, and requests Argo CD synchronization. Argo CD then reconciles database, backend, and frontend resources in an ordered rolling strategy.

```mermaid
flowchart LR
    Dev[Developer] -->|Commit and Push| GitHub[GitHub Repository]
    GitHub -->|Webhook / Multibranch Job| Jenkins[Jenkins CI]
    Jenkins --> Sonar[SonarQube]
    Jenkins --> Images[Docker Images]
    Images --> Trivy[Trivy Scan]
    Trivy --> DockerHub[Docker Hub]
    Trivy --> ECR[Amazon ECR]
    ECR --> Manifests[Kubernetes Manifest Commit]
    Manifests --> GitHub
    GitHub -->|GitOps Reconciliation| ArgoCD[Argo CD]
    ArgoCD --> DB[MySQL StatefulSet]
    DB --> Backend[PHP Backend]
    Backend --> Frontend[React / Nginx Frontend]
    Users[Users] -->|LoadBalancer| Frontend

    subgraph AWS
        VPC[VPC]
        EKS[Private Amazon EKS]
        EFS[Amazon EFS]
        EC2[Automation EC2 Nodes]
        VPC --> EKS
        VPC --> EC2
        EKS --> EFS
    end
```

## Architecture Overview

The platform is divided into these main layers:

| Layer | Implemented components | Responsibility |
|---|---|---|
| Infrastructure | Terraform, AWS VPC, EC2, EKS, ECR, EFS, IAM | Provision networking, compute, container registries, storage, and access |
| Configuration | Ansible playbooks and roles | Configure Jenkins, SonarQube, Docker, AWS CLI, Kubernetes tools, add-ons, and monitoring |
| CI | Jenkins, SonarQube, npm, Vitest, Docker, Trivy | Test and analyze source; build and scan container images |
| Publishing | Docker Hub and Amazon ECR | Store versioned application images |
| Delivery | Argo CD, ApplicationSet, RollingSync | Reconcile database, backend, and frontend manifests in dependency order |
| Runtime | EKS, Kubernetes Services, Nginx, PHP, MySQL | Run the application workloads |
| Operations | Prometheus, Alertmanager, Grafana | Collect metrics, evaluate alerts, and provide dashboards |

## Technology Stack

### Cloud and Infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)

- Amazon VPC, Internet Gateway, NAT Gateway, public/private subnets
- Amazon EC2, Amazon EKS, Amazon ECR, Amazon EFS
- AWS IAM, AWS Systems Manager, EC2 instance profiles

### Containers and Delivery

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?logo=argo&logoColor=white)

- Docker and Docker Compose
- Kubernetes Deployments, StatefulSet, Services, PVCs, ConfigMaps, Secrets, StorageClass
- Jenkins pipeline-as-code
- Argo CD Application and ApplicationSet

### Security and Observability

![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?logo=sonarqube&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

- SonarQube code analysis and Quality Gates
- Trivy image scanning
- Prometheus, Grafana, and Alertmanager

### Application

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

- React 19, Vite, Tailwind CSS, Redux Toolkit, React Router
- PHP 8.2 with MySQLi
- MySQL 8.0

## AWS Infrastructure

The Terraform root module composes these modules:

| Module | Provisioned resources |
|---|---|
| `modules/vpc` | VPC, two public subnets, two private subnets, Internet Gateway, NAT Gateway, route tables |
| `modules/security-groups` | Bastion, Jenkins, SonarQube, EKS, worker, and EFS security groups |
| `modules/iam` | EC2 instance roles/profiles and an EKS bastion access role |
| `modules/ec2` | Bastion, Jenkins master, Jenkins agent, and SonarQube/Trivy EC2 instances |
| `modules/eks` | Private EKS cluster, managed node group, IAM roles, launch template, and bastion access entry |
| `modules/efs` | Encrypted EFS file system and mount targets |
| `modules/ecr` | Frontend and backend ECR repositories, lifecycle rules, and repository policy |
| `modules/eks-addons` | EKS add-on resources |

Terraform defaults define:

- AWS region: `eu-west-1`
- VPC CIDR: `10.20.0.0/16`
- Public subnets: `10.20.0.0/24` and `10.20.1.0/24`
- Private subnets: `10.20.10.0/24` and `10.20.11.0/24`
- EKS worker capacity: desired 2, minimum 2, maximum 4
- EKS worker type: `c7i-flex.large`
- Jenkins, Jenkins agent, and SonarQube EC2 type: `t3.small`

Override values using a reviewed tfvars file or variable flags. The private EKS API endpoint is enabled and public endpoint access is disabled. The bastion role receives Amazon EKS cluster-admin policy through an access entry.

```bash
cd terraform
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=dentalops.tfplan
# Review the plan, then apply only after approval.
terraform apply dentalops.tfplan
terraform output
```

Protect Terraform state and remote-state configuration. Do not commit state, plans, credentials, or private backend settings.

## Ansible Automation

The `ansible/playbooks/site.yml` runbook imports automation for the bastion, SSH bootstrap, Jenkins master, Jenkins agent, SonarQube, verification, and Kubernetes add-ons.

Implemented automation includes:

- Common host configuration and Java installation
- AWS CLI installation
- Docker and Docker Compose installation
- Jenkins master configuration
- Jenkins agent configuration and verification
- SonarQube installation and native service configuration
- Trivy installation
- kubectl and Helm installation
- EFS CSI installation
- NGINX Ingress installation
- Argo CD installation
- kube-prometheus-stack installation
- Kubernetes node and pod verification

```text
ansible/
├── playbooks/
├── roles/
│   ├── argocd/
│   ├── aws_cli/
│   ├── docker/
│   ├── docker_compose/
│   ├── efs_csi/
│   ├── helm/
│   ├── java/
│   ├── jenkins/
│   ├── jenkins_agent/
│   ├── kubectl/
│   ├── nginx_ingress/
│   ├── prometheus/
│   ├── sonarqube/
│   ├── ssm_ssh_bootstrap/
│   └── trivy/
├── kubernetes/
├── group_vars/
├── inventory/
└── ansible.cfg
```

## Jenkins CI/CD Pipeline

The root [`Jenkinsfile`](Jenkinsfile) runs on the `jenkins-node` agent and executes the following stages in order:

1. **Checkout**: validates the repository configuration and source location.
2. **Code Checkout**: confirms required repository files and identifies the origin and commit.
3. **Install Dependencies**: runs `npm install`.
4. **Unit Tests**: runs `npm test`.
5. **SonarQube Analysis**: executes the configured SonarScanner project analysis.
6. **Quality Gate**: waits for the SonarQube result and fails the pipeline if it is not `OK`.
7. **Build Docker Images**: builds frontend, backend, and database images.
8. **Trivy Image Scan**: transfers images to the Trivy host over SSH and scans high and critical severities.
9. **Docker Login**: authenticates to Docker Hub using Jenkins credentials.
10. **Push to Docker Hub**: publishes the versioned frontend, backend, and database images.
11. **AWS Authentication**: obtains the AWS account ID and authenticates Docker to ECR.
12. **Push to Amazon ECR**: tags and pushes all three images.
13. **Update Kubernetes Manifest**: replaces image references, commits the manifest changes, and pushes to `main`.
14. **Argo CD Sync**: requests sync operations for database, backend, and frontend applications.

Jenkins credentials are used for Docker Hub, AWS, GitHub, and Argo CD. Jenkins should receive only the minimum credentials and IAM permissions required for publishing and GitOps operations.

```mermaid
flowchart TD
    A[Checkout] --> B[Install npm Dependencies]
    B --> C[Unit Tests]
    C --> D[SonarQube Analysis]
    D --> E{Quality Gate}
    E -->|Pass| F[Build Three Docker Images]
    E -->|Fail| X[Pipeline Failure]
    F --> G[Transfer Images to Trivy]
    G --> H[Scan HIGH and CRITICAL]
    H --> I[Push to Docker Hub]
    I --> J[Authenticate AWS and ECR]
    J --> K[Push Images to ECR]
    K --> L[Update and Commit Kubernetes Images]
    L --> M[Request Argo CD Sync]
```

## CI/CD Pipeline Execution

![Jenkins CI pipeline screenshot](infographic/jenkins-ci-pipeline.png)

This screenshot documents an executed Jenkins pipeline that shows checkout, dependency installation, tests, SonarQube analysis and Quality Gate, image build and Trivy scan, Docker/ECR publishing, manifest updates, and Argo CD synchronization.

### SonarQube Quality Gate

![SonarQube quality gate screenshot](infographic/SonarQube.png)

The SonarQube screenshot documents the configured Quality Gate profile and the repository quality conditions.

## Docker and Containerization

| Image | Dockerfile | Runtime |
|---|---|---|
| Frontend | [`Dockerfile.front`](Dockerfile.front) | Node 22 build stage, followed by Nginx |
| Backend | [`Dockerfile.backend`](Dockerfile.backend) | PHP 8.2 Apache with MySQLi |
| Database | [`Dockerfile.database`](Dockerfile.database) | MySQL 8.0 with initialization SQL |

Docker Hub and ECR image tags use the Jenkins build number as `v<BUILD_NUMBER>`. The Docker Compose file provides a local three-service stack on a bridge network with a named MySQL volume.

```bash
npm install
npm run build
docker compose build
docker compose up
```

The local frontend is published on port `9000`. Set the required database environment value before startup:

```bash
MYSQL_ROOT_PASSWORD='<reviewed-local-value>' docker compose up
```

## Kubernetes and GitOps

The application runs in the `ns-dental-store` namespace.

| Workload | Kubernetes resource | Storage and exposure |
|---|---|---|
| Database | `StatefulSet/statefulset-dental-store` | 20 Gi EFS-backed PVC, ClusterIP MySQL Service |
| Backend | `Deployment/deployment-dental-store` | 20 Gi EFS-backed upload PVC, 2 replicas, ClusterIP Service |
| Frontend | `Deployment/deployment-frontend-dental-store` | Nginx ConfigMap mount, 3 replicas, LoadBalancer Service |

The database uses a StatefulSet because it represents stateful, individually addressable MySQL data and mounts a persistent volume. The 20 Gi database and backend PVCs use `ReadWriteMany`, EFS-backed storage, and the `sc-dental-store` StorageClass.

Argo CD synchronization waves in the manifests establish fine-grained resource ordering:

- Secret, namespace, and storage resources first
- Database PVC and StatefulSet
- Database Service
- Backend ConfigMap and uploads PVC
- Backend Deployment
- Backend Service
- Frontend ConfigMap
- Frontend Deployment and LoadBalancer Service

## GitOps Deployment with Argo CD

![Argo CD deployment screenshot](infographic/ArgoCd-pipeline.png)

The Bootstrap Application at [`ArgoCD/argocd-bootstrap.yml`](ArgoCD/argocd-bootstrap.yml) points to `ArgoCD/argocd-application` in the repository and enables prune, self-heal, and namespace creation.

The [`dental-store-applicationset.yaml`](ArgoCD/argocd-application/dental-store-applicationset.yaml) generates three applications:

| Generated application | Source path | Tier | Sync order |
|---|---|---|---|
| `myapp-argocd-database-app-dental-store` | `K8S/k8s-database` | database | 1 |
| `myapp-argocd-backend-app-dental-store` | `K8S/k8s-backend` | backend | 2 |
| `myapp-argocd-frontend-app-dental-store` | `K8S/k8s-frontend` | frontend | 3 |

The ApplicationSet uses RollingSync to advance the database, backend, and frontend tiers in dependency order. Automated synchronization, pruning, and self-healing are enabled for the bootstrap and generated applications.

```bash
kubectl apply -f ArgoCD/argocd-bootstrap.yml
kubectl -n argocd get applications
kubectl -n argocd get applicationset
```

## Monitoring and Observability

Ansible installs `kube-prometheus-stack` from the Prometheus Community Helm repository. The configured stack includes Prometheus, Grafana, Alertmanager, Node Exporter, and Kube State Metrics. Persistence is configured with EFS-backed PVCs.

The repository includes:

- [`Prometheus/prometheusRule.yml`](Prometheus/prometheusRule.yml): High CPU and High Memory alert rules
- [`Prometheus/alertmanagerConfig.yml`](Prometheus/alertmanagerConfig.yml): Slack notification routing configuration
- [`Prometheus/secret-slack.yml`](Prometheus/secret-slack.yml): Alertmanager Slack secret resource

Grafana installation requires an encrypted Ansible Vault password of at least 20 characters. Prometheus retention is configured for 15 days in the Helm values template.

The screenshot assets in `infographic/` include monitoring-related browser content, but Grafana and Alertmanager dashboard activity should be treated as environment-specific until independently verified.

## Application Features

The React frontend and PHP API implement:

- Product catalog, category browsing, search UI, and product detail views
- Shopping cart and favorites/wishlist state
- Customer registration and login UI
- Checkout and order placement
- Admin login
- Admin dashboard metrics
- Product add, edit, and delete operations
- Customer add, edit, and delete operations
- Order listing and order-detail views
- PHP REST endpoints backed by MySQLi

Admin session state is currently browser-local through `localStorage`; production deployments should replace this with server-side authentication and authorization.

## Application Preview

![DentalOps application screenshot](infographic/e-commerce.png)

The application screenshot shows the deployed React storefront served through the Nginx frontend. The PHP backend exposes `/api` routes behind Nginx, and MySQL provides persistent application data.

## Project Directory Structure

```text
.
├── ArgoCD/
│   ├── argocd-bootstrap.yml
│   └── argocd-application/
│       └── dental-store-applicationset.yaml
├── K8S/
│   ├── ns-dental-store.yml
│   ├── sc-dental-store.yml
│   ├── k8s-database/
│   ├── k8s-backend/
│   └── k8s-frontend/
├── Prometheus/
├── ansible/
│   ├── group_vars/
│   ├── inventory/
│   ├── playbooks/
│   ├── roles/
│   └── kubernetes/
├── api/
├── database/
├── infographic/
├── src/
├── terraform/
│   └── modules/
├── Dockerfile.front
├── Dockerfile.backend
├── Dockerfile.database
├── docker-compose.yml
├── Jenkinsfile
├── package.json
└── README.md
```

The repository directory is lowercase `infographic/`, not `Infograf/`.

## Installation and Deployment

### Local application

Prerequisites:

- Node.js 22 or compatible
- npm
- Docker and Docker Compose
- A local or reachable MySQL-compatible database
- User-specific environment and database credentials

```bash
git clone https://github.com/SayedAtwh/DentalOps-Cloud-Native-DevSecOps-Platform.git
cd DentalOps-Cloud-Native-DevSecOps-Platform
npm install
npm run dev
npm run build
```

For the complete local container stack:

```bash
MYSQL_ROOT_PASSWORD='<local-password>' docker compose up --build
```

### AWS infrastructure

1. Configure AWS CLI credentials and the intended account.
2. Review `terraform/variables.tf`, `terraform/environments/dev/terraform.tfvars`, and backend configuration.
3. Run Terraform initialization, formatting, validation, and plan.
4. Apply only after reviewing the plan.
5. Run the Ansible site playbook against reviewed inventory and vaulted variables.
6. Create the private EKS kubeconfig through the bastion/SSM workflow.
7. Apply `ArgoCD/argocd-bootstrap.yml`.
8. Verify the ApplicationSet and all generated applications.

Example inventory run:

```bash
cd ansible
ansible-playbook -i inventory/hosts.ini playbooks/site.yml
```

Do not run infrastructure changes against a production account without a reviewed change window and approved configuration.

## Security and Operational Notes

### Implemented controls

- SonarQube analysis and blocking Quality Gate in Jenkins
- Trivy image scanning with HIGH/CRITICAL severity reporting
- ECR AES-256 encryption and scan-on-push configuration
- EFS encryption and private EFS mount targets
- Private EKS API endpoint and IMDSv2 for launch templates and EC2 instances
- Kubernetes Secrets and ConfigMaps for workload configuration
- Read-only Jenkins credential variables and AWS authentication variables
- `.gitignore` rules for `.env`, Terraform state, plans, and lock-related files

### Items requiring review

- **Kubernetes database credential manifest:** The repository contains a Kubernetes stringData Secret value. Rotate it and migrate the value to a properly managed secret workflow before reuse or publication.
- **Terraform state and plans:** Existing local state and plan artifacts should not be committed or shared.
- **ECR database repository:** The Jenkins pipeline pushes `dental-store-db`, while the Terraform ECR module currently defines only frontend and backend repositories. Create and secure the database repository through the intended Terraform module or update the pipeline consistently.
- **Jenkins checkout:** The Jenkinsfile contains an initial `dir('Dental-Store')` checkout followed by root-relative operations. The repository is currently root-based; review and simplify the checkout logic before relying on the full pipeline.
- **Jenkins AWS credentials:** Prefer IAM roles or a dedicated Jenkins agent role over long-lived AWS access keys.
- **Application authentication:** Replace browser-local admin login and permissive CORS configuration with server-side authentication and a reviewed origin policy.
- **Alert notifications:** Use a vaulted or external secret for Slack webhook data.
- **Image scanning:** The Trivy stage currently reports scan results with `--exit-code 0`; add a blocking policy only after image-policy thresholds are agreed.

## Author & Contact

**Full name:** Sayed Atwh Sayed

- **Email:** [sayed.atwh.sayed@gmail.com](mailto:sayed.atwh.sayed@gmail.com)
- **LinkedIn:** [https://www.linkedin.com/in/sayed-atwh-sayed](https://www.linkedin.com/in/sayed-atwh-sayed)
- **GitHub:** [https://github.com/SayedAtwh](https://github.com/SayedAtwh)
- **Repository:** [https://github.com/SayedAtwh/DentalOps-Cloud-Native-DevSecOps-Platform](https://github.com/SayedAtwh/DentalOps-Cloud-Native-DevSecOps-Platform)
