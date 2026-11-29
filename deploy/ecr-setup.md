
# Amazon ECR Authentication Setup

## 1. ECR Repository

- Repository: ai-powered-data-agent
- Region: ap-southeast-2 (Sydney)
- Registry: 651095937719.dkr.ecr.ap-southeast-2.amazonaws.com
- Visibility: Private

## 2. EC2 IAM Role

Attach the AI-Data-Agent-EC2-SSM-Role to the EC2 instance.

Required permissions:

- AmazonSSMManagedInstanceCore
- AI-Data-Agent-ECR-Pull-Policy

The ECR policy grants the following permissions:

- ecr:GetAuthorizationToken
- ecr:BatchGetImage
- ecr:GetDownloadUrlForLayer
- ecr:BatchCheckLayerAvailability

GetAuthorizationToken requires Resource "*".
The remaining permissions are restricted to the
ai-powered-data-agent ECR repository.

EC2 does not require ECR push or delete permissions.

## 3. Install ECR Credential Helper

Run on Ubuntu EC2:

```bash
sudo apt-get update
sudo apt-get install -y amazon-ecr-credential-helper
```

## 4. Configure Docker Authentication

Configure the root Docker configuration file:

/root/.docker/config.json

Add the following configuration while preserving
any existing Docker configuration settings:

```json
{
  "credHelpers": {
    "651095937719.dkr.ecr.ap-southeast-2.amazonaws.com": "ecr-login"
  }
}
```

Restrict file permissions:

```bash
sudo chmod 600 /root/.docker/config.json
```

## 5. Verify ECR Image Pull

```bash
sudo env AWS_ECR_DISABLE_CACHE=true docker pull 651095937719.dkr.ecr.ap-southeast-2.amazonaws.com/ai-powered-data-agent:latest
```

The credential helper uses temporary credentials
from the EC2 IAM role.

No permanent AWS access keys are required.

## 6. Systemd Authentication Configuration

The deployment service includes:

```ini
Environment="AWS_ECR_DISABLE_CACHE=true"
```

This prevents the ECR credential helper from
caching authentication tokens on disk.

## 7. Image Promotion Workflow

1. Push application code to GitHub.
2. GitHub Actions runs tests and builds the Docker image.
3. GitHub Actions publishes the image to GHCR.
4. Pull and verify the release image in AWS CloudShell.
5. Authenticate with Amazon ECR.
6. Tag and push the verified image to ECR.
7. Log out of ECR in CloudShell.
8. EC2 automatically detects and deploys the new image.
9. Verify application health and version.

## 8. Current Limitations

- GitHub-to-ECR OIDC integration is unavailable
  on the current AWS account.
- GHCR-to-ECR image promotion is manual.
- EC2 deployment after ECR publication is automatic.
- Single-container replacement causes brief downtime.
- ECR storage consumes AWS credits.

## 9. Deployment Verification

Release v1.0.2 was successfully deployed from
Amazon ECR to EC2 on November 29, 2026.

The automatic deployment and health check passed
without manually restarting the application container.