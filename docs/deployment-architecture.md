# AWS Node.js Docker Deployment Architecture

## Overview

This project demonstrates a containerized Node.js application with Docker health checks, automated Docker image builds through GitHub Actions, and AWS CloudWatch monitoring documentation.

The application uses Express and listens on port 3000.

## Architecture Diagram

```mermaid
flowchart TD
    User[Internet User] --> EC2[AWS EC2 Instance]
    EC2 --> Docker[Docker Container]
    Docker --> Node[Node.js Express Application]
    Node --> Health[Health Endpoint /health]

    Developer[Developer] --> GitHub[GitHub Repository]
    GitHub --> Actions[GitHub Actions CI]
    Actions --> Build[Docker Image Build Validation]

    EC2 --> Agent[CloudWatch Agent]
    Agent --> Metrics[CloudWatch Metrics]
    Agent --> Logs[CloudWatch Logs]
    Metrics --> Alarm[CloudWatch Alarms]
```

## Components

- **EC2:** Hosts the Dockerized application.
- **Docker:** Runs the application in an isolated container.
- **Node.js and Express:** Serve application requests on port 3000.
- **Health endpoint:** Provides application health status at `/health`.
- **GitHub Actions:** Builds and validates the Docker image on pushes and pull requests.
- **CloudWatch Agent:** Collects host metrics and application logs.
- **CloudWatch:** Stores monitoring data and supports alarm configuration.

## Deployment Flow

1. Developer pushes changes to GitHub.
2. GitHub Actions builds the Docker image.
3. The image can be deployed to an EC2 instance.
4. Docker runs the Node.js application.
5. The health check verifies application availability.
6. CloudWatch Agent collects monitoring data from the host.
7. CloudWatch stores metrics and logs and can trigger configured alarms.

## Project Scope

This repository documents and validates the container build and monitoring configuration. The AWS architecture is a deployment reference; a live AWS deployment is not implied.