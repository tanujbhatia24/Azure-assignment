# Deploying Sample MERN Application to Azure AKS

This repository demonstrates how to deploy the **Sample MERN with Microservices** application to **Azure Kubernetes Service (AKS)**.  
Application Source: [SampleMERNwithMicroservices](https://github.com/UnpredictablePrashant/SampleMERNwithMicroservices)

---

## Table of Contents
1. Project Overview
2. Prerequisites
3. Repository Structure
4. Deployment Architecture
5. Deployment Steps
6. Screenshots & Documentation

---

## Project Overview
The project contains a MERN stack application split into microservices:
- **Frontend** – React app
- **Backend** – Node.js/Express REST API(s)
- **Database** – MongoDB

The goal is to containerize the app, push images to a container registry, deploy it on Azure Kubernetes Service (AKS), and expose it via an Ingress.

---

## Prerequisites
- Azure subscription
- Azure CLI (`az`)
- Docker Desktop
- `kubectl` CLI
- Helm (for ingress)
- GitHub account and repository
- Basic knowledge of Kubernetes and Azure

---

## Repository Structure
```bash
SampleMERNwithMicroservices/
├── backend/                  # Backend microservice(s)
├── frontend/                 # Frontend React app
├── k8s/                      # Kubernetes manifests
│   ├── backend-deployment.yaml
│   ├── frontend-deployment.yaml
│   ├── mongo-statefulset.yaml
│   ├── ingress.yaml
│   └── namespace.yaml
├── docs/
│   ├── deployment-guide.md   # Step-by-step documentation
│   └── screenshots/          # Screenshots of deployment
├── .github/workflows/        # Optional CI/CD workflows
└── README.md                 # This file
```

---

## Deployment Architecture
- Azure Container Registry (ACR) – Stores Docker images.
- Azure Kubernetes Service (AKS) – Runs the containers.
- Kubernetes Manifests – Define Deployments, Services, StatefulSets, and Ingress.
- Ingress Controller (NGINX) – Provides external access to the frontend service.

---

## Deployment Steps
1. Clone the Repository
```bash
git clone https://github.com/YourGitHubUser/SampleMERNwithMicroservices-deployed.git
cd SampleMERNwithMicroservices-deployed
```

2. Build and Push Docker Images
```bash
# Build backend
docker build -t <ACR_LOGIN_SERVER>/mern-backend:v1 ./backend

# Build frontend
docker build -t <ACR_LOGIN_SERVER>/mern-frontend:v1 ./frontend

# Push images
docker push <ACR_LOGIN_SERVER>/mern-backend:v1
docker push <ACR_LOGIN_SERVER>/mern-frontend:v1
```
3. Create AKS Cluster & Attach ACR
```bash
az group create -n mern-rg -l eastus
az acr create -n <ACR_NAME> -g mern-rg --sku Basic
az aks create -g mern-rg -n mern-aks --node-count 2 --enable-managed-identity --attach-acr <ACR_NAME>
az aks get-credentials -g mern-rg -n mern-aks
```
4. Deploy MongoDB, Backend, and Frontend
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -n mern -f k8s/mongo-statefulset.yaml
kubectl apply -n mern -f k8s/backend-deployment.yaml
kubectl apply -n mern -f k8s/frontend-deployment.yaml
kubectl apply -n mern -f k8s/ingress.yaml
```
5. Install NGINX Ingress Controller
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace
```
6. Verify Deployment
```bash
kubectl get pods -n mern
kubectl get svc -n mern
kubectl get ingress -n mern
```
- Open the external IP in your browser to access the application.

---

## Screenshot
<img width="190" height="215" alt="image" src="https://github.com/user-attachments/assets/845f0c0f-fc90-479e-b14a-a8bacbe4616e" /><br>

---

## License

This project is licensed under the MIT License.
Feel free to use and modify for learning purposes.

---
