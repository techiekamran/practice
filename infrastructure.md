# infrastructure.md
# Matrimonial Staging — AWS Infrastructure Guide

## Overview

| Setting         | Value                          |
|-----------------|-------------------------------|
| Cloud Provider  | AWS                            |
| Region          | ap-southeast-2 (Sydney)        |
| Account ID      | 296760889289                   |
| Cluster Name    | default                        |
| Environment     | staging                        |
| Container Runtime | AWS Fargate (Serverless)     |
| Active Services | 2                              |
| Running Tasks   | 2                              |

---

## Architecture Diagram

```
Internet
    |
    | (Port 8000)
    |
[matrimonial-api-staging]          [matrimonial-worker-staging]
  Fargate Task (0.5 vCPU / 1 GB)    Fargate Task (2 vCPU / 16 GB)
  Container: Main                    Container: Main
  Port: 8000/tcp                     Port: None (background worker)
  Command: default                   Command: python -m app.worker
    |                                    |
    |___________________________________|
                    |
            [Shared Resources]
                    |
    ----------------------------------------
    |           |           |              |
  ECR Repo   Secrets    CloudWatch     IAM Roles
             Manager      Logs
```

---

## 1. ECS Cluster

| Setting      | Value                                                              |
|--------------|--------------------------------------------------------------------|
| Cluster Name | default                                                            |
| ARN          | arn:aws:ecs:ap-southeast-2:296760889289:cluster/default            |
| Region       | ap-southeast-2                                                     |
| Launch Type  | Fargate                                                            |

---

## 2. Service: matrimonial-api-staging

### Service Settings

| Setting              | Value                                                                                      |
|----------------------|-------------------------------------------------------------------------------------------|
| Service Name         | matrimonial-api-staging                                                                    |
| ARN                  | arn:aws:ecs:ap-southeast-2:296760889289:service/default/matrimonial-api-staging            |
| Launch Type          | FARGATE                                                                                    |
| Scheduling Strategy  | REPLICA                                                                                    |
| Desired Count        | 1                                                                                          |
| Running Count        | 1                                                                                          |
| Deployment Min       | 100%                                                                                       |
| Deployment Max       | 200%                                                                                       |
| Load Balancer        | None                                                                                       |

### Task Definition: default-matrimonial-api-staging:118

| Setting                | Value                                                              |
|------------------------|--------------------------------------------------------------------|
| Family                 | default-matrimonial-api-staging                                    |
| Revision               | 118                                                                |
| CPU                    | 512 units (0.5 vCPU)                                               |
| Memory                 | 1024 MB (1 GB)                                                     |
| Network Mode           | awsvpc                                                             |
| OS / Architecture      | Linux / X86_64                                                     |
| Compatibilities        | FARGATE                                                            |
| Execution Role         | arn:aws:iam::296760889289:role/ecsTaskExecutionRole-matrimonial-staging |
| Task Role              | arn:aws:iam::296760889289:role/ECSMatrimonialApiTaskRole            |

### Container: Main

| Setting              | Value                                                                                                      |
|----------------------|------------------------------------------------------------------------------------------------------------|
| Image                | 296760889289.dkr.ecr.ap-southeast-2.amazonaws.com/matrimonial-api@sha256:62a6fb0b37913d23cb4ca8388cf1ed492e18c343202ecc7d6bfea844070a2a67 |
| Port Mapping         | 8000/tcp (containerPort: 8000, hostPort: 8000)                                                             |
| Essential            | true                                                                                                       |
| Health Check         | Not configured                                                                                             |
| Log Driver           | awslogs                                                                                                    |
| Log Group            | /aws/ecs/default/matrimonial-api-staging-fafd                                                              |
| Log Stream Prefix    | ecs                                                                                                        |
| Log Region           | ap-southeast-2                                                                                             |

### Environment Variables

| Variable Name                      | Source      |
|------------------------------------|-------------|
| APP_ENV                            | Plain value |
| APP_DEBUG                          | Plain value |
| MAX_REQUEST_SIZE_MB                | Plain value |
| PUSH_DATA_ONLY                     | Plain value |
| TRUST_PROXY_HEADERS                | Plain value |
| AWS_REGION                         | Plain value |
| AWS_S3_BUCKET                      | Plain value |
| AWS_S3_ENABLED                     | Plain value |
| AWS_S3_URL_EXPIRY_SECONDS          | Plain value |
| COGNITO_IDENTITY_POOL_ID           | Plain value |
| COGNITO_IDENTITY_REGION            | Plain value |
| COGNITO_DEVELOPER_PROVIDER_NAME    | Plain value |
| FACE_COMPARE_REGION                | Plain value |
| FACE_LIVENESS_REGION               | Plain value |
| FCM_PROJECT_ID                     | Plain value |
| CASHFREE_CLIENT_ID                 | Plain value |
| CASHFREE_CLIENT_SECRET             | Plain value |
| CASHFREE_ENV                       | Plain value |
| CASHFREE_DIGILOCKER_REDIRECT_URL   | Plain value |
| RAZORPAY_KEY_ID                    | Plain value |
| RAZORPAY_KEY_SECRET                | Plain value |
| RAZORPAY_WEBHOOK_SECRET            | Plain value |
| OTP_EMAIL_PROVIDER                 | Plain value |
| SES_FROM_EMAIL                     | Plain value |
| SES_REGION                         | Plain value |
| FAST2SMS_API_KEY                   | Plain value |
| SMS_RETRIEVER_APP_HASH             | Plain value |
| SUPPORT_EMAIL                      | Plain value |
| SUPPORT_NOTIFY_EMAIL               | Plain value |
| ADMIN_APP_URL                      | Plain value |
| PHOTO_SCREENING_QUEUE_URL          | Plain value |
| TEST_ACCOUNT_PHONES                | Plain value |
| TEST_ACCOUNT_EMAILS                | Plain value |
| DATABASE_URL                       | Secrets Manager |
| DATABASE_URL_SYNC                  | Secrets Manager |
| CHAT_REDIS_URL                     | Secrets Manager |
| JWT_SECRET_KEY                     | Secrets Manager |
| FCM_SERVICE_ACCOUNT_JSON           | Secrets Manager |
| SENTRY_DSN                         | Secrets Manager |

### Auto Scaling

| Setting      | Value                                          |
|--------------|------------------------------------------------|
| Min Tasks    | 1                                              |
| Max Tasks    | 2                                              |
| Policy Type  | TargetTrackingScaling                          |
| Policy Name  | ecs-express-gateway-autoscaling-policy         |

---

## 3. Service: matrimonial-worker-staging

### Service Settings

| Setting              | Value                                                                                         |
|----------------------|----------------------------------------------------------------------------------------------|
| Service Name         | matrimonial-worker-staging                                                                    |
| ARN                  | arn:aws:ecs:ap-southeast-2:296760889289:service/default/matrimonial-worker-staging            |
| Launch Type          | FARGATE                                                                                       |
| Scheduling Strategy  | REPLICA                                                                                       |
| Desired Count        | 1                                                                                             |
| Running Count        | 1                                                                                             |
| Deployment Min       | 100%                                                                                          |
| Deployment Max       | 200%                                                                                          |
| Load Balancer        | None                                                                                          |
| Assign Public IP     | ENABLED                                                                                       |

### Networking

| Setting         | Value                                                                 |
|-----------------|-----------------------------------------------------------------------|
| Subnet 1        | subnet-06373da8875e50616                                              |
| Subnet 2        | subnet-0ac319ada5133d9e5                                              |
| Subnet 3        | subnet-07c1009413c82b96f                                              |
| Security Group 1 | sg-0d354284f35f9b823                                                 |
| Security Group 2 | sg-0ba15b7f40bf4bfe5                                                 |

### Task Definition: default-matrimonial-worker-staging:2

| Setting                | Value                                                              |
|------------------------|--------------------------------------------------------------------|
| Family                 | default-matrimonial-worker-staging                                 |
| Revision               | 2                                                                  |
| CPU                    | 2048 units (2 vCPU)                                                |
| Memory                 | 16384 MB (16 GB)                                                   |
| Network Mode           | awsvpc                                                             |
| OS / Architecture      | Linux / X86_64                                                     |
| Compatibilities        | FARGATE                                                            |
| Execution Role         | arn:aws:iam::296760889289:role/ecsTaskExecutionRole-matrimonial-staging |
| Task Role              | arn:aws:iam::296760889289:role/ECSMatrimonialApiTaskRole            |

### Container: Main

| Setting              | Value                                                                                                      |
|----------------------|------------------------------------------------------------------------------------------------------------|
| Image                | 296760889289.dkr.ecr.ap-southeast-2.amazonaws.com/matrimonial-api@sha256:23086204f08a81d33133fae8c0f062f8c408ff7cee06018f5acd8d9351c788ff |
| Port Mapping         | None (background worker)                                                                                   |
| Command              | python -m app.worker                                                                                       |
| Essential            | true                                                                                                       |
| Health Check         | Not configured                                                                                             |
| Log Driver           | awslogs                                                                                                    |
| Log Group            | /aws/ecs/default/matrimonial-api-staging-fafd                                                              |
| Log Stream Prefix    | worker                                                                                                     |
| Log Region           | ap-southeast-2                                                                                             |

### Environment Variables

| Variable Name                   | Source      |
|---------------------------------|-------------|
| APP_ENV                         | Plain value |
| APP_DEBUG                       | Plain value |
| TRUST_PROXY_HEADERS             | Plain value |
| AWS_REGION                      | Plain value |
| AWS_S3_BUCKET                   | Plain value |
| AWS_S3_ENABLED                  | Plain value |
| AWS_S3_URL_EXPIRY_SECONDS       | Plain value |
| COGNITO_IDENTITY_POOL_ID        | Plain value |
| COGNITO_IDENTITY_REGION         | Plain value |
| COGNITO_DEVELOPER_PROVIDER_NAME | Plain value |
| FACE_COMPARE_REGION             | Plain value |
| FACE_LIVENESS_REGION            | Plain value |
| PHOTO_SCREENING_QUEUE_URL       | Plain value |
| DATABASE_URL                    | Secrets Manager |
| DATABASE_URL_SYNC               | Secrets Manager |
| CHAT_REDIS_URL                  | Secrets Manager |
| JWT_SECRET_KEY                  | Secrets Manager |
| SENTRY_DSN                      | Secrets Manager |

### Auto Scaling

| Setting   | Value                  |
|-----------|------------------------|
| Status    | Not configured         |
| Min Tasks | 1 (fixed)              |
| Max Tasks | 1 (fixed)              |

---

## 4. Shared Infrastructure

### ECR Repository

| Setting         | Value                                                                    |
|-----------------|--------------------------------------------------------------------------|
| Repository URI  | 296760889289.dkr.ecr.ap-southeast-2.amazonaws.com/matrimonial-api        |
| Region          | ap-southeast-2                                                           |
| Used by         | matrimonial-api-staging, matrimonial-worker-staging                      |

### IAM Roles

| Role Name                              | Used For                        |
|----------------------------------------|---------------------------------|
| ecsTaskExecutionRole-matrimonial-staging | Pull ECR image, write logs, read secrets |
| ECSMatrimonialApiTaskRole              | App-level AWS permissions (S3, SQS, Cognito, etc.) |

### AWS Secrets Manager

| Secret Name              | Used By                                      |
|--------------------------|----------------------------------------------|
| DATABASE_URL             | matrimonial-api-staging, matrimonial-worker-staging |
| DATABASE_URL_SYNC        | matrimonial-api-staging, matrimonial-worker-staging |
| CHAT_REDIS_URL           | matrimonial-api-staging, matrimonial-worker-staging |
| JWT_SECRET_KEY           | matrimonial-api-staging, matrimonial-worker-staging |
| FCM_SERVICE_ACCOUNT_JSON | matrimonial-api-staging only                 |
| SENTRY_DSN               | matrimonial-api-staging, matrimonial-worker-staging |

### CloudWatch Logs

| Setting          | Value                                              |
|------------------|----------------------------------------------------|
| Log Group        | /aws/ecs/default/matrimonial-api-staging-fafd      |
| API Stream Prefix | ecs                                               |
| Worker Stream Prefix | worker                                         |
| Region           | ap-southeast-2                                     |

---

## 5. Checklist to Recreate Infrastructure

Follow this exact order to recreate from scratch:

- [ ] 1. Create VPC with 3 subnets in ap-southeast-2
- [ ] 2. Create Security Groups: sg-0d354284f35f9b823, sg-0ba15b7f40bf4bfe5
- [ ] 3. Create ECR Repository: matrimonial-api
- [ ] 4. Create IAM Role: ecsTaskExecutionRole-matrimonial-staging
- [ ] 5. Create IAM Role: ECSMatrimonialApiTaskRole
- [ ] 6. Create Secrets in Secrets Manager: DATABASE_URL, DATABASE_URL_SYNC, CHAT_REDIS_URL, JWT_SECRET_KEY, FCM_SERVICE_ACCOUNT_JSON, SENTRY_DSN
- [ ] 7. Create CloudWatch Log Group: /aws/ecs/default/matrimonial-api-staging-fafd
- [ ] 8. Create ECS Cluster: default
- [ ] 9. Create Task Definition: default-matrimonial-api-staging (0.5 vCPU / 1 GB, port 8000)
- [ ] 10. Create Task Definition: default-matrimonial-worker-staging (2 vCPU / 16 GB, command: python -m app.worker)
- [ ] 11. Create ECS Service: matrimonial-api-staging (Fargate, Replica, desired: 1)
- [ ] 12. Create ECS Service: matrimonial-worker-staging (Fargate, Replica, desired: 1, assign public IP: enabled)
- [ ] 13. Configure Auto Scaling for matrimonial-api-staging (Min: 1, Max: 2, TargetTrackingScaling)

---

## 6. Known Gaps & Recommendations

| # | Issue                                      | Recommendation                                      |
|---|--------------------------------------------|-----------------------------------------------------|
| 1 | Worker has no auto scaling                 | Add scaling policy: Min 1, Max 3                    |
| 2 | Worker over-provisioned (2 vCPU / 16 GB)   | Rightsize to 0.5 vCPU / 2 GB after load testing    |
| 3 | No health checks on either container       | Add /health endpoint health check to both           |
| 4 | API has no Application Load Balancer       | Add ALB for production traffic routing              |
| 5 | Both services use same ECR image           | Confirm worker intentionally shares the API image   |
| 6 | No tags on services                        | Add tags: Environment=staging, Project=matrimonial  |

---

## 7. Useful Console Links

- ECS Cluster: https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/default/services?region=ap-southeast-2
- API Service: https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/default/services/matrimonial-api-staging/health?region=ap-southeast-2
- Worker Service: https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/default/services/matrimonial-worker-staging/health?region=ap-southeast-2
- ECR Repository: https://ap-southeast-2.console.aws.amazon.com/ecr/repositories/private/296760889289/matrimonial-api?region=ap-southeast-2
- CloudWatch Logs: https://ap-southeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-2#logsV2:log-groups/log-group/$252Faws$252Fecs$252Fdefault$252Fmatrimonial-api-staging-fafd
