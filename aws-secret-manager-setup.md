# AWS Secrets Manager Implementation Guide

## FastAPI + Docker Compose + EC2

This guide explains how to implement AWS Secrets Manager to securely store production environment variables and retrieve them during deployment.

## 1. Overview

Our deployment process will work like this:

1. Store production secrets in AWS Secrets Manager.
2. Give the EC2 instance permission to access the secret.
3. Install AWS CLI on EC2.
4. Retrieve the secret from AWS Secrets Manager.
5. Generate a local `.env.secrets` file.
6. Use Docker Compose to deploy the application.

**Important:** AWS Secrets Manager is the source of truth for production secrets. The `.env.secrets` file is a local copy generated on the EC2 instance for Docker Compose.

---

## 2. Create a Secret in AWS Secrets Manager

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Search for **Secrets Manager**.
3. Make sure your selected Region is `ap-southeast-1` (Singapore).
4. Click **Store a new secret**.
5. Select **Other type of secret**.
6. Add your production environment variables.

Example JSON structure:

```json
{
  "POSTGRES_DB": "your_database",
  "POSTGRES_USER": "your_username",
  "POSTGRES_PASSWORD": "your_password",
  "DATABASE_URL": "postgresql+asyncpg://...",
  "SYNC_DATABASE_URL": "postgresql://...",
  "SECRET_KEY": "your_secret_key"
}
```

7. Click **Next**.
8. Set the secret name:

```text
template-fastapi/production
```

9. Add an optional description.
10. Click **Store**.

Do not use the example values as real credentials.

---

## 3. Give EC2 Permission to Access Secrets Manager

Your EC2 instance needs permission to retrieve the secret.

We will use an **IAM Role** instead of storing AWS access keys on the server.

### Step 1: Open the EC2 IAM Role

1. Open the AWS EC2 Console.
2. Select your running EC2 instance.
3. Find the attached IAM role under Security details.
4. Click the IAM role name.
5. Open the IAM role in the IAM Console.

### Step 2: Add an IAM Policy

1. Click **Add permissions**.
2. Select **Create inline policy**.
3. Open the JSON editor.
4. Add the following policy.

Replace `YOUR_ACCOUNT_ID` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:YOUR_ACCOUNT_ID:secret:template-fastapi/production-*"
    }
  ]
}
```

5. Review the policy.
6. Save it with a name such as:

```text
ReadTemplateFastApiProductionSecret
```

**Note:** Do not remove your existing CloudWatch permissions from the EC2 role. If you use a customer-managed KMS key for the secret, the role may also need `kms:Decrypt` permission.

---

## 4. Install AWS CLI on EC2

Connect to your EC2 instance through SSH.

Check whether AWS CLI is installed:

```bash
aws --version
```

If it is not installed, run:

```bash
sudo apt update
sudo apt install awscli -y
```

Verify the installation:

```bash
aws --version
```

---

## 5. Verify EC2 IAM Role Access

Run:

```bash
aws sts get-caller-identity
```

This should return the identity associated with your EC2 IAM role.

Next, test whether EC2 can retrieve your secret:

```bash
aws secretsmanager get-secret-value \
    --secret-id template-fastapi/production \
    --region ap-southeast-1 \
    --query SecretString \
    --output text
```

If successful, EC2 can retrieve the secret.

**Security reminder:** This command prints the secret contents. Avoid running it while screen sharing or recording your terminal.

---

## 6. Prepare the Project Environment

Go to your project directory:

```bash
cd /opt/template-fastapi
```

Your `.env` file should contain only non-sensitive configuration.

Example:

```env
APP_ENV=production
COOKIE_SECURE=true
```

Remove sensitive values from `.env` after confirming that they are safely stored in Secrets Manager.

Your `.gitignore` should include:

```gitignore
.env
.env.*
!.env.example
```

This prevents environment files from being accidentally committed to Git. If a secret was previously committed, removing it from Git requires additional cleanup; `.gitignore` alone does not erase Git history.

---

## 7. Configure Docker Compose

Update your `docker-compose.yaml`.

For the API service, include both environment files:

```yaml
services:
  api:
    image: ghcr.io/feyded/template-fastapi:latest
    container_name: template-fastapi-api
    ports:
      - "8000:8000"
    env_file:
      - .env
      - .env.secrets
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-southeast-1
        awslogs-group: /template-fastapi/api
        awslogs-stream: template-fastapi-api
        awslogs-create-group: "true"

  db:
    image: postgres:17
    container_name: template-fastapi-db
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
```

### Why do we need two environment files?

- `.env` contains non-sensitive configuration.
- `.env.secrets` contains credentials retrieved from AWS Secrets Manager.
- `env_file` passes environment variables into the API container.
- `--env-file` in the Docker Compose command provides values for Compose interpolation, such as `${POSTGRES_DB}`.

---

## 8. Create deploy.sh

Create a deployment script:

```bash
nano deploy.sh
```

Paste the following:

```bash
#!/bin/bash

set -Eeuo pipefail

cd /opt/template-fastapi

SECRET_NAME="template-fastapi/production"
AWS_REGION="ap-southeast-1"
SECRETS_FILE=".env.secrets"

# Restrict permissions on generated secret files
umask 077

echo "Retrieving secrets from AWS Secrets Manager..."

aws secretsmanager get-secret-value \
    --secret-id "$SECRET_NAME" \
    --region "$AWS_REGION" \
    --query SecretString \
    --output text |
python3 -c '
import json
import os
import sys

data = json.load(sys.stdin)

required = [
    "POSTGRES_DB",
    "POSTGRES_USER",
    "POSTGRES_PASSWORD",
    "DATABASE_URL",
    "SYNC_DATABASE_URL",
    "SECRET_KEY",
]

missing = [key for key in required if key not in data]

if missing:
    raise SystemExit("Missing required secrets: " + ", ".join(missing))

with open(sys.argv[1], "w") as file:
    for key in required:
        value = str(data[key])

        if "\n" in value or "\r" in value:
            raise SystemExit("Unexpected newline in " + key)

        file.write(f"{key}={json.dumps(value)}\n")

os.chmod(sys.argv[1], 0o600)
' "$SECRETS_FILE"

chmod 600 "$SECRETS_FILE"

echo "Secrets retrieved successfully."

echo "Pulling latest Docker image..."

docker compose \
    --env-file .env \
    --env-file "$SECRETS_FILE" \
    -f docker-compose.yaml pull api

echo "Starting application..."

docker compose \
    --env-file .env \
    --env-file "$SECRETS_FILE" \
    -f docker-compose.yaml up -d

echo "Deployment completed!"
```

Save and exit the editor.

Make the script executable:

```bash
chmod +x deploy.sh
```

### What does the script do?

1. Retrieves the secret from AWS Secrets Manager.
2. Converts the JSON secret into environment variables.
3. Generates `.env.secrets`.
4. Restricts file permissions to the owner.
5. Pulls the latest Docker image from GHCR.
6. Starts or updates the containers.

The `set -Eeuo pipefail` instruction makes the script stop if a command or the secret-generation pipeline fails.

---

## 9. Deploy the Application

Run:

```bash
./deploy.sh
```

The script automatically retrieves the latest secret and deploys the application.

Check the running containers:

```bash
docker compose ps
```

Check API logs:

```bash
docker compose logs -f api
```

You can also check the CloudWatch log group:

```text
/template-fastapi/api
```

---

## 10. Verify Secret File Permissions

Run:

```bash
ls -l .env.secrets
```

Expected permissions should look similar to:

```text
-rw------- 1 ubuntu ubuntu ... .env.secrets
```

This means only the file owner can read or modify the file.

**Important:** Keep `.env.secrets` in `.gitignore`.

Also, keep this file on the EC2 instance while your Compose configuration references it through `env_file`. Deleting it immediately after deployment can cause later Docker Compose commands to fail because Compose still expects the file to exist.

For this setup, keep the file protected with permissions `600` and refresh it from Secrets Manager on every deployment.

---

## 11. Future Deployment Process

Whenever you push new changes to GitHub:

1. Make your code changes.
2. Push your changes to GitHub.
3. GitHub Actions builds and publishes the Docker image to GHCR.
4. Connect to your EC2 instance.
5. Navigate to the project directory:

```bash
cd /opt/template-fastapi
```

6. Run:

```bash
./deploy.sh
```

The script will:

- Retrieve the latest secrets from AWS Secrets Manager.
- Generate or refresh `.env.secrets`.
- Pull the latest Docker image.
- Recreate the application container.

You only need to create `deploy.sh` once. Reuse it for future deployments.

---

## 12. Updating Secrets

If you need to change a password or secret key:

1. Open AWS Secrets Manager.
2. Open `template-fastapi/production`.
3. Edit the secret value.
4. Save the new version.
5. Connect to EC2.
6. Run:

```bash
cd /opt/template-fastapi
./deploy.sh
```

The deployment script retrieves the latest secret version.

**Remember:** Changing a value in Secrets Manager does not automatically update an already-running container. You must recreate the container so it receives the updated environment variables.

---

## 13. Troubleshooting

### AccessDeniedException

Possible cause: The EC2 IAM role does not have permission to retrieve the secret.

Check:

- IAM policy permissions.
- Secret ARN.
- AWS Region.

### ResourceNotFoundException

Check the secret name:

```text
template-fastapi/production
```

And the Region:

```text
ap-southeast-1
```

### AWS CLI Cannot Find Credentials

Check whether your EC2 instance has the correct IAM role attached.

Do not solve this by hardcoding AWS access keys on your server.

### Docker Compose Reports Missing Variables

Make sure `.env.secrets` exists and that both `--env-file` arguments are included in your Docker Compose commands.

### API Cannot Connect to PostgreSQL

Check:

- Database credentials.
- Database URL.
- PostgreSQL container health.
- Database hostname should be `db` when using the Compose service name.

---

## 14. Security Checklist

- [ ] Production secrets are stored in AWS Secrets Manager.
- [ ] EC2 uses an IAM role.
- [ ] IAM permissions are limited to the required secret.
- [ ] `.env` and `.env.secrets` are included in `.gitignore`.
- [ ] `.env.secrets` has permissions `600`.
- [ ] No real credentials are committed to Git.
- [ ] No secrets are printed in application logs.
- [ ] Deployment retrieves the latest secret version.
- [ ] Containers are recreated after secret changes.
- [ ] Existing CloudWatch IAM permissions are preserved.

---

## 15. Final Deployment Architecture

```text
             GitHub Repository
                    |
                    v
              GitHub Actions
                    |
                    v
             Build Docker Image
                    |
                    v
              GitHub Container
                 Registry
                    |
                    v
                EC2 Server
                    |
                    v
                deploy.sh
                    |
          +---------+----------+
          |                    |
          v                    v
    AWS Secrets Manager    GHCR Docker Image
          |                    |
          v                    v
     .env.secrets          Docker Pull
          |                    |
          +---------+----------+
                    |
                    v
              Docker Compose
                    |
                    v
              FastAPI Container
                    |
                    v
              PostgreSQL DB
```

**Implementation complete!**

Your EC2 deployment now retrieves production secrets from AWS Secrets Manager instead of relying on manually maintained production credentials.
