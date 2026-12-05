# Deployment Troubleshooting Guide

## 1. Application Is Not Accessible

### Symptoms
- Browser cannot connect to the application.
- Connection refused or request timeout.

### Checks

Verify the container is running:

```bash
docker ps
```

Check application logs:

```bash
docker logs <container-name>
```

Verify port mapping:

```bash
docker port <container-name>
```

Check that the EC2 security group allows inbound traffic on the application port.

## 2. Container Exits Unexpectedly

Inspect stopped containers:

```bash
docker ps -a
```

Review container logs:

```bash
docker logs <container-name>
```

Inspect container state:

```bash
docker inspect <container-name>
```

Check available host resources:

```bash
docker stats
```

## 3. Docker Health Check Fails

Inspect health status:

```bash
docker inspect --format='{{json .State.Health}}' <container-name>
```

Test the health endpoint:

```bash
curl http://localhost:3000/health
```

Confirm the application is listening on port 3000 and review the Dockerfile health check configuration.

## 4. GitHub Actions Build Failure

- Open the repository's Actions tab.
- Select the failed workflow run.
- Review the failed step and error message.
- Reproduce the Docker build locally:

```bash
docker build -t aws-nodejs-docker-deployment:test .
```

## 5. CloudWatch Metrics or Logs Missing

Check the following:

- Confirm the CloudWatch Agent is installed and running.
- Verify the agent configuration file.
- Confirm the EC2 instance has the required IAM permissions.
- Verify the AWS region and log group.
- Review CloudWatch Agent logs:

```bash
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

## 6. High CPU or Memory Usage

Inspect host resources:

```bash
top
```

Monitor container resource usage:

```bash
docker stats
```

Review application logs for unusual activity or repeated errors.

## Operational Best Practices

- Review application and container logs regularly.
- Monitor CPU, memory, and disk utilization.
- Configure CloudWatch alarms for important thresholds.
- Keep Docker images and dependencies updated.
- Avoid running containers as root.
- Maintain backups and test recovery procedures.