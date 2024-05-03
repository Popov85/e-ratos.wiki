# This deployment method is suitable for prod!

For production deployment, the following AWS services have to be provisioned:

* RDS cluster (MySQL 8.x)
* Elastic Cache cluster (based on Redis 7.x)
* A fleet of 1-N EC2 instances, x86, t3.medium/t3.large, either AWS Linux or Ubuntu;
* ALB (Application Load Balancer), connected to target group made of EC2 instances;
* Managed ACM TLS certificate for your domain, like mit-ratos.edu.us))
* Route 53 records of type alias or CNAME routed to your ALB;
* (Optionally) CloudFront distribution, with origin pointing to ALB

