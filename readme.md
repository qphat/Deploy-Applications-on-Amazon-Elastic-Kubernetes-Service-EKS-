# Lab - Deploy Applications on Amazon Elastic Kubernetes Service (EKS)

This guide deploys the sample application to Amazon EKS using images stored in Amazon ECR and grants the backend pod DynamoDB permissions using IRSA (IAM Roles for Service Accounts).

## 📋 Overview

- **Frontend**: Python Flask
- **Backend**: .NET 6 (ASP.NET Core)
- **Database**: Amazon DynamoDB (`Employees` table)
- **Images**: Built from `src/DirectoryFrontend` and `src/DirectoryBackend`, pushed to ECR
- **Auth to AWS**: IRSA (pod assumes an IAM role via ServiceAccount)

![AWS Architecture Diagram](images/k8s-architecture.png)

## 📁 Project Structure

```
.
├── detail.sh
├── environment/
│   ├── cluster.yaml
│   ├── deployment-frontend.yaml
│   ├── deployment-backend.yaml
│   ├── service-frontend.yaml
│   └── service-backend.yaml
├── policy/
│   ├── dynamodb-crud-policy.json
│   └── trust-policy.json
└── src/
    ├── DirectoryBackend/      # .NET 6 API + Dockerfile
    └── DirectoryFrontend/     # Flask app + Dockerfile
```

## ⚙️ Prerequisites

- AWS CLI v2, kubectl, eksctl, and jq installed
- An AWS account with permissions for EKS, ECR, IAM, and DynamoDB
- An existing or new EKS cluster (see `environment/cluster.yaml`)

## 1) Create the DynamoDB table

```bash
aws dynamodb create-table \
  --table-name Employees \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1
```

## 2) Build and push images to ECR

Set variables:

```bash
export AWS_REGION=eu-west-2                # change as needed
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export BACKEND_REPO=directory-backend
export FRONTEND_REPO=directory-frontend
export BACKEND_IMAGE=${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${BACKEND_REPO}:v1
export FRONTEND_IMAGE=${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${FRONTEND_REPO}:v1
```

Create repositories (idempotent) and login:

```bash
aws ecr describe-repositories --repository-names ${BACKEND_REPO} --region ${AWS_REGION} >/dev/null 2>&1 || \
  aws ecr create-repository --repository-name ${BACKEND_REPO} --region ${AWS_REGION} --image-scanning-configuration scanOnPush=true

aws ecr describe-repositories --repository-names ${FRONTEND_REPO} --region ${AWS_REGION} >/dev/null 2>&1 || \
  aws ecr create-repository --repository-name ${FRONTEND_REPO} --region ${AWS_REGION} --image-scanning-configuration scanOnPush=true

aws ecr get-login-password --region ${AWS_REGION} | \
  docker login --username AWS --password-stdin ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
```

Build and push:

```bash
# Backend (.NET 6)
docker build -t ${BACKEND_IMAGE} src/DirectoryBackend
docker push ${BACKEND_IMAGE}

# Frontend (Flask)
docker build -t ${FRONTEND_IMAGE} src/DirectoryFrontend
docker push ${FRONTEND_IMAGE}
```

## 3) Configure IRSA (IAM role for ServiceAccount) for DynamoDB access

1. Replace placeholders in `policy/trust-policy.json` with your values:
   - `ACCOUNT_ID`
   - `REGION`
   - `OIDC_ID` (EKS OIDC provider ID)
   - `system:serviceaccount:default:my-app-sa` is the default namespace/serviceaccount name used below; change if needed.

   Retrieve OIDC provider ID:
   ```bash
   export CLUSTER_NAME=$(yq '.metadata.name' environment/cluster.yaml)
   export OIDC_URL=$(aws eks describe-cluster --name ${CLUSTER_NAME} --region ${AWS_REGION} --query 'cluster.identity.oidc.issuer' --output text)
   # OIDC_URL looks like: https://oidc.eks.${AWS_REGION}.amazonaws.com/id/XXXXXXXXXXXX
   export OIDC_ID=${OIDC_URL##*/}
   echo ${OIDC_ID}
   ```

2. Create the DynamoDB policy (update region/account/table ARN inside `policy/dynamodb-crud-policy.json` if needed):
   ```bash
   aws iam create-policy \
     --policy-name MyAppDynamoDBPolicy \
     --policy-document file://policy/dynamodb-crud-policy.json
   ```

3. Create the IAM role for the ServiceAccount using the trust policy:
   ```bash
   aws iam create-role \
     --role-name my-app-dynamo-role \
     --assume-role-policy-document file://policy/trust-policy.json

   aws iam attach-role-policy \
     --role-name my-app-dynamo-role \
     --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/MyAppDynamoDBPolicy
   ```

4. Create the Kubernetes ServiceAccount with the IRSA annotation:
   ```bash
   kubectl create serviceaccount my-app-sa
   kubectl annotate serviceaccount my-app-sa \
     eks.amazonaws.com/role-arn=arn:aws:iam::${ACCOUNT_ID}:role/my-app-dynamo-role --overwrite
   ```

## 4) Update Kubernetes manifests to use ECR images and IRSA

Edit your deployments to:
- Use your ECR image URIs
- Set `serviceAccountName: my-app-sa` for the backend (so it gets DynamoDB permissions)
- Remove any S3 download/bootstrap commands (images now contain the app)

Example snippets:

```yaml
# environment/deployment-backend.yaml
spec:
  template:
    spec:
      serviceAccountName: my-app-sa
      containers:
      - name: backend
        image: ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/directory-backend:v1
        env:
        - name: ASPNETCORE_URLS
          value: "http://+:80"
        ports:
        - containerPort: 80
```

```yaml
# environment/deployment-frontend.yaml
spec:
  template:
    spec:
      containers:
      - name: frontend
        image: ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/directory-frontend:v1
        env:
        - name: API_ENDPOINT
          value: "http://backend.default.svc.cluster.local"
        ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f environment/deployment-backend.yaml
kubectl apply -f environment/service-backend.yaml
kubectl apply -f environment/deployment-frontend.yaml
kubectl apply -f environment/service-frontend.yaml
```

## 5) Verify

```bash
kubectl get deployment,svc,pod -A
kubectl logs -l app=backend
kubectl logs -l app=frontend

# Frontend LoadBalancer URL
kubectl get svc frontend -o wide
```

## 🧹 Cleanup

```bash
# Delete app resources
kubectl delete -f environment/deployment-frontend.yaml || true
kubectl delete -f environment/service-frontend.yaml || true
kubectl delete -f environment/deployment-backend.yaml || true
kubectl delete -f environment/service-backend.yaml || true

# Optionally delete DynamoDB table
aws dynamodb delete-table --table-name Employees --region ${AWS_REGION} || true
```

## Notes

- Images are built from the provided Dockerfiles in `src/*` and pushed to ECR.
- IRSA is used so that pods can access DynamoDB without long-lived credentials.
- Consider adding liveness/readiness probes in the deployments for production.