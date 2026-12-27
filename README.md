# Containerised product service on Amazon ECS with blue/green deployments

A Node.js product API running on AWS Fargate behind an Application Load Balancer, with a fully automated CodePipeline that builds the image and releases it through CodeDeploy blue/green deployments. All infrastructure is in CloudFormation.

## Architecture

![Architecture diagram](docs/architecture.png)

*Solid arrows are direct requests, dashed arrows happen in the background, and dotted arrows are lookups.*

## What it demonstrates

| Area | Implementation |
| --- | --- |
| Containers | Dockerised Node.js service (`/health`, `/products`), run locally with Docker Compose and MySQL |
| Compute | ECS on Fargate, with a mix of Fargate and Fargate Spot capacity |
| Scaling | Service auto scaling targeting 50% average CPU |
| Data | RDS MySQL 8.4 in the VPC, engine version pinned |
| CI/CD | CodePipeline: GitHub → CodeBuild (build and push to ECR) → CodeDeploy |
| Releases | Blue/green deployments with two target groups and a test listener, so a new version is checked before traffic moves |
| Security | GitHub access through OIDC (`bootstrap/github-oidc-role.yaml`); no stored AWS keys |

## Design decisions

- **Images are tagged with the Git commit ID** and ECR tags are immutable, so every running container can be traced to its exact commit. If the image for a commit already exists, CodeBuild reuses it instead of failing.
- **The task definition comes from CloudFormation.** CodeBuild starts from the current definition (roles, database endpoint and secret references) and only swaps in the new image.
- **Moved from EC2 to Fargate.** The service first ran on a Graviton EC2 Auto Scaling group, then moved to Fargate to remove host management. Fargate Spot uses spare capacity at a large discount.
- **Blue/green over rolling updates**, for instant rollback by switching the load balancer back.

## Run locally

```bash
cd product-service
docker compose up
curl localhost:3000/health
curl localhost:3000/products
```

## Deploy

1. `infra/ecr.yaml`: the image repository
2. `infra/main.yaml`: VPC, RDS, ECS cluster, service and load balancer
3. `infra/pipeline.yaml`: CodePipeline, CodeBuild and the GitHub connection (deployed once by hand as `project5-pipeline`)

After that, every push to the configured branch builds and releases automatically.

## Clean up

Delete the `project5-pipeline` stack, then the main stack, then the ECR stack (empty the repository first). RDS and the load balancer are the main costs while running.
