# Kubernetes DevOps Lab — Production-Style Kind Project

A production-style Kubernetes lab repository built on **Kind** to practice deployment workflows, configuration management, secrets handling, environment overlays, health probes, resource controls, and CI validation.

---

## Overview

This repository upgrades a basic nginx Kubernetes lab into a **portfolio-grade DevOps project** with:

- **Kustomize base + overlays** for `dev` and `prod`
- **Dedicated namespace** isolation
- **ConfigMap + Secret** driven configuration
- **Readiness and liveness probes**
- **CPU / memory requests and limits**
- **GitHub Actions CI** for manifest validation
- **Operational scripts** for deployment and cleanup
- **Git-safe secret handling** via `secret.example.yaml`

---

## Kubernetes Resources 
### Deployment
- **Runs nginx pods**
- **Maintains replica count**
- **Injects Environment variables**

## Service
- **Selects pods  via labels** 
- **Exposes application via NodePort**

## ConfigMap
- **APP_MOD**
- **LOG_LEVEL**

## Secret
- **DB_USER**
- **DB_PASSWORD**

## Architecture

### Core components
- **Kind cluster** for local Kubernetes
- **Namespace**: `ks-lab`
- **Deployment**: nginx application
- **Service**: NodePort service for exposure
- **ConfigMap**: non-sensitive configuration (`APP_MODE`, `LOG_LEVEL`)
- **Secret**: sensitive configuration (`DB_USER`, `DB_PASSWORD`)
- **Kustomize overlays**: environment-specific behavior
- **GitHub Actions**: manifest validation on push / PR

---

## Repository Structure

```text
ks-project-1/
├── .github/
│   └── workflows/
│       └── ci.yaml
├── app/
│   └── README.md
├── docs/
│   ├── architecture.md
│   ├── lab-notes.md
│   └── troubleshooting.md
├── k8s/
│   ├── base/
│   │   ├── namespace.yaml
│   │   ├── configmap.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   ├── overlays/
│   │   ├── dev/
│   │   │   ├── kustomization.yaml
│   │   │   ├── patch-deployment.yaml
│   │   │   └── patch-configmap.yaml
│   │   └── prod/
│   │       ├── kustomization.yaml
│   │       ├── patch-deployment.yaml
│   │       └── patch-configmap.yaml
│   └── secrets/
│       ├── .gitignore
│       └── secret.example.yaml
├── scripts/
│   ├── deploy-dev.sh
│   ├── deploy-prod.sh
│   ├── cleanup.sh
│   └── port-forward.sh
├── .gitignore
├── Makefile
└── README.md
```
## Prerequisites

### Install locally:

- **Docker** 
- **kind** 
- **kubectl**
- **Git**
- *Optional:*
        - **yq**: for YAML cleanup/manipulation

##  quick Start

### 1. Create cluster
```bash
kind create cluster --name of-your-cluster
```

### 2. Apply manifests
```bash
kubectl apply -f k8s/
```

### 3. Verify resources
```bash
kubectl get all
kubectl get configmap
kubectl get secrets
```

### 4.  Access nginx
```bash
./scripts/port-forward.sh
```

Open:
  http://localhost:8080

## Operational Commands

### Deploy Dev
  ```bash
  make deploy-dev
  ```

### Deploy Prod
```bash
make deploy-prod
  ```
### Render Prod manifests
```bash
make render-prod
```
### Show status 
```bash
make show status
```
### Port Forward
```bash
make port-forward
```
### Cleanup
```bash 
make cleanup
```
## Troubleshooting Cheatsheet
### Check all resources
```bash
kubectl get all -n ks-lab
```
### Inspect deployment
```bash
kubectl describe deployment nginx-deployment -n ks-lab
```
### Inspect pods
```bash 
kubectl get pods -n ks-lab
kubectl describe pod <pod-name> -n ks-lab
kubectl logs <pod-name> -n ks-lab
```
### Inspect service and endpoints
```bash
kubectl describe svc nginx-service -n ks-lab
kubectl get endpoints -n ks-lab
```
### Inspect ConfigMap / Secret
```bash 
kubectl describe configmap app-config -n ks-lab
kubectl describe secret db-secret -n ks-lab
```
### Render Kustomize overlay
```bash
kubectl kustomize k8s/overlays/dev
```

## Roadmap
### Planned Upgrades:

- **Add Ingress**
- **Add TLS / cert-manager**
- **Replace nginx with a real application container**
- **Add GitHub Actions Kind smoke tests**
- **Package manifests with Helm**
- **Add observability:**
  -  **test**
  -   **Prometheus**
  -   **Grafana**
  -   **Loki**
- **Add CD to VPS / cloud cluster:**


## Author Notes
This repository is part of a larger DevOps learning path covering:
- **Docker and containerization**
- **CI/CD pipelines**
- **VPS deployments**
- **Kubernetes operations**
- **Future integration into larger backend / ISP platform systems**