# Kubernetes MongoDB Project

## 🚀 Overview
Deployed MongoDB and Mongo Express on Kubernetes using:
- Deployment
- Service (NodePort / LoadBalancer)
- Secrets
- ConfigMap

## 🏗️ Architecture
[ Browser ]
     ↓
[ Mongo Express Service ]
     ↓
[ Mongo Express Pod ]
     ↓
[ MongoDB Service ]
     ↓
[ MongoDB Pod ]

## 🔐 Features
- Secure credentials using Kubernetes Secrets
- Internal service communication using DNS
- External access using NodePort

## ⚙️ How to Run

```bash
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo.yaml
kubectl apply -f mongo-configmap.yaml
kubectl apply -f mongo-express.yaml
