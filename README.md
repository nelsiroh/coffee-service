# coffee-service
A cloud-agnostic, containerized microservice that provides an OLTP backend for managing customers, orders, and coffee menu items. The project includes a Node.js API, a React frontend, a MySQL transactional database, and Terraform infrastructure targeting both AWS and Azure.
---

## Overview

The **coffee-service** application is designed as a portable microservice that can run locally via Docker Compose or deploy to multiple cloud environments. The architecture uses a functional-module Terraform layout with cloud-specific submodules for AWS and Azure.

Future phases will add an OLAP analytics layer, ETL pipelines, and Parquet-based data lake storage, but Phase 1 focuses exclusively on the OLTP service.

---

## Features

### Application
- Node.js backend (REST API)
- React frontend (admin UI for customers, menu items, and orders)
- MySQL database (OLTP)
- Local Docker Compose environment
- OpenAPI specification for the backend service

### Cloud-Agnostic Deployment
- Identical application container images deployed on:
  - **AWS** (ECS Fargate + RDS MySQL)
  - **Azure** (Azure Container Apps + MySQL Flexible Server)

### Infrastructure-as-Code
- Terraform root orchestrator at `/infra/main.tf`
- Global tfvars structure aligned with environment separation
- Functional modules containing cloud-specific submodules

---

## Repository Structure
```
coffee-service/
├── app/
│   ├── backend/
│   └── frontend/
│
├── docker/
│   ├── docker-compose.dev.yml
│   └── docker-compose.local.yml
│
└── infra/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ├── providers.tf
    │
    ├── global/
    │   └── global.tfvars
    │
    ├── aws/
    │   └── env/
    │       └── dev/
    │           └── us-east-2/
    │               ├── account.tfvars
    │               ├── regional.tfvars
    │               └── terraform.auto.tfvars
    │
    ├── azure/
    │   └── env/
    │       └── dev/
    │           └── centralus/
    │               ├── account.tfvars
    │               ├── regional.tfvars
    │               └── terraform.auto.tfvars
    │
    └── modules/
        ├── network/
        │   ├── aws/
        │   └── azure/
        │
        ├── compute/
        │   ├── ecs/
        │   └── container_apps/
        │
        ├── database/
        │   └── mysql/
        │       ├── aws/
        │       └── azure/
        │
        ├── registry/
        │   ├── ecr/
        │   └── acr/
        │
        └── identity/
            ├── aws/
            └── azure/
```

---

## Local Development

Local development uses Docker Compose:

```bash
cd docker
docker-compose -f docker-compose.dev.yml up --build
```

Services included in the local environment:

- **API service** (Node.js backend)
- **React frontend**
- **MySQL database** (development instance)

Environment variables for the backend and frontend are provided through `.env` files located in:

```
app/backend/.env
app/frontend/.env
```

---

## Deploying Infrastructure (Terraform)

All Terraform operations are executed from the `/infra` directory.

### AWS Deployment (Example)

```bash
cd infra

terraform init
terraform plan \
  -var-file=global/global.tfvars \
  -var-file=aws/env/dev/us-east-2/account.tfvars \
  -var-file=aws/env/dev/us-east-2/regional.tfvars \
  -var-file=aws/env/dev/us-east-2/terraform.auto.tfvars
```

### Azure Deployment (Example)

```bash
cd infra

terraform init
terraform plan \
  -var-file=global/global.tfvars \
  -var-file=azure/env/dev/centralus/account.tfvars \
  -var-file=azure/env/dev/centralus/regional.tfvars \
  -var-file=azure/env/dev/centralus/terraform.auto.tfvars
```

Terraform automatically selects the cloud-specific submodules based on the module source paths.

---

## Deployment Workflow

1. Build and push backend and frontend container images  
2. Apply Terraform to deploy cloud infrastructure  
3. Container services (ECS or Azure Container Apps) pull the latest images  
4. The application becomes accessible through the generated load balancer or ingress endpoint  

A GitHub Actions CI/CD workflow may be added later for automation across both clouds.

---

## Roadmap

### **Phase 1 — Core Microservice**
- Backend API  
- Frontend UI  
- MySQL schema  
- Local Docker Compose environment  
- Terraform modules for AWS and Azure  

### **Phase 2 — Analytics Layer (Future)**
- ETL pipelines  
- S3 data lake using Parquet  
- DuckDB OLAP engine  
- dbt models  
- Reporting API or dashboard  

### **Phase 3 — Observability**
- AWS CloudWatch and Azure Application Insights  
- Metrics, logs, error tracking  
- End-to-end tracing  

---

## License

MIT License.

---

## Status

**Active development** — Phase 1 (OLTP microservice) is currently in progress.

