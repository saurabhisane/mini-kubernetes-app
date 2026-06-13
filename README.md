<div align="center">

<!-- BANNER -->
<img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.png" width="100" alt="Kubernetes Logo"/>

# 🗒️ Notes App on Kubernetes
### A full-stack Django + React Notes application — containerized with Docker and orchestrated with Kubernetes

<br/>

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Minikube](https://img.shields.io/badge/Minikube-F7A800?style=for-the-badge&logo=kubernetes&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

<br/>

> **A hands-on DevOps project** demonstrating how to build, containerize, and deploy a real-world web application using Docker Hub, Kubernetes manifests, Minikube, and port-forwarding — step by step.

</div>

---

## 📌 Table of Contents

- [🌐 Project Overview](#-project-overview)
- [🏗️ Kubernetes Architecture](#️-kubernetes-architecture)
- [📁 Project Structure](#-project-structure)
- [⚙️ Tech Stack](#️-tech-stack)
- [🚀 Step-by-Step Deployment Guide](#-step-by-step-deployment-guide)
  - [Step 1 — Build the Docker Image](#step-1--build-the-docker-image)
  - [Step 2 — Push to Docker Hub](#step-2--push-to-docker-hub)
  - [Step 3 — Start Kubernetes with Minikube](#step-3--start-kubernetes-with-minikube)
  - [Step 4 — Apply Kubernetes Manifests](#step-4--apply-kubernetes-manifests)
  - [Step 5 — Port Forward & Access App](#step-5--port-forward--access-app)
- [📄 Kubernetes Manifest Explained](#-kubernetes-manifest-explained)
- [🔍 Useful kubectl Commands](#-useful-kubectl-commands)
- [📸 Architecture Diagram](#-architecture-diagram)
- [🤝 Contributing](#-contributing)

---

## 🌐 Project Overview

This project is a **mini Kubernetes app** — a Notes application built using **Django (REST API)** on the backend and **React** on the frontend. The goal of this project is to demonstrate a complete DevOps workflow:

```
Code → Dockerize → Push to Registry → Deploy on Kubernetes → Expose via Service
```

It covers real-world Kubernetes concepts like **Namespaces**, **Deployments**, **ReplicaSets**, **Pods**, and **Services** — all applied to a working application.

---

## 🏗️ Kubernetes Architecture

Understanding the core Kubernetes objects used in this project:

```
┌──────────────────────────────────────────────────────────┐
│                    NAMESPACE: notes-app                  │
│                                                          │
│   ┌──────────────────────────────────────────────────┐   │
│   │              DEPLOYMENT: notes-app               │   │
│   │                                                  │   │
│   │   ┌────────────┐   ┌────────────┐               │   │
│   │   │   POD #1   │   │   POD #2   │  (replicas)   │   │
│   │   │ ┌────────┐ │   │ ┌────────┐ │               │   │
│   │   │ │ notes- │ │   │ │ notes- │ │               │   │
│   │   │ │app-k8s │ │   │ │app-k8s │ │               │   │
│   │   │ │:latest │ │   │ │:latest │ │               │   │
│   │   │ └────────┘ │   │ └────────┘ │               │   │
│   │   └────────────┘   └────────────┘               │   │
│   └──────────────────────────────────────────────────┘   │
│                           │                              │
│   ┌──────────────────────────────────────────────────┐   │
│   │         SERVICE: notes-app-service               │   │
│   │           Type: NodePort | Port: 8000            │   │
│   └──────────────────────────────────────────────────┘   │
│                           │                              │
└───────────────────────────┼──────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │  localhost:8000  │
                   │  (Port Forward) │
                   └─────────────────┘
```

### 🔑 Key Kubernetes Concepts Used

| Concept | Role in This Project |
|---|---|
| **Namespace** | Isolates the app in its own `notes-app` environment |
| **Deployment** | Manages the desired state — ensures pods stay running |
| **ReplicaSet** | Maintains the specified number of identical pod copies |
| **Pod** | The smallest unit — runs the `note-app-k8s` container |
| **Service** | Exposes the pods on a stable network endpoint (port 8000) |
| **kubectl** | CLI tool to interact with the Kubernetes cluster |
| **Minikube** | Local single-node Kubernetes cluster for development |

---

## 📁 Project Structure

```
mini-kubernetes-app/
│
├── 📂 k8s/                     # Kubernetes manifest files
│   ├── namespace.yml           # Defines the 'notes-app' namespace
│   ├── deployment.yml          # Deployment with ReplicaSet & Pod spec
│   └── service.yml             # NodePort Service exposing port 8000
│
├── 📂 api/                     # Django REST API (backend)
├── 📂 mynotes/                 # Django project config
├── 📂 notesapp/                # Core app logic
├── 📂 staticfiles/             # Collected static files (React build)
│
├── 🐳 Dockerfile               # Multi-stage Docker build
├── 🐳 docker-compose.yml       # Local dev with docker-compose
├── 📄 Jenkinsfile              # CI/CD pipeline definition
├── 📄 requirements.txt         # Python dependencies
├── 📄 manage.py                # Django management script
└── 📄 README.md
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Django + Django REST Framework |
| Database | SQLite (dev) |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Orchestration | Kubernetes (Minikube) |
| Reverse Proxy | Nginx |
| CI/CD | Jenkins |

---

## 🚀 Step-by-Step Deployment Guide

### Prerequisites

Make sure the following are installed on your system:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

### Step 1 — Build the Docker Image

```bash
docker build -t note-app-k8s .
```

This reads the `Dockerfile` and builds a container image named `note-app-k8s`.

---

### Step 2 — Push to Docker Hub

**a) Generate an access token** from Docker Hub:
`hub.docker.com → Account Settings → Security → Access Tokens → Generate`

**b) Login to Docker Hub:**
```bash
docker login -u saurabh772004
# Enter your access token as the password when prompted
```

**c) Tag the image with your Docker Hub username:**
```bash
docker image tag note-app-k8s:latest saurabh772004/note-app-k8s:latest
```

**d) Verify the tagged image:**
```bash
docker images
```

**e) Push to Docker Hub:**
```bash
docker push saurabh772004/note-app-k8s:latest
```

> 🎉 Your image is now publicly available at `docker.io/saurabh772004/note-app-k8s:latest`

---

### Step 3 — Start Kubernetes with Minikube

**Check Minikube status:**
```bash
minikube status
```

**Start the cluster (using Docker as the driver):**
```bash
minikube start --driver=docker
```

Expected output:
```
😄  minikube v1.x.x
✅  Using the docker driver based on user choice
🔥  Creating container based "minikube" cluster in Docker
🐳  Preparing Kubernetes v1.x.x on Docker ...
🚀  Launching Kubernetes ...
✅  Done! kubectl is now configured to use "minikube"
```

---

### Step 4 — Apply Kubernetes Manifests

Deploy the app to your cluster in order:

**1. Create the Namespace:**
```bash
kubectl apply -f k8s/namespace.yml
```

**2. Create the Deployment:**
```bash
kubectl apply -f k8s/deployment.yml
```

**3. Create the Service:**
```bash
kubectl apply -f k8s/service.yml
```

**Verify everything is running:**
```bash
kubectl get pods -n notes-app
```

Expected output:
```
NAME                         READY   STATUS    RESTARTS   AGE
notes-app-xxxxxxxxx-xxxxx    1/1     Running   0          30s
```

---

### Step 5 — Port Forward & Access App

```bash
kubectl port-forward service/notes-app-service -n notes-app 8000:8000 --address=0.0.0.0
```

Now open your browser and visit:

```
http://localhost:8000
```

> 🎊 Your Notes App is live on Kubernetes!

---

## 📄 Kubernetes Manifest Explained

### `namespace.yml`
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: notes-app
```
Creates a logical boundary called `notes-app`. All resources (pods, services) live inside this namespace — keeps things clean and isolated from other workloads.

---

### `deployment.yml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notes-app
  namespace: notes-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: notes-app
  template:
    metadata:
      labels:
        app: notes-app
    spec:
      containers:
        - name: notes-app
          image: saurabh772004/note-app-k8s:latest
          ports:
            - containerPort: 8000
```
Tells Kubernetes to run 2 copies (replicas) of your container. If a pod crashes, Kubernetes automatically restarts it.

---

### `service.yml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: notes-app-service
  namespace: notes-app
spec:
  selector:
    app: notes-app
  ports:
    - port: 8000
      targetPort: 8000
  type: NodePort
```
Exposes the pods as a network service. The `selector` connects the service to any pod with the label `app: notes-app`.

---

## 🔍 Useful kubectl Commands

```bash
# See all pods in the namespace
kubectl get pods -n notes-app

# See all services
kubectl get services -n notes-app

# See deployments
kubectl get deployments -n notes-app

# Describe a pod (great for debugging)
kubectl describe pod <pod-name> -n notes-app

# View logs from a pod
kubectl logs <pod-name> -n notes-app

# Delete all resources in namespace
kubectl delete all --all -n notes-app

# Get all namespaces
kubectl get namespaces

# Check cluster info
kubectl cluster-info
```

---

## 📸 Architecture Diagram

```
Developer Machine
       │
       ▼
┌─────────────┐     docker push     ┌──────────────────┐
│  Dockerfile  │ ─────────────────▶ │    Docker Hub     │
│  (Build)     │                    │  saurabh772004/  │
└─────────────┘                     │  note-app-k8s    │
                                    └────────┬─────────┘
                                             │ image pull
                                             ▼
                                    ┌──────────────────┐
                                    │   Minikube        │
                                    │  (K8s Cluster)    │
                                    │                   │
                                    │  ┌─────────────┐  │
                                    │  │  Namespace   │  │
                                    │  │  notes-app   │  │
                                    │  │             │  │
                                    │  │  Deployment  │  │
                                    │  │  ┌────────┐  │  │
                                    │  │  │  Pod   │  │  │
                                    │  │  │  Pod   │  │  │
                                    │  │  └────────┘  │  │
                                    │  │             │  │
                                    │  │   Service    │  │
                                    │  └──────┬──────┘  │
                                    └─────────┼──────────┘
                                              │
                                     port-forward :8000
                                              │
                                              ▼
                                    http://localhost:8000
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or pull requests.

```bash
# Fork the repo, then:
git clone https://github.com/<your-username>/mini-kubernetes-app.git
git checkout -b feature/your-feature
git commit -m "Add your feature"
git push origin feature/your-feature
# Open a Pull Request 🚀
```

---

<div align="center">

Made with ❤️ by [Saurabh Isane](https://github.com/saurabhisane)

⭐ Star this repo if it helped you learn Kubernetes!

</div>
