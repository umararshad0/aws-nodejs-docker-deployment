# Docker Container Security

## Security Improvements

- Run the application as the unprivileged node user.
- Set NODE_ENV to production.
- Install only production dependencies using npm ci --omit=dev.
- Clean the npm cache after installation.
- Assign application file ownership to the node user.
- Use Docker HEALTHCHECK to monitor the /health endpoint.

## Recommended Runtime Security

For deployment, consider:

- Read-only root filesystem where compatible.
- Drop unnecessary Linux capabilities.
- Disable privileged mode.
- Enable no-new-privileges.
- Set CPU and memory limits.
- Configure a suitable restart policy.

Example:

docker run -d \
  --name nodejs-app \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --memory 256m \
  --cpus 0.5 \
  -p 127.0.0.1:3000:3000 \
  aws-nodejs-docker-deployment:secure

## Validation

1. Build the Docker image.
2. Verify the application starts.
3. Check the root endpoint.
4. Check the /health endpoint.
5. Verify the container runs as a non-root user.
6. Verify Docker reports a healthy status.

## Security Notes

- Keep base images and dependencies updated.
- Never bake AWS credentials into the image.
- Use IAM roles for AWS access.
- Scan images for known vulnerabilities.
- Review runtime permissions and network exposure.
