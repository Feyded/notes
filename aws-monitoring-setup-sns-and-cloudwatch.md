# AWS Monitoring Setup Summary

## Overview

Configured AWS monitoring for a FastAPI application running in Docker on an EC2 instance in Singapore (`ap-southeast-1`).

The setup has two separate monitoring paths:

1. **CloudWatch Alarms + SNS** — sends an email when EC2 CPU utilization crosses the configured threshold.
2. **CloudWatch Logs** — collects the FastAPI Docker container's stdout/stderr logs so they can be viewed in AWS.

```text
EC2 instance
├── CPU utilization metric
│   └── CloudWatch Alarm
│       └── SNS topic
│           └── Email notification
│
└── Docker / FastAPI stdout and stderr
    └── Docker awslogs logging driver
        └── CloudWatch Logs
```

> CloudWatch Logs does not automatically email for every log entry. SNS is connected to the CPU alarm in this setup.

---

# Part 1 — CloudWatch Alarm and SNS Email

## 1. Create an SNS topic

1. Open the AWS Console.
2. Search for **SNS (Simple Notification Service)**.
3. Open **Topics** and choose **Create topic**.
4. Select **Standard**.
5. Enter:

| Setting | Value |
|---|---|
| Type | Standard |
| Name | `template-fastapi-alerts` |
| Display name | `FastAPI Alerts` |

6. Create the topic.

## 2. Subscribe an email address

1. Open the `template-fastapi-alerts` topic.
2. Choose **Create subscription**.
3. Configure:

| Setting | Value |
|---|---|
| Protocol | Email |
| Endpoint | Your email address |

4. Create the subscription.
5. Open the confirmation email from AWS and click **Confirm subscription**.

The subscription must be confirmed before SNS can deliver email notifications.

## 3. Select the EC2 CPU metric

1. Open **CloudWatch → Alarms → All alarms**.
2. Choose **Create alarm**.
3. Select **Select metric**.
4. Navigate to **EC2 → Per-Instance Metrics**.
5. Select your EC2 instance's `CPUUtilization` metric.

Configure:

| Setting | Value |
|---|---|
| Metric | `CPUUtilization` |
| Statistic | Average |
| Period | 5 minutes |

## 4. Configure the alarm threshold

The alarm was initially created with an 80% threshold and later changed to 40% for testing.

Current test configuration:

| Setting | Value |
|---|---|
| Threshold type | Static |
| Condition | Greater than |
| Threshold | 40 |
| Evaluation periods | 1 |
| Datapoints to alarm | 1 |

Because `CPUUtilization` is expressed as a percentage, a threshold of `40` means 40%.

With a five-minute period and one evaluation period, the alarm enters `ALARM` when the average CPU utilization for an evaluated period is greater than 40%.

## 5. Connect the alarm to SNS

In the alarm's notification settings:

1. Configure a notification for **In alarm**.
2. Select the existing SNS topic `template-fastapi-alerts`.
3. Finish creating the alarm.

Alarm name:

```text
template-fastapi-high-cpu
```

## 6. Understand the alarm states

| State | Meaning |
|---|---|
| `OK` | The alarm condition is not currently met. |
| `ALARM` | The CPU threshold condition has been met. |
| `INSUFFICIENT_DATA` | CloudWatch does not have enough data to evaluate the alarm. |

SNS sends an email when the alarm transitions into the `ALARM` state. It does not send a new email every time the metric is evaluated while the alarm remains in that state.

To return to normal production monitoring, change the threshold from the 40% test value to the desired operational threshold (for example, 80%).

---

# Part 2 — CloudWatch Logs for FastAPI

The goal was to forward the Docker container's logs to CloudWatch Logs using Docker's `awslogs` logging driver.

## 1. Check whether EC2 has an IAM role

The EC2 instance initially had no IAM role. Docker needs AWS permissions to create log groups and streams and to publish log events.

## 2. Create the IAM policy

A custom IAM policy was created with the name:

```text
TemplateFastAPICloudWatchLogs
```

Policy JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogStreams"
      ],
      "Resource": "arn:aws:logs:*:*:log-group:/template-fastapi/api:*"
    }
  ]
}
```

Permission summary:

| Permission | Purpose |
|---|---|
| `logs:CreateLogGroup` | Create the CloudWatch log group |
| `logs:CreateLogStream` | Create a log stream |
| `logs:PutLogEvents` | Send log events to CloudWatch |
| `logs:DescribeLogStreams` | Read log stream information |

The ARN identifies the target log group and its streams:

```text
arn:aws:logs:*:*:log-group:/template-fastapi/api:*
```

The first two wildcards represent any region and account. For tighter security, they can be replaced with the actual AWS region and account ID. The `CreateLogGroup` statement uses `"Resource": "*"`.

## 3. Create the EC2 IAM role

The role created was:

```text
TemplateFastAPIEC2CloudWatchRole
```

Configuration:

| Setting | Value |
|---|---|
| Trusted entity type | AWS service |
| Use case | EC2 |
| Role name | `TemplateFastAPIEC2CloudWatchRole` |
| Attached policy | `TemplateFastAPICloudWatchLogs` |

The EC2 trusted entity allows an EC2 instance to assume this role.

## 4. Attach the IAM role to the EC2 instance

1. Open **EC2 → Instances**.
2. Select the running instance.
3. Choose **Actions → Security → Modify IAM role**.
4. Select `TemplateFastAPIEC2CloudWatchRole`.
5. Choose **Update IAM role**.

The role was successfully attached and became visible in the EC2 instance's Security tab.

## 5. Configure Docker Compose

The production deployment uses the GHCR image:

```text
ghcr.io/feyded/template-fastapi:latest
```

The following `logging` section was added under the `api` service in the production `docker-compose.yaml`:

```yaml
services:
  api:
    image: ghcr.io/feyded/template-fastapi:latest
    container_name: template-fastapi-api
    ports:
      - "8000:8000"
    env_file:
      - .env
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
```

Logging settings:

| Setting | Purpose |
|---|---|
| `driver: awslogs` | Uses Docker's AWS CloudWatch Logs logging driver |
| `awslogs-region` | AWS region where the log group is located |
| `awslogs-group` | CloudWatch log group name |
| `awslogs-stream` | Log stream name for this container |
| `awslogs-create-group` | Tells Docker to create the log group if it does not exist |

AWS region:

```text
ap-southeast-1
```

This is Asia Pacific (Singapore).

## 6. Validate Docker Compose

On the EC2 instance, navigate to the deployment directory:

```bash
cd /opt/template-fastapi
```

Validate the Compose configuration:

```bash
docker compose config
```

This checks and displays the resolved Compose configuration. It does not restart containers.

The command completed without errors.

## 7. Recreate the API container

Apply the new logging configuration:

```bash
docker compose up -d --force-recreate api
```

This recreates the API container using the existing image and the updated logging configuration. It does not rebuild or pull the image.

Check container status:

```bash
docker compose ps
```

Check recent local container logs:

```bash
docker logs template-fastapi-api --tail 20
```

The API container started successfully after recreation.

## 8. View logs in CloudWatch

1. Open **CloudWatch** in the AWS Console.
2. Select the Singapore region (`ap-southeast-1`).
3. Navigate to **Logs → Log groups**.
4. Open the log group:

   ```text
   /template-fastapi/api
   ```

5. Open the log stream:

   ```text
   template-fastapi-api
   ```

6. Make an API request or open `/docs` to generate fresh log entries, then refresh the stream.

The Docker `awslogs` driver forwards new container stdout/stderr output. It does not retroactively upload logs produced before the logging configuration was applied.

---

# Part 3 — What Each AWS Service Does

| AWS service / feature | Purpose in this setup |
|---|---|
| EC2 | Runs the Ubuntu server and Docker containers |
| CloudWatch Metrics | Collects EC2 CPU utilization |
| CloudWatch Alarm | Evaluates CPU utilization against a threshold |
| SNS | Sends email notifications from the alarm |
| IAM Policy | Defines which CloudWatch Logs actions are allowed |
| IAM Role | Gives EC2 temporary AWS credentials |
| CloudWatch Logs | Stores and displays application logs |
| Docker `awslogs` driver | Forwards container stdout/stderr to CloudWatch Logs |

---

# Part 4 — Current Configuration Checklist

- [x] SNS Standard topic created: `template-fastapi-alerts`
- [x] Email subscription confirmed
- [x] EC2 `CPUUtilization` metric selected
- [x] CloudWatch alarm created: `template-fastapi-high-cpu`
- [x] Alarm connected to the SNS topic
- [x] Alarm threshold changed to 40% for testing
- [x] IAM policy created: `TemplateFastAPICloudWatchLogs`
- [x] IAM role created: `TemplateFastAPIEC2CloudWatchRole`
- [x] IAM role attached to EC2
- [x] Docker Compose configured with the `awslogs` driver
- [x] `docker compose config` completed without errors
- [x] API container recreated successfully

**Next verification:** Open the CloudWatch log group `/template-fastapi/api` in `ap-southeast-1` and confirm that the `template-fastapi-api` stream contains fresh application logs.

---

# Part 5 — Recommended Next Learning Steps

1. **CloudWatch Logs Insights** — query logs, find errors, and filter API requests.
2. **CloudWatch Dashboards** — create a dashboard for CPU utilization and application monitoring.
3. **CloudWatch Agent** — collect additional EC2 metrics such as memory and disk utilization.
4. **Log retention** — set an appropriate retention period (for example, 7 days while learning) to avoid keeping logs indefinitely.

## Operational notes

- Monitor CloudWatch Logs ingestion and storage costs.
- Avoid logging passwords, access tokens, secrets, or sensitive personal information.
- The current SNS topic is connected to the CPU alarm; CloudWatch Logs is not configured to send email alerts for log events.
- The 40% CPU threshold is a test setting. Adjust it to a suitable threshold for normal production monitoring.
