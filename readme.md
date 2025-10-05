
# Full-Stack Deployment with Docker & Kubernetes 🐳☸️

A modern **DevOps-style deployment demo** for a **full-stack GraphQL app** (Next.js + Node.js + Postgres).  
It shows how to containerize, orchestrate, and deploy a complete application using **Docker**, **Docker Compose**, and **Kubernetes**.

> This project complements the [Full-Stack GraphQL](https://github.com/tonisilvan/fullstack-graphql) repository by providing its deployment and infrastructure layer.

---

## ✨ Features

- **Dockerfiles (multi-stage)** for API and Web
- **Docker Compose** for local multi-container setup
- **Reverse proxy** (Traefik or NGINX) routing `/` → web and `/api` → backend
- **PostgreSQL** service with persistent volume
- **Environment-based configuration**
- **Health checks & graceful shutdown**
- **Kubernetes manifests** (Deployment, Service, Ingress, ConfigMap, Secret, HPA)
- **Optional Bitnami Helm chart** for Postgres
- **TLS (self-signed)** via cert-manager
- **CI/CD pipeline** with GitHub Actions and GHCR (image registry)

---

## 🏗 Project structure

```
fullstack-docker-kubernetes-demo/
├─ apps/
│  ├─ api/           # Dockerfile for Node/Apollo backend
│  └─ web/           # Dockerfile for Next.js frontend
├─ compose/
│  ├─ docker-compose.yml
│  └─ traefik/       # or nginx/ (reverse proxy config)
├─ k8s/
│  ├─ base/          # pure manifests (api, web, db, ingress)
│  ├─ overlays/      # local/prod Kustomize overlays
│  └─ README.md
├─ .env.example
├─ Makefile
└─ README.md
```

---

## 🚀 Quick start (Docker Compose)

### 1️⃣ Prerequisites
- Docker Desktop or Podman
- (Optional) pnpm if you want to build the apps from source

### 2️⃣ Configure environment
```bash
cp .env.example .env
```

Example:
```bash
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=graphql
API_PORT=4000
WEB_PORT=3000
```

### 3️⃣ Start all services
```bash
make up
```

Or manually:
```bash
docker compose -f compose/docker-compose.yml up -d --build
```

Open:
- Web → http://localhost
- API → http://localhost/api
- pgAdmin (optional) → http://localhost:8081

### 4️⃣ Stop and clean up
```bash
make down
```

---

## ☸️ Kubernetes (local demo)

Deploy locally with **k3d** or **minikube**.

```bash
kubectl apply -k k8s/overlays/local
```

Includes:
- **Deployments** for API and Web
- **Service** (ClusterIP) for internal access
- **Ingress** (NGINX Ingress Controller) exposing `web.localhost` and `api.localhost`
- **ConfigMaps/Secrets** for environment vars
- **HPA** scaling between 1–3 replicas

> Replace with your own domain when deploying to cloud.

---

## 🧩 CI/CD

GitHub Actions pipeline:
- Build & test API and Web images
- Push to **GitHub Container Registry (GHCR)**
- Deploy to K8s cluster (optional step)

Example workflow:
```yaml
name: CI
on:
  push:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build API
        run: docker build -t ghcr.io/tonisilvan/api:${{ github.sha }} ./apps/api
      - name: Build Web
        run: docker build -t ghcr.io/tonisilvan/web:${{ github.sha }} ./apps/web
      - name: Push images
        run: |
          echo ${{ secrets.GITHUB_TOKEN }} | docker login ghcr.io -u ${{ github.actor }} --password-stdin
          docker push ghcr.io/tonisilvan/api:${{ github.sha }}
          docker push ghcr.io/tonisilvan/web:${{ github.sha }}
```

---

## 📦 Tech stack

| Layer | Tech |
|-------|------|
| Frontend | Next.js (React) |
| Backend | Node.js (Apollo Server) |
| Database | PostgreSQL |
| Infrastructure | Docker, Kubernetes |
| Reverse Proxy | Traefik / NGINX |
| CI/CD | GitHub Actions + GHCR |
| Deployment | k3d / Minikube / Cloud (EKS/GKE/AKS) |

---

## 🗺 Roadmap

- [ ] Finalize compose setup (proxy, volumes, healthchecks)
- [ ] Add K8s manifests with Kustomize overlays
- [ ] Implement HPA autoscaling
- [ ] Integrate cert-manager (TLS)
- [ ] Add CI workflow for build + push
- [ ] Optional Helm chart packaging

---

## 🧠 Purpose

This project is designed as a **portfolio-ready infrastructure demo**, showing:
- Proficiency with **Docker, Compose, and Kubernetes**
- Understanding of **multi-service orchestration**
- Ability to design **deployable full-stack architectures**
- Clean, repeatable deployment patterns for real projects

---

## 📝 License
MIT — use freely for learning, interviews, or as a base for new projects.
