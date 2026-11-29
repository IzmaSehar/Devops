# Three Tier Docker and AWS ECS Fargate Lab

Walkthrough documentation covering local three tier containerization with Docker, path based reverse proxying with Nginx, image storage in Amazon ECR, and serverless container execution on Amazon ECS Fargate.

## Lab Summary

* **Three Tier Docker Containers:** Built and ran containerized frontend, Node.js backend, and MySQL database services over a custom Docker network with persistent volume storage
* **Nginx Reverse Proxy:** Configured `nginx.conf` to route `/app1/` and `/app2/` traffic to backend containers on a custom bridge network
* **Amazon ECR and ECS Fargate:** Pushed frontend, backend, and database images to private ECR repositories and verified running containers in an ECS Fargate cluster.
