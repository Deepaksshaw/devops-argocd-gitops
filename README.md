# Project 10: GitOps Continuous Delivery with ArgoCD

## Overview
This project implements pull-based **GitOps Continuous Delivery** on Kubernetes using **ArgoCD**. Instead of running imperative `kubectl` or `helm upgrade` commands from a CI pipeline or workstation, ArgoCD continuously monitors a Git repository containing our parameterized Helm chart (`devops-helm-multitier-chart`) and automatically reconciles live cluster state (`gitops-prod` namespace) with Git.

---

## GitOps Pull-Based Architecture
```text
[GitHub Repo: devops-helm-multitier-chart]
   (path: multi-tier-app | valueFiles: values-prod.yaml)
                 │
                 ▼ (Continuous Git Polling / Webhook)
┌────────────────────────────────────────────────────────┐
│ ArgoCD Control Plane (Namespace: argocd)               │
│  - argocd-repo-server (Renders Helm manifests)         │
│  - argocd-application-controller (Detects drift)       │
│  - Automated Sync Policy: prune=true, selfHeal=true    │
└────────────────────────────────────────────────────────┘
                 │
                 ▼ (Reconciles Desired State)
┌────────────────────────────────────────────────────────┐
│ Target Namespace: gitops-prod                          │
│  - Deployment: multi-tier-gitops-app-api (2 Replicas)  │
│  - StatefulSet: multi-tier-gitops-app-redis-0          │
│  - Services, ConfigMap & Secret                        │
└────────────────────────────────────────────────────────┘
```

---

## Key GitOps & DevOps Practices Implemented
* **Declarative Application-as-Code (`Application` CRD):** Defines source repository, target branch (`main`), Helm values override (`values-prod.yaml`), and destination cluster declaratively in `argocd-app.yaml`.
* **Automated Drift Remediation (`selfHeal: true`):** Automatically reverts unauthorized manual changes (`kubectl edit` or `kubectl delete`) back to the exact state stored in Git.
* **Orphaned Resource Pruning (`prune: true`):** Automatically deletes Kubernetes resources from the cluster when their manifests are removed from Git.
* **Lightweight Control Plane Footprint:** Deployed via OCI Helm chart (`oci://ghcr.io/argoproj/argo-helm/argo-cd`) with optional Dex/Notifications disabled for lean resource consumption.

---

## Setup & Verification

### 1. Install ArgoCD via OCI Helm Chart
```bash
helm upgrade --install argocd oci://ghcr.io/argoproj/argo-helm/argo-cd \
  --namespace argocd \
  --create-namespace \
  --set dex.enabled=false \
  --set notifications.enabled=false
```

### 2. Retrieve Initial Admin Password & Port-Forward UI
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

### 3. Apply GitOps Application & Verify Sync
```bash
kubectl apply -f argocd-app.yaml
kubectl get applications -n argocd
kubectl get pods,svc -n gitops-prod
```
