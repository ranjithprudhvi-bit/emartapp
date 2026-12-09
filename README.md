# eMart — Cloud-Native Microservices & DevOps Deployment

![Docker](https://shields.io)
![Kubernetes](https://shields.io)
![Helm](https://shields.io)
![Jenkins](https://shields.io)
![Nginx](https://shields.io)
![AWS EC2](https://shields.io)

An end-to-end containerized **multi-tier e-commerce microservices application** deployed on **AWS EC2**. This project demonstrates real-world DevOps practices—including multi-stage Docker builds, legacy image modernization, Nginx reverse-proxy routing, CI/CD automation, and Kubernetes orchestration via Helm.

---

## System Architecture

Client requests hit an **Nginx reverse proxy**, which routes frontend traffic to the web client and API requests to independent **Node.js** and **Java (Maven)** backend microservices over an isolated Docker bridge network.

    Client Browser
          | HTTP (Port 80)
          v
    Nginx Reverse Proxy

     |       |       |
     v       v       v
  Client  NodeAPI  JavaAPI

---

## Repository Structure

    emartapp/
    ├── .github/workflows/    # GitHub Actions CI pipeline for automated image builds
    ├── client/               # Frontend web application & Dockerfile
    ├── nodeapi/              # Node.js backend microservice & Dockerfile
    ├── javaapi/              # Java backend microservice (multi-stage build)
    ├── nginx/                # Reverse proxy configuration
    ├── kkartchart/           # Kubernetes Helm chart (Deployments, Services, Values)
    ├── docker-compose.yaml   # Multi-container orchestration for EC2 & local environments
    ├── Jenkinsfile           # Automated CI/CD build, image push, and deployment pipeline
    └── Dockerfile            # Root container definition

---

## Key DevOps Implementations & Troubleshooting

* **Legacy Base Image Modernization:** Resolved upstream deprecation failures (`docker.io/library/openjdk:8: not found`) by migrating the `javaapi` multi-stage build to actively maintained **Eclipse Temurin (`eclipse-temurin:8-jdk`)** images.
* **Multi-Stage Docker Builds & Context Optimization:** Separated Maven compilation dependencies from the runtime environment and added `.dockerignore` rules to reduce final image size and build time.
* **Continuous Integration (GitHub Actions):** Configured automated CI workflows to lint `docker-compose.yaml` and build all microservice images on every push.
* **Reverse Proxy & Container Networking:** Configured **Nginx** to unify external traffic on port 80 and route requests internally to `client`, `nodeapi`, and `javaapi`.
* **Cloud Deployment & FinOps Hygiene:** Provisioned an Ubuntu EC2 instance on AWS, configured Security Group ingress rules (SSH/HTTP), deployed the full stack via `docker compose`, verified service health, and cleanly terminated cloud resources post-validation to prevent idle billing.
* **Kubernetes Packaging (`kkartchart`):** Structured Kubernetes manifests into a parameterized **Helm chart** for portable cluster deployments.

---

## Quick Start (AWS EC2 / Local Docker)

### Prerequisites
* **Docker** & **Docker Compose** (v2+) installed
* Inbound **Port 80 (HTTP)** and **Port 22 (SSH)** allowed in your AWS Security Group

### 1. Clone the Repository

    git clone https://github.com
    cd emartapp

### 2. Build and Launch All Microservices

    docker compose up -d --build

### 3. Verify Running Containers

    docker compose ps

Open `http://<YOUR-EC2-PUBLIC-IP>` in your browser to access the application.

### 4. Clean Up

    docker compose down

---

## Kubernetes Deployment (Helm)

To deploy the stack onto a Kubernetes cluster (EKS, Minikube, or kubeadm) using the included Helm chart:

    helm lint ./kkartchart
    helm install emart-release ./kkartchart
    kubectl get pods,svc

---

## Attribution

*Application source code originally referenced from `hkhcoder/emartapp`; containerized, modernized, deployed on AWS EC2, and automated with CI/CD workflows by [Ranjith](https://github.com).*
