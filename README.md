# AWS SAA Graduation Project 1

## Scalable Web Application with ALB and Auto Scaling

This project runs an EC2-backed demo in an existing two-AZ VPC in `us-east-1`. The Application Load Balancer routes HTTP requests to an EC2 Auto Scaling group, and a Multi-AZ PostgreSQL instance provides the database tier.

## Solution architecture

![Project 1 AWS solution architecture](docs/architecture.svg)

The diagram combines verified infrastructure and the remaining design. Dashed paths require end-to-end validation. Service icons are from the [AWS Architecture Icons package](https://aws.amazon.com/architecture/icons/).

## Live demo

[Project 1 via CloudFront](https://dy7071r3i4br.cloudfront.net/)

## Deployment evidence

| Component | Observed result |
| --- | --- |
| Application Load Balancer | `project1-alb` is active and internet-facing. Listener HTTP/80 forwards to `project1-tg`. |
| Target group | Two healthy targets on port 80, one in `us-east-1a` and one in `us-east-1b`. |
| EC2 Auto Scaling | `project1-asg` reports 2/2 healthy at desired capacity. Minimum 2, desired 2, maximum 4. Launch template `project1-ltemplate`, version 4. |
| PostgreSQL | `project1-rds` reports Available with Multi-AZ enabled. The primary was in `us-east-1a`. Application database queries and failover still require validation. |
| CloudFront | The Free-plan distribution uses the existing ALB over HTTP, redirects viewers to HTTPS, and uses `UseOriginCacheControlHeaders` for the default behavior. An HTTPS request from the application subnet returned HTTP 200 and the demo page. Static-asset cache hits remain to be verified. |
| AWS WAF | CloudFront reports core protections enabled. The direct ALB endpoint remains a separate path. The rubric’s regional ALB WAF association and rule effectiveness remain to be verified. |
| Systems Manager | Opened a Session Manager shell on a private EC2 instance and reached the RDS endpoint on TCP 5432. Authentication and a SQL query remain to be verified. |
| Route 53 | The account had zero hosted zones. A domain and hosted zone are needed for the rubric’s public ALB alias and DNS health checks. |
| HTTP smoke test | A browser request to the ALB root rendered the Project 1 page with an EC2 server identifier. |

## Console deployment and validation

1. In **VPC**, check that each public subnet routes to the internet gateway, each private application subnet uses its same-AZ NAT gateway, and the private database subnet routes remain isolated. Review network ACL rules and return traffic before applying restrictions.
2. In **EC2**, confirm that the ALB listens on the expected port, the target group health path succeeds, and the launch template uses the private application security group and the Systems Manager instance profile. Confirm the scaling policies in the Auto Scaling group.
3. In **RDS**, verify the DB subnet group, private accessibility, and PostgreSQL ingress from the application security group. From an application node, verify a TLS database connection and run `SELECT 1;` with an authorized test user.
4. In **CloudFront**, use the ALB as the origin. Redirect viewers to HTTPS. Cache an explicit static path and keep dynamic application content uncached. Request the same static object twice to verify an edge cache hit.
5. In **AWS WAF**, verify the managed application protection rules and the associated resource. Check normal traffic and confirm rule behavior through WAF metrics.
6. In **Route 53**, use an authorized hosted zone to create the rubric's alias to the ALB and validate DNS and health reporting. Use a distinct origin name if it is later used for CloudFront origin TLS.
7. In **Systems Manager**, open a Session Manager session to a private application instance and verify that no inbound SSH rule is needed.
8. In **CloudWatch** and **SNS**, confirm the project alarms and dashboard. Confirm the notification subscription, then verify alarm delivery with a controlled test.
9. Validate scale-out and recovery in the project environment and record the pre- and post-test desired capacity and healthy target count. Record an RDS failover test only after the endpoint reconnects successfully.
# aws-saa-graduation-project-1
AWS SAA Graduation Project 1 — scalable web application on EC2 with ALB, Auto Scaling, and Multi-AZ RDS.
