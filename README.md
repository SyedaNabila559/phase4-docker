# 🚀 Hackathon Project – Phase 4  
## Full Stack Application using Docker & Kubernetes

This repository contains the **Phase 4 implementation** of our Hackathon project.  
In this phase, the **Frontend and Backend applications are containerized using Docker** and deployed on a **local Kubernetes cluster**.

The main focus of this phase is **containerization, orchestration, and deployment**.

---

## 📌 Objective of Phase 4

- Containerize Frontend and Backend applications using Docker
- Deploy both services on a local Kubernetes cluster
- Ensure smooth communication between services
- Validate scalability and reliability using Kubernetes components

---

## 🛠 Tech Stack

### Frontend
- React / Angular / Vue.js  
- Docker

### Backend
- Node.js / Spring Boot / Django  
- REST APIs  
- Docker

### DevOps & Infrastructure
- Docker
- Kubernetes (Local Cluster)
  - Minikube / kind / Docker Desktop Kubernetes

---

## 🐳 Docker Implementation

Both **Frontend** and **Backend** are packaged as separate Docker images.

### Key Highlights
- Multi-stage Docker builds (where applicable)
- Optimized and lightweight images
- Environment-based configuration
- Production-ready containers

---

## ☸️ Kubernetes Deployment

The application is deployed on a **local Kubernetes cluster** using standard Kubernetes resources.

### Kubernetes Resources Used
- **Deployment** – for managing application pods
- **Service** – for internal and external access
- *(Optional)* ConfigMaps / Secrets

### Manifest Files
- `frontend-deployment.yaml`
- `backend-deployment.yaml`
- `frontend-service.yaml`
- `backend-service.yaml`

---

## ▶️ Steps to Run the Project Locally

### 1️⃣ Start Local Kubernetes Cluster
```bash
minikube start
(Alternatively, enable Kubernetes in Docker Desktop)

2️⃣ Build Docker Images
docker build -t frontend-app ./frontend
docker build -t backend-app ./backend
3️⃣ Deploy to Kubernetes
kubectl apply -f k8s/
4️⃣ Verify Deployment
kubectl get pods
kubectl get services
5️⃣ Access the Application
For Minikube users:

minikube service frontend-service
📂 Project Structure
project-root/
│
├── frontend/
│   ├── Dockerfile
│   └── application-source
│
├── backend/
│   ├── Dockerfile
│   └── application-source
│
├── k8s/
│   ├── frontend-deployment.yaml
│   ├── backend-deployment.yaml
│   ├── frontend-service.yaml
│   └── backend-service.yaml
│
└── README.md
✅ Phase 4 Outcomes
Successfully containerized Frontend and Backend

Deployed full stack application on Kubernetes

Achieved service-to-service communication

Gained hands-on experience with Docker & Kubernetes

Prepared application for scalable deployments

 🔮 Future Enhancements
Kubernetes Ingress Controller

CI/CD pipeline integration

Helm charts for deployment

Cloud deployment (AWS / Azure / GCP)

## 👨‍💻  Hackathon at GIAIC

As part of **Hackathon Phase 4**, this project emphasizes modern DevOps practices,  
including **containerization with Docker** and **orchestration using Kubernetes**  
to enable scalable and reliable application deployment.

