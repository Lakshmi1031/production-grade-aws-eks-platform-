# GitOps Deployment with Argo CD

## Overview

This project uses Argo CD to implement a GitOps-based deployment approach for managing Kubernetes application deployments on Amazon EKS.

Git serves as the source of truth for Kubernetes deployment configuration. Argo CD monitors the configured Git repository and helps keep the Kubernetes cluster aligned with the desired application state.

## GitOps Workflow

1. Application deployment configurations are maintained in the Git repository.
2. Helm charts define the Kubernetes application resources.
3. Argo CD connects to the configured Git repository.
4. Argo CD uses the repository's application configuration to manage deployments.
5. Kubernetes resources are deployed and managed in the EKS cluster through Argo CD.

## Helm Chart Integration

The project maintains Helm charts in a separate repository:

**Repository:** https://github.com/Lakshmi1031/lakshmi-helm-charts

Helm charts help organize and manage Kubernetes application configurations and deployment resources.

## Benefits of GitOps

- Git-based version control for deployment configurations.
- Consistent and repeatable application deployments.
- Better visibility into application deployment state.
- Easier tracking and review of configuration changes.
- Simplified Kubernetes deployment management.

## Infrastructure Status

The AWS EKS infrastructure used during project implementation has been decommissioned to avoid ongoing cloud costs. The GitOps configuration and project source code are retained in the repositories for review.
