# CI/CD Automation with GitHub Actions and AWS OIDC

## 1. Overview

This project uses GitHub Actions to automate application build and deployment workflows.

CI/CD automation helps streamline application delivery, reduce repetitive manual tasks and maintain consistency across deployments.

## 2. Technologies Used

- GitHub Actions – CI/CD workflow automation.
- Git and GitHub – Source code management.
- Docker – Application containerization.
- Amazon ECR – Container image registry.
- AWS IAM – Identity and access management.
- AWS OIDC – Secure authentication between GitHub Actions and AWS.
- Amazon EKS – Kubernetes application platform.

## 3. Frontend CI/CD

**Repository:** [Frontend Application](https://github.com/Lakshmi1031/Major_Project_Frontend_lakshmiyadav.online)

The frontend repository includes GitHub Actions automation for frontend deployment.

Key AWS services:
- Amazon S3
- Amazon CloudFront
- AWS IAM
- AWS OIDC

The deployment workflow supports publishing frontend application updates and CloudFront cache invalidation.

## 4. Backend CI/CD

**Repository:** [Backend Application](https://github.com/Lakshmi1031/lakshmi-backend)

The backend repository includes Docker-based application build configurations and GitHub Actions workflows.

Key implementation components:
- Backend application build.
- Docker image creation.
- Container image management.
- Amazon ECR integration.
- Kubernetes deployment workflow.

## 5. Secure AWS Authentication Using OIDC

GitHub Actions uses OpenID Connect (OIDC) to authenticate with AWS without storing long-lived AWS access keys as GitHub secrets.

Authentication workflow:

1. GitHub Actions requests an OIDC token.
2. AWS IAM validates the configured identity and trust policy.
3. AWS STS provides temporary security credentials through role assumption.
4. GitHub Actions uses the temporary credentials to access authorized AWS resources.

Benefits:
- No need to store long-lived AWS access keys.
- Temporary credentials.
- IAM-based access control.
- Improved credential security.

## 6. Infrastructure Automation

**Repository:** [Terraform Infrastructure](https://github.com/Lakshmi1031/production-eks-devops-platform)

Terraform infrastructure automation is maintained separately from application source code.

The repository includes Terraform configurations and GitHub Actions workflows for infrastructure-related automation.

## 7. CI/CD Workflow Overview

The overall application delivery workflow is designed around the following components:

1. Developers maintain application code in GitHub.
2. GitHub Actions executes the configured workflows.
3. Application build and Docker image creation are automated where configured.
4. AWS authentication is performed using OIDC.
5. Container images are published to Amazon ECR.
6. Kubernetes application delivery is managed through Helm and Argo CD.

## 8. Source Code

- [Frontend CI/CD](https://github.com/Lakshmi1031/Major_Project_Frontend_lakshmiyadav.online)
- [Backend CI/CD](https://github.com/Lakshmi1031/lakshmi-backend)
- [Terraform Automation](https://github.com/Lakshmi1031/production-eks-devops-platform)

## 9. Infrastructure Status

The AWS infrastructure has been decommissioned to avoid ongoing cloud charges. The GitHub Actions workflows and project source code remain available for technical review.
