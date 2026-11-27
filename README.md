# AWS SAA Graduation Project 1

## Scalable Web Application with ALB and Auto Scaling

The demo runs Nginx on private EC2 instances across two Availability Zones in `us-east-1`. CloudFront serves the public HTTPS page and uses an internet-facing Application Load Balancer as its origin. The ALB routes HTTP requests to the EC2 Auto Scaling group. A private Multi-AZ PostgreSQL instance provides the database tier.

## Solution architecture

![Project 1 AWS solution architecture](docs/architecture.png)

## Deployment and verification

| Component | Configuration and result |
| --- | --- |
| VPC | Public subnets route through the internet gateway. Private application subnets use NAT gateways in their own AZs. Private database subnets have no internet default route. Security groups limit app ingress to the ALB and PostgreSQL ingress to the app tier. The six subnets use the default network ACL. |
| ALB | `project1-alb` forwards HTTP port 80 to `project1-tg`. The target group checks `/health` and the two baseline targets run in `us-east-1a` and `us-east-1b`. |
| EC2 Auto Scaling | `project1-asg` uses launch template `project1-ltemplate`, version 4, with minimum and desired capacity 2 and maximum 4. Target tracking is set to 50% average CPU. The enabled step policy adds one instance above 80% CPU for five minutes. Synthetic load took the group from two to four healthy targets. Desired capacity was restored to two. |
| AWS WAF | The regional web ACL `project1-alb-waf` is attached to the ALB. It uses AWS managed Common, Known Bad Inputs, and SQL Injection rule groups. The demo remained available after association. |
| CloudFront | Viewer HTTP redirects to HTTPS. The `*.png` behavior uses the managed `CachingOptimized` policy. Requests for `/nginx-logo.png` showed a cache miss followed by a cache hit. |
| Route 53 | `demo.project1.test` resolves in the project VPC through a private A alias to the ALB. A separate Route 53 health check on the ALB `/health` endpoint passed. |
| Systems Manager | Session Manager provided access to private EC2 and forwarded PostgreSQL traffic through a private application instance. |
| RDS | Private Multi-AZ PostgreSQL instance `project1-rds` failed over from `us-east-1a` to `us-east-1b`. Private EC2 reconnected over TLS. An authenticated PostgreSQL session through Systems Manager returned one sample row. |
| CloudWatch and SNS | `project1-observability` shows ALB, EC2, Auto Scaling, and RDS metrics. `project1-unhealthy-targets` sends to `project1-alerts`. A synthetic alarm reached a temporary private queue through SNS. The queue was removed after the test. |

### Database demo scope

The public web page serves static content. The PostgreSQL sample query ran through Systems Manager in a separate authenticated session.

## Live demo

[Project 1 via CloudFront](https://dy7071r3i4br.cloudfront.net/)
