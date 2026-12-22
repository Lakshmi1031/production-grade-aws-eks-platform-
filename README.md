# Production-Grade AWS EKS Platform with Secure CI/CD and GitOps Automation

## Project Overview

This project demonstrates the design and implementation of a production-style three-tier web application infrastructure on AWS using Infrastructure as Code (IaC), containerization, Kubernetes orchestration, secure CI/CD pipelines and GitOps automation.

The infrastructure is provisioned using Terraform, applications are containerized using Docker and deployed on Amazon EKS using Helm charts. GitHub Actions automates the CI/CD workflow with AWS OIDC authentication, while Argo CD manages GitOps-based application synchronization.


## AWS Architecture Diagram

The following diagram illustrates the overall AWS infrastructure, CI/CD automation and GitOps deployment workflow.

![AWS EKS Architecture](docs/architecture/aws-eks-architecture.png)


## Architecture & Technology Stack

| Component | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| Infrastructure as Code | Terraform |
| Frontend Hosting & Delivery | Amazon S3, CloudFront |
| DNS & SSL | Route 53, AWS Certificate Manager |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| Container Orchestration | Amazon EKS, Kubernetes |
| Application Deployment | Helm |
| CI/CD | GitHub Actions |
| Secure AWS Authentication | GitHub OIDC |
| GitOps | Argo CD |
| Database | Amazon RDS (PostgreSQL) |
| Monitoring | Prometheus, Grafana |
| Logging | Loki, Promtail |

## Project Implementation

### 1. AWS Infrastructure Provisioning
- Provisioned AWS infrastructure using Terraform.
- Organized infrastructure into components for DNS, ACM, networking and Kubernetes orchestration.
- Configured VPC networking with public and private subnets.
- Configured Amazon EKS and supporting AWS resources.

### 2. Application Containerization & Deployment
- Developed and maintained separate frontend and backend application repositories.
- Containerized application components using Docker.
- Stored container images in Amazon ECR.
- Deployed application workloads on Amazon EKS using Kubernetes and Helm.

### 3. CI/CD Automation
- Implemented CI/CD pipelines using GitHub Actions.
- Configured GitHub OIDC for secure AWS authentication without storing long-lived AWS access keys.
- Automated Docker image build and push workflows to Amazon ECR.

### 4. GitOps with Argo CD
- Implemented Argo CD for GitOps-based application delivery.
- Used Helm-based Kubernetes configurations for application deployment.
- Configured application synchronization through Argo CD.

### 5. Monitoring & Logging
- Integrated Prometheus and Grafana for monitoring and visualization.
- Configured Loki and Promtail for centralized log collection and analysis.

## Repository Directory

The project is maintained across the following dedicated repositories:

| Component | Source Code |
|---|---|
| Frontend Application | [Major_Project_Frontend](https://github.com/Lakshmi1031/Major_Project_Frontend_lakshmiyadav.online) |
| Backend Application | [lakshmi-backend](https://github.com/Lakshmi1031/lakshmi-backend) |
| Terraform Infrastructure | [production-eks-devops-platform](https://github.com/Lakshmi1031/production-eks-devops-platform) |
| Helm Charts | [lakshmi-helm-charts](https://github.com/Lakshmi1031/lakshmi-helm-charts) |

## Key DevOps Skills Demonstrated

- AWS Cloud Infrastructure Management
- Terraform Infrastructure as Code
- Docker Containerization
- Kubernetes & Amazon EKS
- Helm Charts
- GitHub Actions CI/CD
- AWS OIDC Authentication
- Argo CD & GitOps
- Prometheus & Grafana Monitoring
- Loki & Promtail Logging
- Linux and Git

## Author

**Lakshmi Yadav**

- GitHub: [Lakshmi1031](https://github.com/Lakshmi1031)
- LinkedIn: [Lakshmi Yadav](https://linkedin.com/in/lakshmi-yadav)
- Portfolio: [lakshmiyadav.online](https://lakshmiyadav.online)
