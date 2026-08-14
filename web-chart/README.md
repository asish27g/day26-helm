# Day 26 — Web Helm Chart

## Purpose

Package the Day 25 Kubernetes web application as a reusable Helm chart.

## Chart

- Chart: web-chart
- Application: nginx
- Image: nginx:1.27
- Service: ClusterIP
- Service port: 80
- HPA: CPU-based
- Minimum replicas: 1
- Maximum replicas: 5
- CPU target: 50%

## Prerequisites

- Kubernetes cluster available
- Helm installed
- KUBECONFIG configured

Verify:

    kubectl get nodes
    helm version

## Validate

    helm lint web-chart

Render without installing:

    helm template web-release web-chart

## Install

Create namespace:

    kubectl create namespace day26

Install:

    helm install web-release web-chart \
      --namespace day26

Verify:

    helm list -n day26
    kubectl get all -n day26
    kubectl get hpa -n day26

## Upgrade

Modify values.yaml and validate:

    helm lint web-chart
    helm template web-release web-chart

Upgrade:

    helm upgrade web-release web-chart \
      --namespace day26

Check:

    helm history web-release -n day26
    helm status web-release -n day26

## Rollback

View history:

    helm history web-release -n day26

Rollback to a previous revision:

    helm rollback web-release 1 \
      --namespace day26

Verify:

    helm history web-release -n day26
    helm status web-release -n day26

## Important Files

- Chart.yaml — chart metadata
- values.yaml — configurable deployment values
- templates/deployment.yaml — Deployment template
- templates/service.yaml — Service template
- templates/hpa.yaml — HPA template

## Architecture

values.yaml
    |
    v
Helm templates
    |
    v
Rendered Kubernetes manifests
    |
    v
Helm release
    |
    v
Kubernetes

## Environment Strategy

Environment-specific configuration should be supplied through values files or deployment configuration.

Example:

    values-dev.yaml
    values-stage.yaml
    values-prod.yaml

The chart should remain reusable while environment-specific sizing,
replicas, images, resources and other settings are separated from the
templates.

## Helm vs GitOps

Helm provides packaging, templating, releases, upgrades and rollback.

Helm does not replace GitOps.

GitOps adds continuous reconciliation between Git's desired state
and the Kubernetes cluster.
