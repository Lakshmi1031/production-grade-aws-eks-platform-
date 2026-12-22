# Monitoring and Logging

## Overview

The project includes a monitoring and logging stack designed to provide visibility into Kubernetes workloads, cluster health, and application performance.

## Monitoring Tools

### Prometheus
Prometheus is used for collecting and storing monitoring metrics from Kubernetes components and workloads.

### Grafana
Grafana provides dashboards to visualize metrics and monitor infrastructure and application health.

### kube-prometheus-stack
The kube-prometheus-stack Helm deployment provides an integrated monitoring setup for Kubernetes using Prometheus, Grafana, and related monitoring components.

## Logging Tools

### Loki
Loki is used as the log aggregation component.

### Promtail
Promtail is configured as a log collection agent to gather logs and forward them to Loki.

## Monitoring and Logging Flow

1. Kubernetes workloads and cluster components generate metrics and logs.
2. Prometheus collects monitoring metrics.
3. Grafana provides dashboards for metric visualization.
4. Promtail collects logs from Kubernetes workloads.
5. Loki stores and makes collected logs available for querying.

## Benefits

- Improved visibility into Kubernetes cluster health.
- Centralized metrics monitoring.
- Application and infrastructure log aggregation.
- Easier troubleshooting and incident investigation.
- Better understanding of workload performance.

## Infrastructure Status

The AWS EKS infrastructure used during project implementation has been decommissioned to avoid ongoing cloud costs. The project configuration and documentation are retained in GitHub for review.
