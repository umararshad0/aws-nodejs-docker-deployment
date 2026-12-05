# AWS Node.js Docker Deployment

A containerized Node.js application deployed on AWS EC2 using Docker and Nginx, with automated Docker build validation, application health checks, container security hardening, and AWS CloudWatch monitoring configuration.

## Project Overview

This project implements a containerized Node.js and Express application hosted on an AWS EC2 Ubuntu instance.

Docker provides an isolated and reproducible application runtime, while Nginx acts as a reverse proxy, handling incoming HTTP requests and forwarding them to the application.

The deployment combines application containerization, health monitoring, non-root container execution, GitHub Actions CI, and CloudWatch Agent configuration to establish a structured application deployment and operations environment.

## Problem Statement

Deploying and maintaining a Node.js application on a cloud server introduces several operational challenges:

- Maintaining a consistent application runtime and dependency environment.
- Managing application deployment and container lifecycle.
- Separating public-facing traffic from internal application services.
- Configuring secure access to application processes.
- Detecting application failures and service interruptions.
- Automating build validation to identify deployment issues.
- Collecting infrastructure metrics and application logs.

Without a structured deployment approach, applications can become difficult to reproduce, troubleshoot, secure, and maintain.

## Solution and Approach

This project addresses these challenges through a Docker-based deployment architecture on AWS EC2.

The implementation combines:

| Component | Responsibility |
|---|---|
| AWS EC2 | Provides the cloud-hosted application environment |
| Ubuntu | Provides the server operating system |
| Docker | Packages the application and production dependencies |
| Node.js | Provides the JavaScript runtime |
| Express.js | Handles application routes and HTTP requests |
| Nginx | Acts as the public-facing reverse proxy |
| Docker HEALTHCHECK | Monitors application availability through `/health` |
| GitHub Actions | Automates Docker image build validation |
| AWS CloudWatch Agent | Provides configuration for infrastructure metrics and log collection |

The application runs inside a Docker container, while Nginx forwards external HTTP requests to the application through the EC2 host's local interface.

This separates the public-facing traffic layer from the application runtime and provides a foundation for deployment, monitoring, and troubleshooting.

## Methodology and Implementation

The project follows a structured engineering workflow.

| Phase | Implementation |
|---|---|
| 1. Application setup | Configured the Node.js and Express application and HTTP endpoints |
| 2. Containerization | Created a Dockerfile and built the application image |
| 3. Cloud deployment | Deployed the containerized application on an AWS EC2 Ubuntu instance |
| 4. Reverse proxy | Configured Nginx to forward incoming requests to the application |
| 5. Reliability | Implemented an application health endpoint and Docker health checks |
| 6. Security | Configured non-root container execution and production dependencies |
| 7. CI automation | Added GitHub Actions Docker image build validation |
| 8. Monitoring | Prepared CloudWatch Agent configuration for metrics and log collection |
| 9. Validation | Tested application responses, container health, Docker execution, and Nginx configuration |

## Architecture

### Application Request Flow

```mermaid
flowchart TD
    User[Internet User] --> EC2[AWS EC2 Instance]
    EC2 --> Nginx[Nginx Reverse Proxy]
    Nginx --> Docker[Docker Container]
    Docker --> App[Node.js Express Application]
    App --> Health[Health Endpoint /health]
```

The application request flow is:

1. A user sends an HTTP request.
2. The EC2 instance receives the request.
3. Nginx accepts the request on the public-facing HTTP port.
4. Nginx forwards the request to the application on the local interface.
5. The Docker container processes the request through Express.
6. The application returns the HTTP response.

### CI and Monitoring Architecture

```mermaid
flowchart TD
    Developer[Developer] --> GitHub[GitHub Repository]
    GitHub --> Actions[GitHub Actions]
    Actions --> Build[Docker Image Build Validation]

    EC2[AWS EC2 Instance] --> Agent[CloudWatch Agent]
    Agent --> Metrics[CloudWatch Metrics]
    Agent --> Logs[CloudWatch Logs]
    Metrics --> Alarm[CloudWatch Alarms]
```

**Monitoring implementation note:** The diagram represents the intended AWS monitoring integration. CloudWatch Agent configuration and documentation are included in the repository. Live metrics, logs, and alarms should only be considered operational after deployment and verification in AWS.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud hosting |
| Ubuntu | Server operating system |
| Docker | Application containerization |
| Node.js | JavaScript runtime |
| Express.js | Web application framework |
| Nginx | Reverse proxy |
| Git and GitHub | Version control |
| GitHub Actions | CI automation |
| AWS CloudWatch | Monitoring and logging |
| CloudWatch Agent | Metrics and log collection |
| JSON | Monitoring configuration |

## Key Features

- Node.js and Express application.
- Docker-based application deployment.
- AWS EC2 hosting architecture.
- Nginx reverse proxy configuration.
- Application health endpoint.
- Docker container health checks.
- Non-root container execution.
- Production dependency installation.
- Automated Docker image build validation.
- CloudWatch Agent configuration.
- Infrastructure monitoring documentation.
- Deployment architecture and troubleshooting guides.

## Screenshots and Deployment Evidence

The following screenshots document application deployment, Docker configuration, container execution, AWS EC2 infrastructure, and Nginx reverse proxy validation.

### 1. Application Deployment

**Node.js Application Running**

![Node.js application running](docs/screenshots/nodeapp-running.png)

**Application Docker Deployment**

![Application Docker deployment](docs/screenshots/App-docker-deploy.png)

### 2. Docker Configuration and Container Management

**Dockerfile Configuration**

![Dockerfile configuration](docs/screenshots/dockerfile.png)

**Running Docker Containers**

![Docker containers](docs/screenshots/nodeapp-docker-containers.png)

**Docker Container Status**

![Docker container status](docs/screenshots/nodeapp-docker-ps.png)

**Docker Process Verification**

![Docker process verification](docs/screenshots/docker-ps.png)

**Container Logs**

![Docker logs](docs/screenshots/docker-logs.png)

### 3. AWS EC2 and Nginx Configuration

**EC2 Instance Running Nginx**

![EC2 running Nginx](docs/screenshots/ec2-running-nginx.png)

**Nginx Configuration Validation**

![Nginx configuration test](docs/screenshots/nginx%20-t.png)

**Nginx Reverse Proxy Request Test**

![Curl Nginx test](docs/screenshots/curl-nginx-test.png)

### 4. Deployment Architecture

**AWS Node.js Docker Deployment Architecture**

![AWS Node.js Docker architecture](docs/screenshots/aws-nodejs-docker-architecture.png)

## Repository Structure

```text
aws-nodejs-docker-deployment/
│
├── .github/
│   ├── workflows/
│   │   └── docker-ci.yml
│   └── dependabot.yml
│
├── docs/
│   ├── screenshots/
│   │   ├── App-docker-deploy.png
│   │   ├── aws-nodejs-docker-architecture.png
│   │   ├── curl-nginx-test.png
│   │   ├── docker-logs.png
│   │   ├── docker-ps.png
│   │   ├── dockerfile.png
│   │   ├── ec2-running-nginx.png
│   │   ├── nginx -t.png
│   │   ├── nodeapp-docker-containers.png
│   │   └── nodeapp-docker-ps.png
│   │
│   ├── cloudwatch-monitoring.md
│   ├── deployment-architecture.md
│   ├── docker-security.md
│   └── troubleshooting.md
│
├── monitoring/
│   └── cloudwatch-agent.json
│
├── app.js
├── Dockerfile
├── .dockerignore
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Local Setup

### Prerequisites

- Node.js
- npm
- Docker
- Git

### Clone the Repository

```bash
git clone https://github.com/umararshad0/aws-nodejs-docker-deployment.git
cd aws-nodejs-docker-deployment
```

### Install Dependencies

```bash
npm install
```

### Start the Application

```bash
npm start
```

The application runs at:

```text
http://localhost:3000
```

### Test the Health Endpoint

```bash
curl http://localhost:3000/health
```

Example response:

```json
{
  "status": "healthy",
  "uptime": 125.45
}
```

The uptime value is illustrative and will vary between executions.

## Docker Deployment

### Build the Docker Image

```bash
docker build -t aws-nodejs-docker-deployment .
```

### Run the Container

```bash
docker run -d \
  --name nodejs-app \
  --restart unless-stopped \
  -p 127.0.0.1:3000:3000 \
  aws-nodejs-docker-deployment
```

The loopback binding makes the application accessible through the EC2 host's local interface. Nginx can forward incoming requests without exposing port 3000 directly to the internet.

### Verify the Container

```bash
docker ps
```

### Test Application Availability

```bash
curl http://127.0.0.1:3000/health
```

### Inspect Container Health

```bash
docker inspect --format='{{.State.Health.Status}}' nodejs-app
```

### View Application Logs

```bash
docker logs nodejs-app
```

## Nginx Reverse Proxy Configuration

Nginx acts as the public-facing entry point and forwards incoming HTTP requests to the Node.js application.

Example configuration:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Validate the Nginx configuration:

```bash
sudo nginx -t
```

Reload Nginx after configuration changes:

```bash
sudo systemctl reload nginx
```

## Security Configuration

### Docker Security

The application container incorporates the following security controls:

- Runs as a non-root `node` user.
- Installs production dependencies only.
- Cleans the npm cache after installation.
- Uses appropriate application file ownership.
- Includes a Docker health check.
- Avoids unnecessary container privileges.

Additional hardening recommendations, including read-only filesystems, dropped Linux capabilities, and resource limits, are documented in `docs/docker-security.md`.

### AWS Security Group

Recommended inbound rules:

| Port | Protocol | Source | Purpose |
|---|---|---|---|
| 22 | TCP | Restricted administrator IP | SSH access |
| 80 | TCP | `0.0.0.0/0` | HTTP traffic |
| 443 | TCP | `0.0.0.0/0` | HTTPS traffic when TLS is configured |

SSH access should be restricted to trusted IP addresses.

HTTPS requires a valid TLS certificate and Nginx TLS configuration before it can be considered active. Opening port 443 alone does not enable HTTPS.

## GitHub Actions CI

The GitHub Actions workflow is located at:

```text
.github/workflows/docker-ci.yml
```

The workflow automates Docker image build validation.

Its execution process:

1. Checks out the repository.
2. Sets up Docker Buildx.
3. Builds the Docker image.
4. Reports build success or failure.

This workflow validates Docker builds on configured repository events. It does not currently publish images to a container registry or automatically deploy to AWS.

## AWS CloudWatch Monitoring

The repository includes CloudWatch Agent configuration:

```text
monitoring/cloudwatch-agent.json
```

The configuration covers collection of:

- CPU utilization.
- Memory utilization.
- Disk usage.
- Docker container log files.
- Application-related log data.

The configuration uses the `NodeJSDockerDeployment` metrics namespace and the `/aws/docker/nodejs/app` log group.

The accompanying documentation covers:

- EC2 IAM role permissions.
- CloudWatch Agent installation.
- Metrics and log collection.
- CloudWatch alarm configuration.
- Monitoring security and cost considerations.

**Deployment status:** The repository contains monitoring configuration and an implementation guide. Live CloudWatch collection requires the agent, IAM permissions, and AWS resources to be configured and verified.

## Deployment Validation

The project includes the following implementation checks:

| Component | Validation |
|---|---|
| Node.js application | Application starts successfully |
| Health endpoint | Returns HTTP 200 and JSON status |
| Docker image | Builds successfully |
| Docker container | Starts successfully |
| Container user | Non-root execution verified |
| Docker health check | Container reports healthy |
| Nginx | Configuration validation and request testing |
| GitHub Actions | Docker build workflow configured |
| Documentation | Architecture, security, monitoring, and troubleshooting guides included |

Live CloudWatch metrics and logs should only be marked as verified after completing the AWS integration and testing.

## Documentation

Additional technical documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| [Deployment Architecture](docs/deployment-architecture.md) | Architecture overview, components, and deployment flow |
| [Docker Security](docs/docker-security.md) | Container hardening and security recommendations |
| [CloudWatch Monitoring](docs/cloudwatch-monitoring.md) | Agent configuration, metrics, logs, and alarms |
| [Troubleshooting Guide](docs/troubleshooting.md) | Common deployment and operational issues |

## Useful Docker Commands

View running containers:

```bash
docker ps
```

View all containers:

```bash
docker ps -a
```

List Docker images:

```bash
docker images
```

View application logs:

```bash
docker logs nodejs-app
```

Restart the application:

```bash
docker restart nodejs-app
```

Stop the container:

```bash
docker stop nodejs-app
```

Remove the container:

```bash
docker rm nodejs-app
```

## Project Outcome

This project brings together application containerization, cloud infrastructure, reverse proxy configuration, container health monitoring, security hardening, CI automation, and monitoring configuration.

It establishes a structured deployment architecture for running a Node.js application on AWS EC2 while documenting the operational practices required to maintain, secure, and troubleshoot the environment.

## Author

**Umar Arshad**

GitHub: [@umararshad0](https://github.com/umararshad0)

Repository: [aws-nodejs-docker-deployment](https://github.com/umararshad0/aws-nodejs-docker-deployment)
