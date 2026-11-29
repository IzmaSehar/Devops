# Three Tier Cloud Architecture on AWS

Walkthrough documentation for building a three tier cloud setup on AWS using a custom VPC (`app dev vpc`), public and private subnets, an Internet Gateway, a NAT Gateway, route tables, chained security groups (`frontend sg`, `backend sg`, and `db sg`), an EC2 Nginx frontend, an Elastic Beanstalk Node.js backend, and a private PostgreSQL RDS database (`app postgres db`).

## Architecture Summary

* **VPC and Subnets:** Created `app dev vpc` (`10.0.0.0/16`) with public and private subnets across application, backend, and database tiers
* **Routing and Internet Access:** Attached an Internet Gateway for public subnet traffic and configured a NAT Gateway and route tables so private tier resources can reach outbound services without public exposure
* **Security Groups and Database:** Chained security groups from frontend to backend (`port 80` and `port 5000`) to PostgreSQL (`port 5432`) and provisioned `app postgres db` inside a private DB subnet group
* **Compute and Verification:** Deployed the Node.js backend on Elastic Beanstalk and the Nginx frontend on EC2, verifying data submission and retrieval through the web portal.
