# Kubernetes Learning Lab — Kind Cluster (nginx + ConfigMaps + Secrets)

## 📌 Overview
This project demonstrates a local Kubernetes environment using Kind, focusing on core Kubernetes concepts:

- Deployments (nginx replicas)
- Services (NodePort exposure)
- ConfigMaps (non-sensitive configuration)
- Secrets (sensitive data handling)
- Environment variable injection
- Debugging workflows

---

## 🏗 Architecture

- Kind Kubernetes cluster (local)
- Nginx Deployment (3 replicas)
- NodePort Service for exposure
- ConfigMap for app configuration
- Secret for credentials

---

## 📦 Kubernetes Resources

### Deployment
- Runs nginx pods
- Maintains replica count
- Injects environment variables

### Service
- Selects pods via labels
- Exposes application via NodePort

### ConfigMap
- APP_MODE
- LOG_LEVEL

### Secret
- DB_USER
- DB_PASSWORD

---

## 🚀 Deployment Steps

### 1. Create cluster
```bash
kind create cluster --name glm-lab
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

### 4. Access application
```bash
kubectl port-forward service/nginx-service 8080:80
```

Open:
http://localhost:8080

---

## 🔐 Secrets Handling
Secrets are injected into pods using:

- secretKeyRef (env vars)
- Stored in base64 format inside Kubernetes

---

## 🧪 Debugging Scenarios Practiced

- Service selector mismatch (no endpoints)
- Wrong targetPort
- ImagePullBackOff
- YAML indentation issues
- Pod inspection with describe/logs

---

## 📚 Key Learnings

- Kubernetes is declarative (desired state)
- Labels & selectors are critical
- Pods are ephemeral
- Debugging relies on kubectl describe
- Separation of config vs secrets

---

## 🛠 Tech Stack

- Kubernetes (Kind)
- kubectl
- Docker
- YAML manifests

