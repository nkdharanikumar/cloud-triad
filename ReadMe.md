# Cloud Triad — 3-Tier AWS EKS Deployment

> A hands-on 3-tier cloud and DevOps project I built to understand the complete journey from containerizing an application to running, observing, recovering, and finally cleaning up the workload on AWS.

![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20ECR%20%7C%20RDS-orange)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF)
![Argo CD](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D)
![Netdata](https://img.shields.io/badge/Observability-Netdata-00AB44)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791)

---

## 📌 What I Built

Cloud Triad is a 3-tier application deployment on AWS:

```text
React Frontend
      │
      ▼
Flask Backend
      │
      ▼
Amazon RDS PostgreSQL
```

The application workloads run on **Amazon EKS**. Docker packages the application, GitHub Actions handles CI, Amazon ECR stores the images, Argo CD handles GitOps-based delivery, and Netdata provides lightweight observability.

The complete lifecycle is:

```text
Application
   ↓
Docker
   ↓
GitHub Actions + OIDC
   ↓
Amazon ECR
   ↓
GitOps
   ↓
Argo CD
   ↓
Amazon EKS
   ↓
React + Flask
   ↓
Amazon RDS PostgreSQL
   ↓
Netdata
```

I deliberately kept PostgreSQL outside Kubernetes and used RDS as the managed database layer. I also tested Kubernetes self-recovery and Argo CD drift detection instead of assuming those features worked.

---

# 🏗️ Architecture

```text
                         CLOUD TRIAD
                    3-TIER AWS DEPLOYMENT

Developer
   │
   ▼
GitHub
   │
   ▼
GitHub Actions
   │
   │ OIDC
   ▼
AWS IAM Role
   │
   ▼
Amazon ECR
   │
   ▼
GitOps Repository
   │
   ▼
Argo CD
   │
   ▼
┌─────────────────────────────── AMAZON EKS ──────────────────────────────┐
│                                                                         │
│     ┌───────────────────┐          ┌───────────────────┐                │
│     │ React Frontend    │          │ Flask Backend     │                │
│     │ Deployment/Service│ ───────► │ Deployment/Service│                │
│     └───────────────────┘          └─────────┬─────────┘                │
│                                              │                          │
│                                              │ PostgreSQL               │
│                                              ▼                          │
│                                      ┌─────────────────┐                │
│                                      │ Amazon RDS      │                │
│                                      │ PostgreSQL      │                │
│                                      └─────────────────┘                │
│                                                                         │
│                         ┌────────────────────────┐                      │
│                         │ Netdata                │                      │
│                         │ Parent + Child + K8s   │                      │
│                         └────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────────────┘
```

### Delivery flow

```text
Git push
   ↓
GitHub Actions
   ├── Test
   ├── Build Docker images
   ├── Authenticate with AWS using OIDC
   ├── Push images to ECR
   └── Update GitOps state
          ↓
       Argo CD
          ↓
        EKS
```

---

# 🧩 Technology Stack

| Area | Technology |
|---|---|
| Cloud | AWS |
| Kubernetes | Amazon EKS |
| Containers | Docker |
| Registry | Amazon ECR |
| Frontend | React |
| Backend | Flask / Python |
| Database | PostgreSQL on Amazon RDS |
| CI | GitHub Actions |
| AWS CI authentication | GitHub Actions OIDC |
| Kubernetes AWS identity | EKS OIDC / IRSA |
| GitOps | Argo CD |
| Packaging | Helm |
| Observability | Netdata |
| Source control | Git / GitHub |
| CLI | AWS CLI, kubectl, Helm |

---

# 📁 Repository Structure

I combined the application and GitOps work into one portfolio repository while keeping the responsibilities separate:

```text
cloud-triad-3-tier/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── application/
│   ├── frontend/
│   │   ├── Dockerfile
│   │   └── ...
│   │
│   └── backend/
│       ├── Dockerfile
│       ├── requirements.txt
│       ├── .env.example
│       └── ...
│
├── gitops/
│   ├── apps/
│   │   └── tasklane/
│   │       ├── backend-deployment.yaml
│   │       ├── backend-service.yaml
│   │       ├── frontend-deployment.yaml
│   │       ├── frontend-service.yaml
│   │       └── ...
│   │
│   ├── argocd/
│   │   └── ...
│   │
│   └── monitoring/
│       ├── netdata-values.yaml
│       └── ...
│
├── docs/
│   ├── architecture.png
│   └── screenshots/
│
└── README.md
```

> The exact filenames can differ. The important design is that application source/CI and Kubernetes desired state/GitOps configuration remain clearly separated.

---

# 🚀 Rebuild Cloud Triad From Scratch

This is the order I recommend following if I rebuild the project.

```text
1. Dockerize application
2. Test containers locally
3. Create ECR repositories
4. Push images manually once
5. Create RDS PostgreSQL
6. Configure RDS networking/security
7. Create database + schema
8. Create EKS
9. Configure kubectl
10. Enable EKS OIDC
11. Configure GitHub OIDC
12. Create IAM role for GitHub Actions
13. Create Kubernetes namespace/secrets
14. Install Argo CD
15. Configure Argo CD Application
16. Deploy frontend/backend through GitOps
17. Verify RDS connectivity
18. Verify probes
19. Test pod recovery
20. Test Argo CD self-healing
21. Deploy Netdata through Helm/GitOps
22. Capture screenshots
23. Clean up AWS resources
```

---

# 1. Prerequisites

I used Linux for the CLI workflow.

Install:

```bash
git --version
docker --version
aws --version
kubectl version --client
helm version
```

Terraform is also useful if the infrastructure is managed as code:

```bash
terraform version
```

Configure AWS:

```bash
aws configure
```

Verify:

```bash
aws sts get-caller-identity
```

---

# 2. Set Variables

I used the AWS Mumbai region:

```bash
export AWS_REGION=ap-south-1
```

Get the account ID dynamically:

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity   --query Account   --output text)
```

Set the cluster name:

```bash
export CLUSTER_NAME=<YOUR_EKS_CLUSTER_NAME>
```

Check:

```bash
echo $AWS_REGION
echo $AWS_ACCOUNT_ID
echo $CLUSTER_NAME
```

---

# 3. Dockerize the Application

The application-development part is intentionally outside this README. I start the DevOps workflow when the React frontend and Flask backend are ready to containerize.

## Backend

A typical backend image:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

Build:

```bash
docker build   -t cloudtriad-tasklane-backend:latest   ./application/backend
```

## Frontend

A typical multi-stage frontend image:

```dockerfile
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build:

```bash
docker build   -t cloudtriad-tasklane-frontend:latest   ./application/frontend
```

Verify:

```bash
docker images
```

---

# 4. Test Containers Locally

I test the images before involving Kubernetes.

Backend:

```bash
docker run --rm   -p 5000:5000   --env-file ./application/backend/.env   cloudtriad-tasklane-backend:latest
```

Health check:

```bash
curl http://localhost:5000/health
```

Frontend:

```bash
docker run --rm   -p 8080:80   cloudtriad-tasklane-frontend:latest
```

Open:

```text
http://localhost:8080
```

This gives me a clean baseline:

```text
Application works
      ↓
Docker works
      ↓
Only then move to AWS/Kubernetes
```

---

# 5. Create Amazon ECR Repositories

Create the backend repository:

```bash
aws ecr create-repository   --repository-name cloudtriad-tasklane-backend   --region $AWS_REGION
```

Create the frontend repository:

```bash
aws ecr create-repository   --repository-name cloudtriad-tasklane-frontend   --region $AWS_REGION
```

If they already exist, skip creation.

Verify:

```bash
aws ecr describe-repositories   --region $AWS_REGION
```

---

# 6. Login to ECR

```bash
aws ecr get-login-password   --region $AWS_REGION   | docker login   --username AWS   --password-stdin   $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
```

Tag:

```bash
docker tag cloudtriad-tasklane-backend:latest   $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/cloudtriad-tasklane-backend:latest
```

```bash
docker tag cloudtriad-tasklane-frontend:latest   $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/cloudtriad-tasklane-frontend:latest
```

Push:

```bash
docker push   $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/cloudtriad-tasklane-backend:latest
```

```bash
docker push   $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/cloudtriad-tasklane-frontend:latest
```

Verify:

```bash
aws ecr list-images   --repository-name cloudtriad-tasklane-backend   --region $AWS_REGION
```

---

# 7. Amazon RDS PostgreSQL

I intentionally used **Amazon RDS PostgreSQL** instead of running PostgreSQL as a Kubernetes Pod.

The reason is simple:

```text
Application workloads → Kubernetes
Database workload     → Managed RDS
```

This keeps the stateful database outside the EKS workload lifecycle.

## RDS values

Create PostgreSQL and record:

```text
DB endpoint
DB port = 5432
DB name
DB user
DB password
```

Example endpoint:

```text
tasklane.xxxxxxxxxxxx.ap-south-1.rds.amazonaws.com
```

---

# 8. RDS Networking and Security

The backend Pod must be able to reach RDS on TCP port `5432`.

Conceptually:

```text
EKS Worker Node / Pod Network
          │
          │ TCP 5432
          ▼
RDS Security Group
          │
          ▼
Amazon RDS PostgreSQL
```

The RDS security group should allow PostgreSQL traffic only from the appropriate application/network security group or CIDR required by the deployment.

Avoid:

```text
0.0.0.0/0 → 5432
```

for a real deployment.

After changing security groups, verify the actual network path instead of assuming it works.

---

# 9. Create the Database and Schema

Connect to RDS using `psql`:

```bash
psql   -h <RDS_ENDPOINT>   -p 5432   -U <DATABASE_USER>   -d <DATABASE_NAME>
```

Enter the password when prompted.

Check databases/tables:

```sql
\l
```

```sql
\dt
```

The schema must match the models expected by the Flask backend.

For example, a generic schema could look like:

```sql
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS tasks (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(50) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Verify:

```sql
\dt
```

Inspect:

```sql
\d users
\d tasks
```

Test:

```sql
SELECT * FROM users;
SELECT * FROM tasks;
```

> The SQL above demonstrates the process. For an exact reproduction, use the schema required by the actual Tasklane application.

---

# 10. Backend → RDS Configuration

The backend receives:

```text
DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
```

The application should read these from the environment:

```python
import os

DB_HOST = os.environ["DB_HOST"]
DB_PORT = os.environ["DB_PORT"]
DB_NAME = os.environ["DB_NAME"]
DB_USER = os.environ["DB_USER"]
DB_PASSWORD = os.environ["DB_PASSWORD"]
```

I do not put the real password in Python source code.

The final connection path is:

```text
Backend Pod
   ↓
Kubernetes Secret
   ↓
Environment variables
   ↓
Flask DB configuration
   ↓
RDS PostgreSQL
```

---

# 11. Create EKS

Create the cluster using the infrastructure method used by the project.

For an `eksctl` workflow, a simple example is:

```bash
eksctl create cluster   --name $CLUSTER_NAME   --region $AWS_REGION   --nodes 1   --node-type t3.medium
```

> Choose the worker instance type according to the current AWS pricing and account limits. The instance type above is only an example and is not a requirement of Cloud Triad.

Verify:

```bash
aws eks describe-cluster   --name $CLUSTER_NAME   --region $AWS_REGION   --query 'cluster.status'
```

Expected:

```text
"ACTIVE"
```

---

# 12. Configure kubectl

```bash
aws eks update-kubeconfig   --region $AWS_REGION   --name $CLUSTER_NAME
```

Verify:

```bash
kubectl config current-context
```

```bash
kubectl get nodes
```

```bash
kubectl cluster-info
```

---

# 13. Enable EKS OIDC

EKS OIDC and GitHub OIDC are different.

### EKS OIDC

Used for Kubernetes workloads that need AWS IAM permissions.

### GitHub OIDC

Used by GitHub Actions to assume an AWS IAM role.

For EKS, obtain the issuer:

```bash
aws eks describe-cluster   --name $CLUSTER_NAME   --region $AWS_REGION   --query 'cluster.identity.oidc.issuer'   --output text
```

Associate the provider:

```bash
eksctl utils associate-iam-oidc-provider   --cluster $CLUSTER_NAME   --region $AWS_REGION   --approve
```

Verify:

```bash
aws iam list-open-id-connect-providers
```

The model is:

```text
Kubernetes ServiceAccount
          ↓
      EKS OIDC
          ↓
       IAM Role
          ↓
       AWS API
```

This is the basis of IRSA.

---

# 14. GitHub Actions OIDC

For CI, I do not store long-lived AWS access keys.

Instead:

```text
GitHub Actions
      │
      │ OIDC token
      ▼
GitHub OIDC Provider
      │
      ▼
AWS IAM Trust Policy
      │
      ▼
IAM Role
      │
      ▼
Amazon ECR
```

The GitHub workflow needs:

```yaml
permissions:
  contents: read
  id-token: write
```

`id-token: write` allows the workflow to request an OIDC token.

---

# 15. Create GitHub OIDC Provider in AWS

Check:

```bash
aws iam list-open-id-connect-providers
```

The provider URL is:

```text
https://token.actions.githubusercontent.com
```

The STS audience is:

```text
sts.amazonaws.com
```

If the provider is already present in the account, do not create a duplicate.

---

# 16. Create the GitHub Actions IAM Role

The role should trust GitHub's OIDC provider.

A simplified trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:<OWNER>/<REPOSITORY>:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Replace:

```text
<ACCOUNT_ID>
<OWNER>
<REPOSITORY>
```

with the real values.

The important security decision is restricting the trust policy to the intended repository and branch rather than trusting every GitHub repository.

---

# 17. ECR Permissions for GitHub Actions

The CI role needs permissions required to publish images.

Typical permissions:

```text
ecr:GetAuthorizationToken
ecr:BatchCheckLayerAvailability
ecr:CompleteLayerUpload
ecr:InitiateLayerUpload
ecr:PutImage
ecr:UploadLayerPart
```

I avoid using administrator permissions for the CI role.

---

# 18. GitHub Actions Workflow

The CI pipeline follows:

```text
Push
 ↓
Checkout
 ↓
Install dependencies
 ↓
Test
 ↓
Build Docker images
 ↓
Request GitHub OIDC token
 ↓
Assume AWS IAM role
 ↓
Login to ECR
 ↓
Push images
 ↓
Update GitOps image reference
```

A simplified AWS authentication step:

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
      aws-region: ap-south-1
```

No long-lived:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

is required.

---

# 19. GitOps Token

If the CI workflow needs to update another Git repository, I use a GitHub secret such as:

```yaml
token: ${{ secrets.GITOPS_TOKEN }}
```

The actual token is stored in GitHub Secrets and never committed.

If the final project is operated as a monorepo, the workflow can instead commit the updated GitOps files inside the same repository and may not need a cross-repository token.

---

# 20. Kubernetes Namespace and Secret

Create the application namespace:

```bash
kubectl create namespace tasklane
```

Create the database secret:

```bash
kubectl create secret generic tasklane-db-secret   -n tasklane   --from-literal=DB_HOST='<RDS_ENDPOINT>'   --from-literal=DB_PORT='5432'   --from-literal=DB_NAME='<DATABASE_NAME>'   --from-literal=DB_USER='<DATABASE_USER>'   --from-literal=DB_PASSWORD='<DATABASE_PASSWORD>'
```

Verify metadata only:

```bash
kubectl get secret tasklane-db-secret -n tasklane
```

Never commit the actual secret values.

---

# 21. Backend Deployment

The backend Deployment references the ECR image and Secret:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tasklane-backend
  namespace: tasklane

spec:
  replicas: 1

  selector:
    matchLabels:
      app: tasklane-backend

  template:
    metadata:
      labels:
        app: tasklane-backend

    spec:
      containers:
        - name: backend
          image: <BACKEND_ECR_IMAGE>

          ports:
            - containerPort: 5000

          env:
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: tasklane-db-secret
                  key: DB_HOST

            - name: DB_PORT
              valueFrom:
                secretKeyRef:
                  name: tasklane-db-secret
                  key: DB_PORT

            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: tasklane-db-secret
                  key: DB_NAME

            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: tasklane-db-secret
                  key: DB_USER

            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: tasklane-db-secret
                  key: DB_PASSWORD
```

The real project manifest should be used instead of copying this example blindly.

---

# 22. Frontend Deployment

The frontend Deployment references the frontend ECR image:

```yaml
containers:
  - name: frontend
    image: <FRONTEND_ECR_IMAGE>

    ports:
      - containerPort: 80
```

The frontend is exposed through a Kubernetes Service.

The backend is exposed through its own Service.

---

# 23. Install Argo CD

Create:

```bash
kubectl create namespace argocd
```

Install Argo CD using the official installation manifest/version selected for the project.

Verify:

```bash
kubectl get pods -n argocd
```

```bash
kubectl get deployments -n argocd
```

Wait until the Argo CD components are healthy.

---

# 24. Access Argo CD

For local administration:

```bash
kubectl port-forward   svc/argocd-server   -n argocd   8080:443
```

Open:

```text
https://localhost:8080
```

Get the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret   -o jsonpath="{.data.password}"   | base64 -d
```

---

# 25. Configure the Argo CD Application

Conceptually:

```text
Git repository
      ↓
   Argo CD
      ↓
Desired Kubernetes state
      ↓
Amazon EKS
```

Example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: tasklane
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/<OWNER>/<REPOSITORY>.git
    targetRevision: main
    path: gitops/apps/tasklane

  destination:
    server: https://kubernetes.default.svc
    namespace: tasklane

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
```

Apply:

```bash
kubectl apply -f gitops/argocd/tasklane-application.yaml
```

Check:

```bash
kubectl get applications -n argocd
```

Target state:

```text
tasklane   Synced   Healthy
```

---

# 26. Deploy the Application Through GitOps

Once Argo CD is configured:

```bash
kubectl get applications -n argocd
```

Check:

```bash
kubectl get all -n tasklane
```

Check Pods:

```bash
kubectl get pods -n tasklane
```

Check Services:

```bash
kubectl get svc -n tasklane
```

Check logs:

```bash
kubectl logs -n tasklane   -l app=tasklane-backend   --tail=100
```

```bash
kubectl logs -n tasklane   -l app=tasklane-frontend   --tail=100
```

---

# 27. Verify Backend → RDS

The backend must successfully connect to RDS.

If it fails, I check:

```text
RDS status
   ↓
RDS endpoint
   ↓
Port 5432
   ↓
Security group
   ↓
Database name
   ↓
Username/password
   ↓
Kubernetes Secret
   ↓
Backend environment
   ↓
Flask DB connection
```

This is much easier than debugging everything at once.

---

# 28. Health Probes

I configured:

```text
Startup Probe
Readiness Probe
Liveness Probe
```

### Startup

Allows the application to initialize.

### Readiness

Controls whether the Pod should receive traffic.

### Liveness

Detects an unhealthy application and allows Kubernetes to restart it.

Example:

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 5000
  periodSeconds: 5
  failureThreshold: 30

readinessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 5
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 30
  periodSeconds: 20
```

---

# 29. Kubernetes Self-Recovery Test

I tested actual recovery.

Check:

```bash
kubectl get pods -n tasklane
```

Delete backend Pod:

```bash
kubectl delete pod   -n tasklane   -l app=tasklane-backend
```

Watch:

```bash
kubectl get pods -n tasklane -w
```

The flow is:

```text
Pod deleted
   ↓
ReplicaSet detects missing replica
   ↓
Replacement Pod created
   ↓
Container starts
   ↓
Startup probe
   ↓
Readiness probe
   ↓
Pod Ready
```

This demonstrates Kubernetes reconciliation in practice.

---

# 30. Argo CD Drift Detection and Self-Healing

Git says:

```yaml
replicas: 1
```

I deliberately changed the live state:

```bash
kubectl scale deployment tasklane-backend   -n tasklane   --replicas=2
```

Now:

```text
Git desired state = 1
Live state         = 2
```

Argo CD detects the drift.

Check:

```bash
kubectl get application tasklane -n argocd
```

The state may temporarily become:

```text
OutOfSync
```

With automated self-healing:

```text
OutOfSync
   ↓
Argo CD reconciliation
   ↓
replicas restored to Git value
   ↓
Synced / Healthy
```

This is one of the most important GitOps demonstrations in the project.

---

# 31. Netdata Observability

I used Netdata as the observability layer.

The deployment contains:

```text
Netdata Parent
      │
      ├── Netdata Child
      │
      └── Kubernetes State
```

It provides visibility into:

- Node health
- CPU
- Memory
- Disk
- Network
- Kubernetes state
- Pods/workloads
- Containers
- System metrics

---

# 32. Netdata Through Helm + GitOps

The monitoring configuration lives under:

```text
gitops/monitoring/
```

Netdata is deployed with Helm and managed through Argo CD.

The architecture is:

```text
GitOps
  ↓
Argo CD
  ↓
Helm
  ↓
Netdata
  ↓
Monitoring
```

This keeps the observability configuration reproducible.

---

# 33. Access Netdata

Check:

```bash
kubectl get pods -n monitoring
```

Expected:

```text
netdata-child-...       Running
netdata-k8s-state-...   Running
netdata-parent-...      Running
```

Check service:

```bash
kubectl get svc -n monitoring
```

For local access:

```bash
kubectl port-forward   svc/netdata   -n monitoring   19999:19999
```

Open:

```text
http://localhost:19999
```

---

# 34. Verification Checklist

## EKS

```bash
kubectl get nodes
```

## Tasklane

```bash
kubectl get pods -n tasklane
kubectl get svc -n tasklane
```

## Argo CD

```bash
kubectl get applications -n argocd
```

Expected:

```text
Synced
Healthy
```

## Monitoring

```bash
kubectl get pods -n monitoring
```

## ECR

```bash
aws ecr describe-repositories   --region $AWS_REGION
```

## RDS

```bash
aws rds describe-db-instances   --region $AWS_REGION   --query 'DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus]'   --output table
```

## Resource usage

```bash
kubectl top nodes
```

```bash
kubectl top pods -n tasklane
```

---

# 35. Security Checklist

Before publishing the repository:

```bash
git status
```

Search for secrets:

```bash
git grep -nEi 'AKIA[0-9A-Z]{16}|AWS_SECRET_ACCESS_KEY|AWS_ACCESS_KEY_ID|glc_[A-Za-z0-9_-]+|password\s*[:=]'
```

Also check:

```text
.env
*.pem
*.key
credentials
terraform.tfstate
terraform.tfstate.backup
```

The public repository should contain placeholders such as:

```text
DB_PASSWORD=change-me
SECRET_KEY=change-me
```

not real credentials.

The workflow may safely contain:

```yaml
token: ${{ secrets.GITOPS_TOKEN }}
```

because the secret value is stored by GitHub, not in the repository.

---

# 36. Important Security Design

My identity flow is intentionally split:

```text
                 AWS
                  │
       ┌──────────┴──────────┐
       │                     │
 GitHub OIDC             EKS OIDC
       │                     │
       ▼                     ▼
GitHub Actions          Kubernetes Pod
       │                     │
       ▼                     ▼
   IAM Role              IAM Role
       │                     │
       ▼                     ▼
      ECR                  AWS APIs
```

This is important because **GitHub OIDC and EKS OIDC solve different problems**.

- GitHub OIDC → CI/CD authentication.
- EKS OIDC → Kubernetes workload authentication to AWS.

Neither requires putting long-lived AWS credentials into application source code.

---

# 37. Troubleshooting

## ImagePullBackOff

```bash
kubectl describe pod <POD> -n tasklane
```

Check:

```text
Image name
Image tag
ECR repository
ECR permissions
Node authentication
```

Verify:

```bash
aws ecr list-images   --repository-name cloudtriad-tasklane-backend   --region $AWS_REGION
```

---

## Backend Not Ready

```bash
kubectl describe pod <POD> -n tasklane
```

```bash
kubectl logs <POD> -n tasklane
```

Check:

```text
/health
Port 5000
Startup probe
Readiness probe
Database connection
Environment variables
```

---

## RDS Connection Failure

Check:

```text
RDS status
Endpoint
Port 5432
Security group
Database
Username
Password
Kubernetes Secret
Backend environment
```

---

## Argo CD OutOfSync

```bash
kubectl get application tasklane -n argocd
```

Then:

```bash
kubectl describe application tasklane -n argocd
```

Typical causes:

```text
Git changed
Live state changed
Invalid YAML
Missing resource
Wrong image
Helm rendering error
CRD dependency
```

---

## Helm Rendering Error

Render locally:

```bash
helm template   <RELEASE_NAME>   <CHART>   --namespace <NAMESPACE>   -f <VALUES_FILE>
```

If the local render fails, Argo CD will normally fail to render it too.

---

## PVC Pending

```bash
kubectl get pvc -n monitoring
```

```bash
kubectl describe pvc <PVC> -n monitoring
```

```bash
kubectl get storageclass
```

Check the complete chain:

```text
PVC
 ↓
StorageClass
 ↓
Provisioner
 ↓
EBS
```

---

# 38. Cleanup — Delete Everything Safely

I only delete resources that belong to Cloud Triad.

Before cleanup, save all screenshots and documentation.

Check the cluster:

```bash
kubectl get pods -A
```

Check Argo CD:

```bash
kubectl get applications -n argocd
```

---

## 38.1 Delete EKS

If the cluster was created with `eksctl`:

```bash
eksctl delete cluster   --name $CLUSTER_NAME   --region $AWS_REGION   --wait
```

Verify:

```bash
aws eks list-clusters   --region $AWS_REGION
```

---

## 38.2 Delete RDS

List databases first:

```bash
aws rds describe-db-instances   --region $AWS_REGION   --query 'DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus]'   --output table
```

Delete only the intended Cloud Triad DB:

```bash
aws rds delete-db-instance   --db-instance-identifier <RDS_IDENTIFIER>   --skip-final-snapshot   --region $AWS_REGION
```

I use `--skip-final-snapshot` only when the data is no longer required.

---

## 38.3 Check Load Balancers

```bash
aws elbv2 describe-load-balancers   --region $AWS_REGION   --query 'LoadBalancers[*].[LoadBalancerName,State.Code]'   --output table
```

---

## 38.4 Check NAT Gateways

NAT Gateways can continue generating charges:

```bash
aws ec2 describe-nat-gateways   --region $AWS_REGION   --filter Name=state,Values=available
```

Delete only the Cloud Triad NAT Gateway if one remains.

---

## 38.5 Check Unattached EBS Volumes

```bash
aws ec2 describe-volumes   --region $AWS_REGION   --filters Name=status,Values=available   --query 'Volumes[*].[VolumeId,Size,State,Tags]'   --output table
```

Delete only volumes belonging to the project.

---

## 38.6 ECR

Keep ECR if I want the images for portfolio/reference purposes.

Otherwise:

```bash
aws ecr delete-repository   --repository-name cloudtriad-tasklane-backend   --region $AWS_REGION   --force
```

```bash
aws ecr delete-repository   --repository-name cloudtriad-tasklane-frontend   --region $AWS_REGION   --force
```

---

## 38.7 IAM

Only remove IAM resources created specifically for Cloud Triad:

```text
GitHub Actions IAM role
Cloud Triad IRSA roles
Cloud Triad custom policies
Cloud Triad OIDC configuration if no longer required
```

Do not remove shared IAM resources without checking their dependencies.

---

## 38.8 Final Billing Check

After cleanup:

```bash
aws eks list-clusters --region $AWS_REGION
```

```bash
aws rds describe-db-instances --region $AWS_REGION
```

```bash
aws elbv2 describe-load-balancers --region $AWS_REGION
```

Then check AWS Billing/Cost Management.

---

# 39. What I Tested

I did not stop at seeing green Pods.

I deliberately tested:

### Kubernetes recovery

```text
Delete Pod
   ↓
Kubernetes recreates Pod
   ↓
Pod becomes Ready
```

### Argo CD drift recovery

```text
Git says 1 replica
   ↓
Manually scale to 2
   ↓
Argo CD detects drift
   ↓
Argo CD restores Git state
```

### Database integration

```text
Backend
   ↓
Kubernetes Secret
   ↓
RDS PostgreSQL
   ↓
Application schema
```

### CI authentication

```text
GitHub Actions
   ↓
OIDC
   ↓
AWS IAM Role
   ↓
ECR
```

### Observability

```text
EKS
   ↓
Netdata
   ↓
Node + Kubernetes + workload visibility
```

---

# 40. Why I Chose This Architecture

I wanted the project to represent a realistic DevOps workflow rather than a collection of tools.

## Managed database

Instead of:

```text
PostgreSQL Pod
```

I used:

```text
Amazon RDS PostgreSQL
```

This separates database lifecycle from application lifecycle.

## GitOps

Instead of repeatedly running:

```bash
kubectl apply -f ...
```

I use:

```text
Git
 ↓
Argo CD
 ↓
EKS
```

## OIDC

Instead of long-lived AWS credentials:

```text
GitHub
 ↓
OIDC
 ↓
IAM Role
```

## Kubernetes recovery

Instead of assuming Kubernetes is self-healing:

```text
Delete workload
 ↓
Observe recovery
```

## Observability

Instead of installing monitoring first and never validating it, I added Netdata after the application deployment was stable and verified the actual dashboard.

---

# 41. Project Lifecycle

The complete project can be remembered as:

```text
APPLICATION
    ↓
DOCKER
    ↓
ECR
    ↓
RDS
    ↓
EKS
    ↓
OIDC
    ↓
GITHUB ACTIONS
    ↓
GITOPS
    ↓
ARGO CD
    ↓
TASKLANE
    ↓
PROBES
    ↓
SELF-HEALING
    ↓
NETDATA
    ↓
VERIFICATION
    ↓
CLEANUP
```

Or simply:

```text
CODE
 ↓
CONTAINER
 ↓
CI
 ↓
REGISTRY
 ↓
GITOPS
 ↓
CD
 ↓
KUBERNETES
 ↓
DATABASE
 ↓
OBSERVABILITY
 ↓
RECOVERY
 ↓
CLEANUP
```

---

# 42. What I Learned

The biggest lesson from Cloud Triad was that DevOps is not about knowing isolated commands.

The real learning came from connecting the pieces.

```text
Docker
  ↓
How do I package the application?

GitHub Actions
  ↓
How do I automate the build?

OIDC + IAM
  ↓
How does CI access AWS without static credentials?

ECR
  ↓
Where do the images live?

EKS
  ↓
Where does the application run?

RDS
  ↓
Where does the persistent data live?

Argo CD
  ↓
How does Git become the desired state?

Kubernetes probes
  ↓
How does the platform know whether the application is healthy?

Self-healing
  ↓
What happens when something fails?

Netdata
  ↓
How do I see what is happening?

Cleanup
  ↓
How do I safely remove the cloud resources?
```

I also learned that troubleshooting is a major part of cloud engineering.

During this project I had to reason about:

- ECR image pulls
- AWS IAM permissions
- GitHub OIDC
- Kubernetes scheduling
- Helm rendering
- Argo CD synchronization
- Kubernetes CRDs
- PersistentVolumeClaims
- RDS connectivity
- Health probes
- Pod recovery
- GitOps drift
- Monitoring deployment

Those problems were not distractions from the project — they were some of the most valuable parts of it.

---

# 43. Final Result

Cloud Triad gives me an end-to-end workflow:

```text
                  CLOUD TRIAD

                    GitHub
                       │
                       ▼
               GitHub Actions
                       │
                 GitHub OIDC
                       │
                       ▼
                   AWS IAM
                       │
                       ▼
                   Amazon ECR
                       │
                       ▼
                  GitOps State
                       │
                       ▼
                    Argo CD
                       │
                       ▼
                  Amazon EKS
                 ┌─────┴─────┐
                 ▼           ▼
              Frontend     Backend
                              │
                              ▼
                         Amazon RDS
                          PostgreSQL

                     EKS Observability
                            │
                            ▼
                          Netdata
```

The project demonstrates:

- 3-tier architecture
- Docker containerization
- Amazon ECR
- Amazon EKS
- Amazon RDS PostgreSQL
- Database schema creation
- GitHub Actions CI/CD
- GitHub Actions OIDC
- AWS IAM
- EKS OIDC / IRSA concepts
- Kubernetes Deployments
- Kubernetes Services
- Kubernetes Secrets
- Startup/readiness/liveness probes
- Kubernetes self-recovery
- GitOps
- Argo CD
- Drift detection
- Self-healing
- Helm
- Netdata observability
- AWS cleanup

---

# 👨‍💻 Author

**Dharanikumar N K**

Cloud / DevOps learner focused on:

- AWS
- Kubernetes
- Docker
- CI/CD
- GitOps
- Infrastructure as Code
- Cloud Observability

---

## ⭐ Cloud Triad

**3-Tier Application → Docker → GitHub Actions → ECR → GitOps → Argo CD → EKS → RDS → Netdata**

Built to understand the complete journey from **"it works locally"** to a reproducible, automated and observable cloud deployment.

