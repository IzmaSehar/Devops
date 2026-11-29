# Custom Domain HTTPS & Path-Based Routing on AWS

Walkthrough documentation for routing `ignitespace.online` (the custom domain used in this lab, delegated to Amazon Route 53) through an AWS Certificate Manager (ACM) SSL/TLS certificate, an Application Load Balancer (`ignite-alb`), and an Nginx reverse proxy on EC2 to `/app1/` and `/app2/` while preventing direct public access to application instances[cite: 67, 68, 69, 70, 71, 75, 77, 79, 80, 81, 82].

## Architecture Summary

* **DNS & Domain Delegation:** Created a public hosted zone for `ignitespace.online` in Route 53 and pointed the domain nameservers from Hostinger to Route 53
* **SSL/TLS Encryption:** Requested a public ACM certificate for `ignitespace.online` and `*.ignitespace.online` using DNS validation and Route 53 CNAME records
* **Security Group Isolation:** Chained security groups (`alb-sg`, `nginx-sg`, and `backend-apps-sg`) so public traffic enters through the load balancer and proxy rather than hitting application instances directly
* **Reverse Proxy & Load Balancing:** Configured Nginx path routing (`/app1/` and `/app2/`) behind target group `tg-nginx-proxy` and load balancer `ignite-alb` with HTTP (80) to HTTPS (443) 301 redirection and Route 53 A Alias records
* **Verification:** Confirmed HTTP to HTTPS redirection, path-based responses for `/app1/` and `/app2/`, and connection timeouts when requesting the application instances directly by public IP[cite: 67, 68, 69, 70, 71, 72, 73, 74, 77, 78, 79, 80, 81, 82]
