# Scalable AWS Infrastructure with Cost Optimization
Production-ready environment with auto-scaling, ALB, RDS, and cost optimizations like S3 lifecycle and instance right-sizing.

## Architecture Overview
Internet → ALB → Auto Scaling Group → EC2 Instances → RDS
Monitoring: CloudWatch + Grafana; Cost: S3 lifecycle, reserved instances suggestions

## Project Structure
terraform/
  ├── vpc.tf
  ├── ec2.tf
  ├── alb.tf
  ├── auto-scaling.tf
  ├── rds.tf
  └── s3-lifecycle.tf
monitoring/
  ├── cloudwatch-alarms.json
  └── grafana-dashboard.json
diagrams/
  └── scalable-infra-architecture.png

## Terraform example
```hcl
provider "aws" {
  region = "us-east-1"
}
```
