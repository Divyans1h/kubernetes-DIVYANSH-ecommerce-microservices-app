# Cloud Cart – AWS EKS Microservices E-commerce Platform

A cloud-native e-commerce application deployed on **Amazon EKS** using **Terraform, Kubernetes, Argo CD, NGINX Ingress, Amazon RDS for MySQL, and GitHub**.

The application is split into a main storefront, multiple category frontends, and a Flask backend. Argo CD watches the GitHub repository and synchronizes Kubernetes manifests to the EKS cluster.
![website-image1](images/p1.png)
![website-image1](images/p2.png)
> **Security notice:** Do not commit passwords, Google App Passwords, AWS access keys, database credentials, or tokens to Git. The current project files include credential values in configuration. Rotate any credentials that have been exposed, remove them from tracked files, and use Kubernetes Secrets or a secrets manager. Use placeholders in this README only.

---

## Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Application Components](#application-components)
- [Request Flow](#request-flow)
- [Prerequisites](#prerequisites)
- [Deployment Guide](#deployment-guide)
- [Argo CD GitOps](#argo-cd-gitops)
- [Access the Application](#access-the-application)
- [Verification and Troubleshooting](#verification-and-troubleshooting)
- [Useful Commands](#useful-commands)
- [Security and Production Notes](#security-and-production-notes)

---

## Project Overview

Cloud Cart is a microservices-style e-commerce application. The repository contains:

- A main frontend that serves the storefront and routes category paths.
- Separate frontend deployments for product categories.
- A Python Flask backend served by Gunicorn.
- MySQL database connectivity, configured through environment variables.
- Gmail SMTP integration for signup/login OTP email.
- Kubernetes Deployments and Services.
- NGINX Ingress routing.
- Argo CD Applications for GitOps-based deployment.
- Terraform configuration for AWS networking, EKS, worker nodes, and RDS.
- EFK logging manifests and Prometheus/Grafana setup instructions.

The Kubernetes namespace used by the Argo CD application manifests is `microservices`.

## Architecture

![Cloud Cart AWS EKS Microservices Architecture](images/project-architecture.png)

If you use a different filename for the architecture image, update the image link above. Add the architecture image to the repository root so it appears on GitHub.

### High-level architecture



```text
                         Customers / Web Browser
                                  |
                                HTTPS
                                  |
                         AWS Load Balancer
                                  |
                           NGINX Ingress
                                  |
                         Main Frontend Service
                         /                 \
                 Storefront UI            /api/*
                      |                      |
             Category Services        Backend Service
                                             |
                                      Flask + Gunicorn
                                        /         \
                                       /           \
                              Amazon RDS MySQL    Gmail SMTP
                                (database)       (OTP email)


  GitHub Repository  --->  Argo CD  --->  Kubernetes resources on Amazon EKS
          ^                                  |
          |                                  +-- Frontend Deployments
     Terraform                               +-- Backend Deployment
          |                                  +-- Services and Ingress
          +-- VPC, subnets, EKS, RDS          +-- Logging / monitoring components
```

### AWS infrastructure

The Terraform configuration in `EKS-Terraform/` describes:

- AWS Region: `us-east-1`
- VPC CIDR: `10.0.0.0/16`
- Two public subnets:
  - `10.0.1.0/24`
  - `10.0.2.0/24`
- Two private subnets:
  - `10.0.3.0/24`
  - `10.0.4.0/24`
- Internet Gateway and NAT Gateway
- Amazon EKS cluster named `naresh`
- EKS managed node group using `t3.medium` instances, with desired capacity configured as 4 and scaling limits of 1–6
- EC2 administration/bastion instance
- EKS add-ons including VPC CNI, CoreDNS, kube-proxy, EKS Pod Identity Agent, and EBS CSI driver
- Amazon RDS for MySQL, configured in `rds.tf`

Review the Terraform configuration before applying it. Instance sizes, scaling settings, public access, security groups, database settings, and costs should be adjusted for your own environment.

## Technology Stack

| Area | Technology |
|---|---|
| Cloud | Amazon Web Services (AWS) |
| Infrastructure as Code | Terraform |
| Container orchestration | Kubernetes / Amazon EKS |
| Container images | Docker and Amazon ECR |
| GitOps / continuous deployment | Argo CD |
| Ingress | NGINX Ingress Controller |
| Frontend | HTML, CSS, JavaScript, NGINX |
| Backend | Python, Flask, Gunicorn |
| Database | Amazon RDS for MySQL |
| Email | Gmail SMTP with an App Password |
| Logging | Elasticsearch, Fluent Bit, Kibana (EFK) |
| Metrics and dashboards | Prometheus and Grafana |
| Source control | Git and GitHub |

## Repository Structure

```text
.
├── EKS-Terraform/
│   ├── main.tf                 # VPC, subnets, EKS, node group, EC2, add-ons
│   └── rds.tf                  # RDS and DB subnet group
│
├── backend/
│   ├── app.py                  # Flask API and application logic
│   ├── backend-deployment.yml  # Backend Deployment and Service
│   ├── backend-cm.yml          # Backend environment configuration
│   ├── mysql-deployment.yml    # Optional/in-cluster MySQL resources
│   └── sql-cm.yml              # SQL initialization/configuration
│
├── frontend/
│   ├── main/                   # Main storefront, NGINX config, Ingress
│   ├── appliances/
│   ├── auto/
│   ├── beauty/
│   ├── books/
│   ├── computers/
│   ├── earphones/
│   ├── electronics/
│   ├── fashion/
│   ├── food/
│   ├── furniture/
│   ├── googlegrocery/
│   ├── googlemusic/
│   ├── googlepay/
│   ├── home/
│   ├── mobiles/
│   ├── sports/
│   ├── toys/
│   └── two-wheelers/
│
├── k8s-argocd/
│   ├── backend/
│   │   └── backend.yaml         # Argo CD Application for backend
│   ├── frontend/                # Argo CD Applications for frontend services
│   └── efk-stack/
│       └── efk.yaml             # Argo CD Application for EFK
│
├── efk-stack/                   # Elasticsearch, Fluent Bit, Kibana manifests
├── grafana-prometheous/         # Prometheus and Grafana setup guide
└── README.md
```

## Application Components

### Frontend

The frontend is split into the main storefront and category services. Each category directory contains its own frontend files and Kubernetes deployment configuration.

Category routes configured in the main Ingress include:

| URL path | Kubernetes Service |
|---|---|
| `/` | `main-service` |
| `/appliances` | `appliances-service` |
| `/auto` | `auto-service` |
| `/beauty` | `beauty-service` |
| `/books` | `books-service` |
| `/computers` | `computers-service` |
| `/earphones` | `earphones-service` |
| `/electronics` | `electronics-service` |
| `/fashion` | `fashion-service` |
| `/food` | `food-service` |
| `/furniture` | `furniture-service` |
| `/googlegrocery` | `googlegrocery-service` |
| `/googlemusic` | `googlemusic-service` |
| `/googlepay` | `googlepay-service` |
| `/home` | `home-service` |
| `/mobiles` | `mobiles-service` |
| `/sports` | `sports-service` |
| `/toys` | `toys-service` |
| `/two-wheelers` | `two-wheelers-service` |

### Backend

The backend is a Flask application served by Gunicorn on container port `5000`. The Kubernetes Service exposes port `80` and forwards traffic to target port `5000`.

The backend reads configuration from environment variables, including:

- `DB_HOST`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `MAIL_SERVER`
- `MAIL_PORT`
- `MAIL_USERNAME`
- `MAIL_PASSWORD`
- `MAIL_USE_TLS`
- `MAIL_USE_SSL`

The signup flow uses the backend API and Gmail SMTP to send OTP emails. Database and SMTP settings must be valid for signup and login features to work.

### Database

The Terraform RDS resource provisions a MySQL database. The backend configuration must use the correct RDS endpoint, database name, username, and password.

**Important configuration check:** Compare `EKS-Terraform/rds.tf` with `backend/backend-cm.yml` before deployment. The database name and endpoint configured in those files must refer to the same database. Do not assume the sample values are correct for a newly created RDS instance.

The repository also contains an in-cluster MySQL manifest. Confirm which database is intended to be used before enabling or deploying it. The backend should point to one intended database endpoint.

---

## Prerequisites

Install and configure:

1. An AWS account with permissions to create VPC, EC2, EKS, IAM, ECR, and RDS resources.
2. Terraform.
3. AWS CLI, configured with an IAM identity.
4. `kubectl`.
5. Git.
6. Docker, if building and pushing container images.
7. An Amazon ECR repository for each image used by the Kubernetes manifests.
8. A GitHub repository containing this project.

Check the tools:

```bash
terraform version
aws --version
kubectl version --client
git --version
docker --version
```

Confirm AWS credentials:

```bash
aws sts get-caller-identity
```

## Deployment Guide

> Run commands from the relevant project directory. Review resource names, AWS region, image references, and configuration before applying changes.

### 1. Clone the repository

```bash
git clone https://github.com/Divyans1h/kubernetes-veeraops-ecommerce-microservices-app.git
cd kubernetes-veeraops-ecommerce-microservices-app
```

### 2. Create AWS infrastructure with Terraform

```bash
cd EKS-Terraform
terraform init
terraform validate
terraform plan
terraform apply
```

Review the plan carefully before approving `terraform apply`.

Terraform creates billable AWS resources. Keep the Terraform state file secure and do not commit state files or local credential files to Git.

### 3. Configure kubectl for EKS

The cluster name in the Terraform configuration is `naresh`, and the AWS region is `us-east-1`.

```bash
aws eks update-kubeconfig --region us-east-1 --name naresh
```

Verify access:

```bash
kubectl config current-context
kubectl get nodes
```

If the cluster name or region was changed in Terraform, use the actual values.

### 4. Create Kubernetes namespaces

```bash
kubectl create namespace argocd
kubectl create namespace microservices
kubectl create namespace kube-logging
```

If a namespace already exists, Kubernetes may report `AlreadyExists`; that is not a failure.

### 5. Install NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

Check its status:

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

Wait for the controller to become ready and for its LoadBalancer address to be assigned.

### 6. Install Argo CD

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for Argo CD pods:

```bash
kubectl get pods -n argocd
```

For local access to the Argo CD UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080` in a browser. For remote access, use a secure access method rather than exposing the Argo CD server publicly without protection.

Retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
echo
```

Change the initial password after the first login.

### 7. Configure backend environment values securely

The backend manifest references a ConfigMap named `backend-config`.

Before deploying:

- Set the correct RDS endpoint and database name.
- Set the required database username.
- Configure Gmail SMTP settings.
- Do not put real passwords in Git-tracked ConfigMaps.
- Store sensitive values in a Kubernetes Secret or an external secrets manager.
- Update the backend Deployment to load the Secret as environment variables.

Example Secret creation (run in a secure shell; do not commit the values):

```bash
kubectl create secret generic backend-secrets \
  --namespace microservices \
  --from-literal=DB_PASSWORD='REPLACE_WITH_DATABASE_PASSWORD' \
  --from-literal=MAIL_PASSWORD='REPLACE_WITH_GOOGLE_APP_PASSWORD'
```

The backend Deployment must reference the Secret using `secretKeyRef` or `envFrom.secretRef`, with key names that match the application environment variables. If using this example Secret, configure `DB_PASSWORD` and `MAIL_PASSWORD` from `backend-secrets`.

If the Secret already exists, update it using a controlled deployment process rather than creating duplicate Secrets.

### 8. Deploy Argo CD Applications

From the repository root, apply the backend and frontend Argo CD Application manifests:

```bash
kubectl apply -f k8s-argocd/backend/
kubectl apply -f k8s-argocd/frontend/
```

Check Argo CD Applications:

```bash
kubectl get applications -n argocd
```

The Argo CD Application manifests point to the GitHub repository's `main` branch and deploy resources into the `microservices` namespace.

If you use a fork or a different repository, update `repoURL` in the Argo CD Application YAML files before applying them.

### 9. Deploy logging components

The repository includes EFK manifests:

```bash
kubectl apply -f efk-stack/
```

Check the logging namespace and resources:

```bash
kubectl get pods -n kube-logging
kubectl get svc -n kube-logging
```

Use the manifests and resource namespaces defined in `efk-stack/` when checking status.

### 10. Install Prometheus and Grafana (optional)

Follow the instructions in [`grafana-prometheous/README.md`](grafana-prometheous/README.md).

Check resources:

```bash
kubectl get pods -n prometheus
kubectl get svc -n prometheus
```

Review service exposure and authentication before making Grafana or Prometheus reachable outside the cluster.

---

## Argo CD GitOps

Argo CD Applications are defined under `k8s-argocd/`.

- `k8s-argocd/backend/backend.yaml` deploys the backend from the repository's `backend/` directory.
- `k8s-argocd/frontend/` contains one Application manifest for each frontend service.
- `k8s-argocd/efk-stack/efk.yaml` defines the EFK Application.

### Check application status

```bash
kubectl get applications -n argocd
```

For detailed status:

```bash
kubectl describe application backend -n argocd
```

### Sync an application

Using the Argo CD CLI:

```bash
argocd app sync backend
```

Or use the Argo CD web UI and select **Sync**.

If the Argo CD CLI is not installed, Kubernetes can request a sync operation:

```bash
kubectl patch application backend -n argocd --type merge \
  -p '{"operation":{"sync":{}}}'
```

Repeat with the exact Application name for a frontend service.

### Check frontend applications

```bash
kubectl get applications -n argocd
```

To request sync for all Applications whose names begin with `frontend-`:

```bash
for app in $(kubectl get applications -n argocd -o name | grep 'frontend-'); do
  kubectl patch "$app" -n argocd --type merge \
    -p '{"operation":{"sync":{}}}'
done
```

Review the sync result and health of each application. Do not assume a sync request means deployment succeeded.

---

## Access the Application

Get the NGINX Ingress LoadBalancer address:

```bash
kubectl get ingress -n microservices
```

Or:

```bash
kubectl get svc -n ingress-nginx
```

Open the assigned LoadBalancer hostname in a browser:

```text
http://YOUR_INGRESS_LOAD_BALANCER_HOSTNAME
```

The Ingress routes `/` to the main frontend and category paths to their respective frontend Services.

The Ingress currently uses a wildcard host rule. Configure a real domain name and TLS certificate before production use.

---

## Verification and Troubleshooting

### Check cluster nodes

```bash
kubectl get nodes
```

### Check all application resources

```bash
kubectl get deployments -n microservices
kubectl get pods -n microservices
kubectl get services -n microservices
kubectl get ingress -n microservices
```

### Check backend logs

```bash
kubectl logs deployment/backend-deployment -n microservices --tail=100
```

Follow logs:

```bash
kubectl logs -f deployment/backend-deployment -n microservices
```

If there are multiple backend pods, list them and inspect each pod:

```bash
kubectl get pods -n microservices -l app=backend
kubectl logs POD_NAME -n microservices --tail=100
```

### Check backend configuration sources

```bash
kubectl describe deployment backend-deployment -n microservices
kubectl get configmap backend-config -n microservices
kubectl describe configmap backend-config -n microservices
kubectl get secrets -n microservices
```

Do not paste secret values into tickets, screenshots, GitHub issues, or chat.

### Test the backend Service locally

Start port forwarding:

```bash
kubectl port-forward svc/backend-service 5001:80 -n microservices
```

In a second terminal, send a signup request using valid JSON:

```bash
curl -i -X POST http://localhost:5001/api/signup/request \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser123","email":"YOUR_EMAIL_ADDRESS","password":"Test@123456"}'
```

Replace the email with an address you control. This is a real signup request and may create a pending signup record and send an OTP. Use a test account.

If local port `5001` is already in use, choose another local port and use it in the `curl` URL.

### Common issues

| Symptom | Checks |
|---|---|
| `localhost:8080` connection refused from kubectl | Check `kubectl config current-context` and run `aws eks update-kubeconfig` for the correct cluster and region. |
| Argo CD shows `OutOfSync` | Check the Application's Git repository, target revision, manifest path, destination namespace, and sync result. |
| Resource not found | Confirm the resource name, manifest path, and namespace. The configured namespace is `microservices` (plural). |
| `ImagePullBackOff` | Check the image URI/tag, ECR repository, and worker-node ECR permissions. |
| Backend returns HTTP 500 | Inspect backend pod logs while reproducing the request; check database authentication, SMTP authentication, and application exceptions. |
| Signup says fields are missing | Send valid JSON with normal double quotes; avoid smart/curly quotes. |
| Port-forward says address already in use | Use another local port, for example `5001:80`, or identify the process using the local port. |
| Backend starts but requests do not appear in logs | Check the selected pod, ingress/service routing, and Flask/Gunicorn request and exception logging. |

---

## Useful Commands

```bash
# Cluster and context
kubectl config current-context
kubectl get nodes
kubectl get namespaces

# Application resources
kubectl get applications -n argocd
kubectl get all -n microservices
kubectl get deployments -n microservices
kubectl get pods -n microservices
kubectl get services -n microservices

# Backend diagnostics
kubectl logs deployment/backend-deployment -n microservices --tail=100
kubectl describe deployment backend-deployment -n microservices

# Ingress
kubectl get ingress -A
kubectl describe ingress shop-ingress -n microservices

# Argo CD
kubectl get pods -n argocd
kubectl describe application backend -n argocd

# Terraform
cd EKS-Terraform
terraform fmt -recursive
terraform validate
terraform plan
```

## Security and Production Notes

Before using this project in a production environment:

1. **Rotate exposed credentials.** Any database password or Google App Password previously committed or shared should be treated as compromised.
2. **Remove secrets from Git history.** Deleting a password from the latest file does not remove it from earlier commits. Use an appropriate Git history cleanup process if secrets were committed.
3. **Use Kubernetes Secrets or a secrets manager.** Do not store passwords in ConfigMaps or Terraform source files.
4. **Restrict network access.** The Terraform sample includes a security group that allows all inbound and outbound traffic. Replace it with least-privilege rules.
5. **Secure RDS.** Avoid public database access where possible. Allow database traffic only from the required application security group or network.
6. **Protect the Kubernetes API and Argo CD.** Use IAM least privilege, secure authentication, and restricted network access.
7. **Enable HTTPS.** Configure a domain and TLS for the public application endpoint.
8. **Review Terraform state.** State can contain sensitive values. Store it in a protected remote backend with encryption and access controls.
9. **Review costs.** EKS, EC2, NAT Gateway, load balancers, RDS, EBS, and monitoring components can create ongoing AWS charges.
10. **Review resource sizing and availability.** Validate node capacity, pod resource requests/limits, autoscaling, backups, and recovery before production use.

---

## Author

**DEVOPS ENGINNER DIVYANSH VERMA**

Project: **Cloud Cart – AWS EKS Microservices E-commerce Platform**

---

## Disclaimer

This repository is a learning and demonstration project. Review all infrastructure, security, networking, database, and deployment settings before using it in a production environment.
