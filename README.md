# Exercise 3 – ArgoCD OutOfSync Production Incident

## Project Overview
This project demonstrates how to identify, investigate, and resolve an `OutOfSync` state in ArgoCD caused by a manual configuration drift (a `kubectl scale` operation that bypassed GitOps). 

## Architecture
- **Infrastructure:** AWS Elastic Kubernetes Service (EKS) cluster
- **GitOps Tool:** ArgoCD (managing application deployments)
- **Application:** A simple Nginx web service (`payment-service`)
- **Version Control:** GitHub for GitOps manifests

## Prerequisites
- AWS CLI configured with appropriate credentials
- `kubectl` for interacting with the Kubernetes cluster
- `eksctl` for managing the EKS cluster
- `git` & `gh` (GitHub CLI) for version control
- `argocd` CLI for managing ArgoCD

## Tools Used
- AWS EKS, eksctl, kubectl
- Helm (optional for ArgoCD, though official manifests were used here)
- ArgoCD, GitHub

## Folder Structure
```text
exercise3-gitops/
├── README.md           # This documentation
├── application.yaml    # ArgoCD Application manifest (selfHeal: false)
├── deployment.yaml     # Kubernetes Deployment (3 replicas)
├── namespace.yaml      # Kubernetes Namespace (payment)
└── service.yaml        # Kubernetes Service (ClusterIP)
```

## Deployment Steps
1. **Cluster Creation:** Used `eksctl` to provision a 2-node cluster in `us-east-1`.
2. **ArgoCD Installation:** Deployed ArgoCD using the official manifests into the `argocd` namespace.
3. **Repository Initialization:** Created this Git repository and pushed the YAML manifests.
4. **GitOps Deployment:** Deployed the ArgoCD `application.yaml`, which automatically synced the `payment` namespace, deployment, and service to the cluster.

## Incident Simulation
To simulate an incident where the live environment drifted from Git:
```bash
kubectl scale deployment payment-service --replicas=5 -n payment
```
This manually increased the replicas from 3 to 5. Because the ArgoCD application was intentionally configured with `selfHeal: false`, ArgoCD did not automatically revert this change. It detected the drift and correctly flagged the application status as **OutOfSync**, while health remained **Healthy**.

## Investigation
During the incident, the following steps were taken:
1. **`argocd app diff payment-service`**: Showed exactly what diverged between the Git repository and the live cluster (the `replicas` count changed from 3 to 5).
2. **`kubectl describe deployment payment-service -n payment`**: Revealed the manual ScalingReplicaSet event that caused the change.
3. **`kubectl rollout history deployment payment-service -n payment`**: Showed the revision history.

### Root Cause
A manual intervention (`kubectl scale`) directly on the Kubernetes cluster modified the live state, causing it to differ from the declarative desired state defined in Git (`replicas: 3`).

## Resolution
The issue was resolved by resyncing the live cluster with the source of truth (Git) via ArgoCD:
```bash
argocd app sync payment-service
```
This commanded ArgoCD to re-apply the Git state, which automatically scaled the deployment back down to 3 replicas. The application returned to a **Synced** and **Healthy** state.

## Lessons Learned
1. **Git as the Single Source of Truth:** Manual changes via `kubectl` break the GitOps model and lead to configuration drift. All changes should be made via Pull Requests to the Git repository.
2. **Self-Heal Capabilities:** In a true production GitOps setup, enabling Auto-Sync with `selfHeal: true` allows ArgoCD to automatically detect and instantly revert unauthorized manual changes, providing an automated defense against drift.
3. **Visibility:** ArgoCD provides immediate visibility (`OutOfSync`) when drift occurs, making it easy to spot manual overrides.

## Commands Used
```bash
# Verification
kubectl get pods -n payment
kubectl get deploy -n payment
argocd app get payment-service

# Simulation
kubectl scale deployment payment-service --replicas=5 -n payment

# Investigation
argocd app diff payment-service
kubectl describe deployment payment-service -n payment
kubectl rollout history deployment payment-service -n payment

# Fix
argocd app sync payment-service
```

## Cleanup Commands
To remove all resources created during this exercise, run the generated cleanup script:
```powershell
.\cleanup.ps1
```

## Demo Video
[👉 Demo Video 👈](https://drive.google.com/file/d/1wjhUzt0kgF-hN-aT-W7Wsxm0fC6EG7-T/view?usp=sharing)
