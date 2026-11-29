# Docker Compose & Automated CI/CD on AWS ECS Fargate

This folder contains the walkthrough PDF documenting a multi-container three-tier application (NGINX frontend, Node.js/Express backend, and MySQL 8.0) tested locally with Docker Compose and deployed with automated GitHub Actions CI/CD to Amazon ECR and AWS ECS Fargate.

## Related Repositories

- Frontend repository and workflow: https://github.com/IzmaSehar/pipeline-frontend
- Backend repository and workflow: https://github.com/IzmaSehar/pipeline-backend

## What This Lab Covers

- **Task 1 (Docker Compose):** Built Docker images for the frontend (`nginx:alpine`) and backend (`node:18-alpine`), orchestrated database, backend, and frontend containers on a bridge network, and verified MySQL data persistence across restarts using a named volume (`compose_db_data`).
- **Task 2 (CI/CD & ECS Fargate):** Configured GitHub Actions workflows across the frontend and backend repositories, pushed images to private Amazon ECR repositories (`frontend-app` and `backend-app`), deployed `three-tier-app-task` on `three-tier-app-cluster` (AWS Fargate), and verified automatic updates when pushing changes to `main`.
