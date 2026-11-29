# Three-Tier Kubernetes Lab

This folder contains the PDF walkthrough (`Kubernetes.pdf`) for deploying a three-tier application (**frontend**, **Node.js/Express backend**, and **MySQL**) on Kubernetes across both a local **Minikube** cluster and **Amazon EKS**.

## What This Lab Covers

- **Application & Containerization:** Built Docker images for the frontend (`nginx:alpine`) and backend (`node:18-alpine` with Express and `mysql2`), then pushed images to **Amazon ECR**.
- **Workloads & Configuration:** Created Kubernetes Deployments, ClusterIP Services, ConfigMaps (`backend-config`), and Secrets (`db-secret`) for database connection settings.
- **Persistent Storage:** Configured a PersistentVolumeClaim (`db-pvc`) backed by block storage so MySQL data persists across pod restarts.
- **Ingress Routing:** Configured NGINX Ingress rules routing `frontend.ignitespace.com` and `backend.ignitespace.com` to their respective services.
- **Autoscaling & Verification:** Tested Horizontal Pod Autoscaling (`backend-hpa`) under load and verified pod status, database connectivity, and endpoint responses.
