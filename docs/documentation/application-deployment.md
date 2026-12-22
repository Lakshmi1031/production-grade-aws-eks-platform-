# Application Architecture & Deployment

## 1. Overview

This project implements a three-tier web application architecture using a frontend application, backend services and a PostgreSQL database.

The application source code is maintained in separate GitHub repositories, while deployment configurations are maintained using Docker, Kubernetes and Helm.

## 2. Frontend Application

**Source Repository:** [Major_Project_Frontend](https://github.com/Lakshmi1031/Major_Project_Frontend_lakshmiyadav.online)

Technologies and services:
- AWS S3 for static frontend hosting.
- Amazon CloudFront for content delivery.
- Amazon Route 53 for DNS management.
- AWS Certificate Manager for SSL/TLS certificates.
- GitHub Actions for frontend deployment automation.
- AWS OIDC for secure authentication.

## 3. Backend Application

**Source Repository:** [lakshmi-backend](https://github.com/Lakshmi1031/lakshmi-backend)

Implementation:
- Backend application containerization using Docker.
- Dockerfile for building the application image.
- GitHub Actions workflows for automation.
- Amazon ECR for container image storage.
- Kubernetes deployment on Amazon EKS.

## 4. Database Layer

**Database:** PostgreSQL

**AWS Service:** Amazon RDS

The database layer is designed to provide persistent storage for backend application data.

## 5. Kubernetes Application Deployment

Application deployment configurations are maintained in the Helm repository.

**Helm Repository:** [lakshmi-helm-charts](https://github.com/Lakshmi1031/lakshmi-helm-charts)

Implementation:
- Kubernetes application deployment using Helm charts.
- Configuration management through Helm values.
- Application deployment on Amazon EKS.
- GitOps-based deployment synchronization using Argo CD.

## 6. Application Deployment Workflow

1. Application source code is maintained in GitHub.
2. GitHub Actions automates the configured CI/CD workflow.
3. Docker images are built for containerized application components.
4. Container images are pushed to Amazon ECR.
5. Helm charts define Kubernetes deployment configurations.
6. Argo CD manages application synchronization with the GitOps repository.

## 7. Source Code Repositories

| Component | Repository |
|---|---|
| Frontend | [Frontend Source](https://github.com/Lakshmi1031/Major_Project_Frontend_lakshmiyadav.online) |
| Backend | [Backend Source](https://github.com/Lakshmi1031/lakshmi-backend) |
| Helm Charts | [Helm & GitOps](https://github.com/Lakshmi1031/lakshmi-helm-charts) |
| Terraform | [Infrastructure Source](https://github.com/Lakshmi1031/production-eks-devops-platform) |

## 8. Infrastructure Status

The AWS infrastructure has been decommissioned to avoid ongoing cloud charges. Application source code and deployment configurations remain available for technical review.
