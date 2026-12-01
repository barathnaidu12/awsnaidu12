# Docker for Cloud Engineers

## Concepts
An image is an immutable template; a container is a running instance. A registry stores images. Volumes persist data and networks connect containers.

## Basic workflow
```bash
docker version
docker pull nginx:stable
docker run --name web -d -p 8080:80 nginx:stable
docker ps
docker logs web
docker exec -it web sh
docker stop web
docker rm web
```

## Build a small application image
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

Use pinned, supported base images; add a non-root user, health checks, minimal packages and a .dockerignore in production.

## Operations and security
Scan images, patch base images, avoid secrets in build args/layers, use read-only filesystems where possible, set CPU/memory limits and log to stdout/stderr.

Interview: image vs container, layer caching, bind mount vs volume, bridge networking, multi-stage builds and container isolation.

Docs: https://docs.docker.com/get-started/
