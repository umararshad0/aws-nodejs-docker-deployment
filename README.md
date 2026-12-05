# AWS Node.js Docker Deployment

A Node.js and Express application containerized with Docker and served through Nginx on an AWS EC2 host.

## Problem & Solution

- **Problem:** A web service needs a repeatable runtime and a clear boundary between the public proxy and application port.
- **Approach:** Docker runs the app while Nginx handles incoming HTTP requests and forwards them to Node.js.
- **Outcome:** The deployment demonstrates container operations and a reverse-proxy path that keeps the app port private.

## Screenshots

<table>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/dockerfile.png" alt="Dockerfile" width="420">
      <br><sub>Dockerfile</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/docker-ps.png" alt="Docker containers running" width="420">
      <br><sub>Docker containers running</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/docker-logs.png" alt="Docker application logs" width="420">
      <br><sub>Docker application logs</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/nginx%20-t.png" alt="Nginx configuration test" width="420">
      <br><sub>Nginx configuration test</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/curl-nginx-test.png" alt="Nginx reverse proxy test" width="420">
      <br><sub>Nginx reverse proxy test</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/nodeapp-running.png" alt="Node.js application running" width="420">
      <br><sub>Node.js application running</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/ec2-running-nginx.png" alt="EC2 instance running Nginx" width="420">
      <br><sub>EC2 instance running Nginx</sub>
    </td>
    <td></td>
  </tr>
</table>

## Architecture Diagram

![AWS Node.js Docker deployment architecture](docs/screenshots/aws-nodejs-docker-architecture.png)

### Architecture Notes

**Request flow:** Internet → AWS Elastic IP → EC2 Ubuntu → Nginx on port 80 → Dockerized Node.js/Express application on `127.0.0.1:3000`.

## Project Details

### Technologies


- AWS EC2 and Elastic IP
- Ubuntu Linux
- Node.js and Express.js
- Docker
- Nginx
- Git and GitHub


### Deployment Features


- Node.js application running inside a Docker container
- Nginx configured as a reverse proxy
- Application port 3000 bound to `127.0.0.1`, rather than exposed directly to the internet
- Public HTTP traffic routed through Nginx on port 80
- AWS Security Group configured to restrict SSH access
- Docker container configured with the `unless-stopped` restart policy
- Docker image built on the EC2 instance
- Application source code tracked with Git and GitHub


### Project Structure


```text
aws-nodejs-docker-deployment/
├── app.js
├── Dockerfile
├── .dockerignore
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── docs/
    └── screenshots/
        ├── aws-nodejs-docker-architecture.png
        └── ...
```


### Run Locally with Node.js


Clone the repository and enter its directory:

```bash
git clone https://github.com/umararshad0/aws-nodejs-docker-deployment.git
cd aws-nodejs-docker-deployment
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
node app.js
```

The application listens on:

```text
http://localhost:3000
```


### Build the Docker Image


```bash
docker build -t node-app:1.0 .
```


### Run the Docker Container


```bash
docker run -d \
  --name node-app-container \
  -p 127.0.0.1:3000:3000 \
  node-app:1.0
```


### Configure the Restart Policy


```bash
docker update --restart unless-stopped node-app-container
```


### Nginx Reverse Proxy


Nginx forwards incoming HTTP requests on port 80 to the Node.js application at `127.0.0.1:3000`.

Example server configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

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

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```


### Security


The application port is bound to the EC2 instance's loopback interface instead of being published directly to the internet.

```text
127.0.0.1:3000 → Container port 3000
```

External HTTP traffic follows:

```text
Internet → Nginx → Docker → Node.js/Express
```

The AWS Security Group was configured for:

- **HTTP:** port 80
- **HTTPS:** port 443
- **SSH:** port 22 restricted to the administrator's IP address

*Opening port 443 in a Security Group does not by itself enable HTTPS; a valid TLS certificate and HTTPS server configuration are also required.*


### Useful Commands


Check running containers:

```bash
docker ps
```

View application logs:

```bash
docker logs node-app-container
```

Restart the container:

```bash
docker restart node-app-container
```

Check Nginx configuration:

```bash
sudo nginx -t
```

Check Nginx status:

```bash
sudo systemctl status nginx
```


### Deployment Verification


The deployment was tested at several levels:

1. Node.js application
2. Docker container
3. Nginx reverse proxy
4. Public AWS Elastic IP

HTTP requests returned successful `200 OK` responses during testing.

The EC2 instance, Elastic IP, Security Group, and Nginx host configuration were set up outside this repository; the project does not provision AWS resources. Stop or terminate lab resources and release an unused Elastic IP when finished to avoid ongoing AWS charges.


### Purpose


This project demonstrates hands-on practice with AWS EC2, Ubuntu, Docker-based application deployment, Nginx reverse proxying, network isolation, container process management, and Git-based version control.

## Author

**Umar Arshad** · [GitHub](https://github.com/umararshad0)
---

## Documentation

Detailed project documentation:

- [Deployment Architecture](docs/deployment-architecture.md)
- [CloudWatch Monitoring](docs/cloudwatch-monitoring.md)
- [Docker Security Hardening](docs/docker-security.md)
- [Deployment Troubleshooting](docs/troubleshooting.md)

## Project Capabilities

- Dockerized Node.js application
- Application health endpoint
- Docker container health checks
- Automated Docker image builds using GitHub Actions
- AWS CloudWatch monitoring configuration
- Non-root container execution and security hardening
- Deployment architecture and troubleshooting documentation