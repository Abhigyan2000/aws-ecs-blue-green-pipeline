# AWS ECS Blue/Green Deployment Pipeline

Production-oriented Terraform for deploying containerized applications on AWS using ECS on EC2, CodePipeline, CodeBuild, and CodeDeploy. A single `terraform apply` provisions networking, image registry, CI/CD pipelines, and three isolated runtime environments (development, test, and production).

## Overview

This project implements a complete blue/green release workflow for a reference Node.js application. Infrastructure is modular, tagged consistently, and designed to support zero-downtime deployments with automated rollback on failure.

### Core capabilities

- Multi-environment ECS clusters with dedicated Application Load Balancers
- Blue/green traffic shifting via CodeDeploy with a time-based canary strategy
- Build-once, promote-through-pipeline flow for test and production
- KMS-encrypted artifacts across S3, ECR, CodeBuild, CodePipeline, and CodeDeploy
- Least-privilege IAM roles for pipeline, build, deploy, and runtime workloads
- GitHub-triggered pipelines through AWS CodeStar Connections
- CI validation with Terraform formatting, validation, and Checkov security scanning

## Architecture

| Layer | Components |
| --- | --- |
| Network | VPC across two AZs, public and private subnets, NAT gateways, security groups |
| Compute | ECS on EC2 with Auto Scaling Groups and capacity providers |
| Traffic | Per-environment ALB with blue/green target groups and dual listeners (`:80` production, `:8080` test) |
| Delivery | CodePipeline V2, CodeBuild, CodeDeploy ECS blue/green, ECR |
| Security | Customer-managed KMS key, scoped IAM policies, IMDSv2 on EC2, ECR scan-on-push |
| Observability | CloudWatch Logs, Container Insights, X-Ray daemon sidecar |

### Deployment flow

```text
Git push
  -> CodeStar Connection webhook
  -> CodePipeline
       Source  : repository artifact to encrypted S3
       Build   : Docker image build, Jest tests, coverage gate, ECR push
       Deploy  : CodeDeploy ECS blue/green canary rollout and rollback on failure
```

Development and main branches follow separate pipelines:

- **Development branch** deploys directly to the development environment.
- **Main branch** builds once, deploys to test, waits for manual approval, then deploys to production.

## Prerequisites

- Terraform >= 1.1.0
- AWS CLI configured for the target account
- Docker for local image builds and testing
- Node.js >= 18 and Yarn for the reference application
- An authorized **CodeStar Connection** to GitHub (ARN supplied in `terraform/terraform.tfvars`)

## Quick start

### 1. Clone and configure

```bash
git clone https://github.com/Abhigyan2000/aws-ecs-blue-green-pipeline.git
cd aws-ecs-blue-green-pipeline
```

Update `terraform/terraform.tfvars` with your AWS and GitHub settings:

```hcl
github_connection_arn = "arn:aws:codestar-connections:us-east-1:<account-id>:connection/<connection-id>"
github_owner          = "Abhigyan2000"
github_repo           = "aws-ecs-blue-green-pipeline"
main_branch_name      = "main"
dev_branch_name       = "develop"
```

### 2. Provision infrastructure

```bash
cd terraform
terraform init
terraform plan
terraform apply
terraform output
```

Outputs include the public DNS names for the development, test, and production load balancers.

### 3. Run the reference application locally

```bash
cd Test_App
yarn all-install
yarn start
yarn test
```

The application is available at `http://localhost:3000`.

## Project structure

```text
.
├── terraform/                 # Root module and child modules
│   ├── vpc/                   # VPC, subnets, routing, NAT
│   ├── security-groups/       # ALB and ECS security groups
│   ├── alb/                     # Load balancers and target groups
│   ├── asg/                     # Launch template and Auto Scaling Group
│   ├── ecs/                     # ECS clusters and services
│   ├── task_definition/         # Task definitions with X-Ray sidecar
│   ├── ecr/                     # Container registry
│   ├── kms/                     # Encryption key
│   ├── s3/                      # Pipeline artifact bucket
│   ├── iam/                     # IAM roles and policies
│   ├── codebuild/               # Build projects
│   ├── codedeploy/              # Deployment groups
│   ├── codepipeline_dev/        # Development pipeline
│   └── codepipeline_main/       # Test and production pipeline
├── Test_App/                  # Express + React reference application
├── buildspec.yml              # Active CodeBuild specification
├── .github/workflows/ci.yml   # Terraform and security checks
└── renovate.json              # Dependency update automation
```

## Configuration reference

| Variable | Description | Example |
| --- | --- | --- |
| `aws_region` | AWS region | `us-east-1` |
| `project_name` | Resource name prefix | `blue-green-dep-app` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `asg_ec2_instance_type` | EC2 instance type for ECS hosts | `t2.large` |
| `container_port` | Application container port | `3000` |
| `github_connection_arn` | CodeStar Connection ARN | Required |
| `main_branch_name` | Branch for test/prod pipeline | `main` |
| `dev_branch_name` | Branch for development pipeline | `develop` |

Tags are applied globally through `provider.default_tags`, so child modules do not require per-resource tag plumbing.

## Operations

### Trigger a deployment

Push to the configured branch:

```bash
git push origin develop   # development pipeline
git push origin main      # test -> approval -> production pipeline
```

Approve production promotion from the CodePipeline console when prompted.

### Validate infrastructure locally

```bash
cd terraform
terraform fmt -check -recursive
terraform validate
```

### Run application tests

```bash
cd Test_App
yarn test
yarn test --coverage
```

CodeBuild enforces a minimum coverage threshold during pipeline execution.

## Security notes

- Pipeline and runtime IAM roles are scoped to required services and resources.
- EC2 instances enforce IMDSv2.
- ECR image scanning is enabled on push.
- ALB deletion protection and invalid header dropping are enabled.
- Pull requests run Terraform checks and Checkov analysis via GitHub Actions.

## State management

This repository uses local Terraform state by default. For shared or production use, migrate state to a remote backend (for example, S3 with DynamoDB state locking) and never commit state files to version control.

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| Pipeline stuck at Source | Verify the CodeStar Connection status is **Available** in the AWS console |
| CodeBuild Docker failures | Confirm `privileged_mode` is enabled where required for Docker-in-Docker |
| CodeDeploy rollback | Review deployment events; failed deployments roll back automatically |
| Terraform state lock | Use `terraform force-unlock <lock-id>` only when the lock is stale |

## License

MIT License. See [LICENSE](LICENSE) for details.