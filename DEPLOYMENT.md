# Deployment Guide - AI Among Us

This document covers all deployment options for the AI Among Us application.

---

## Table of Contents

1. [Local Development](#local-development)
2. [Docker Deployment](#docker-deployment)
3. [CI/CD Pipeline](#cicd-pipeline)
4. [Production Deployment](#production-deployment)
5. [Environment Variables](#environment-variables)

---

## Local Development

### Prerequisites
- Go 1.21+
- Redis 6.0+

### Quick Start

```bash
# Start Redis
redis-server

# Run application
go run main.go

# Access at http://localhost:8080
```

### With Live Reload

```bash
# Install air
go install github.com/cosmtrek/air@latest

# Run with auto-reload
air
```

---

## Docker Deployment

### Option 1: Docker Compose (Recommended)

```bash
# Start all services (app + Redis)
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Access at http://localhost:8082
```

### Option 2: Docker Build & Run

```bash
# Build image
docker build -t ai-among-us:local .

# Run with external Redis
docker run -d \
  --name ai-among-us \
  -p 8080:8080 \
  -e REDIS_ADDR=host.docker.internal:6379 \
  ai-among-us:local

# Run with Docker network
docker network create ai-network

docker run -d \
  --name redis \
  --network ai-network \
  redis:alpine

docker run -d \
  --name ai-among-us \
  --network ai-network \
  -p 8080:8080 \
  -e REDIS_ADDR=redis:6379 \
  ai-among-us:local
```

### Option 3: Pull from GitHub Container Registry

```bash
# Login (if image is private)
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin

# Pull latest image
docker pull ghcr.io/{username}/ai-among-us:latest

# Run
docker run -d \
  --name ai-among-us \
  -p 8080:8080 \
  -e REDIS_ADDR=redis:6379 \
  ghcr.io/{username}/ai-among-us:latest
```

---

## CI/CD Pipeline

### GitLab CI/CD → GitHub Container Registry

The project includes automated CI/CD pipeline that:
1. Builds Docker image on every push
2. Publishes to GitHub Container Registry
3. Tags with commit SHA, branch name, and latest

### Setup (5 minutes)

See detailed guides:
- **Quick Start**: `QUICK_START_CICD.md`
- **Full Guide**: `CICD_SETUP.md`

**TL;DR**:
1. Create GitHub Personal Access Token with `write:packages` scope
2. Add `GITHUB_USERNAME` and `GITHUB_TOKEN` to GitLab CI/CD Variables
3. Push to trigger pipeline

### Pipeline Stages

```
┌─────────┐     ┌─────────┐
│  Build  │ --> │ Publish │
└─────────┘     └─────────┘
   2-3 min        1-2 min
```

### Image Tags

```
ghcr.io/{user}/ai-among-us:latest        # Latest from main
ghcr.io/{user}/ai-among-us:main          # Latest from main
ghcr.io/{user}/ai-among-us:develop       # Latest from develop
ghcr.io/{user}/ai-among-us:abc1234       # Specific commit
```

---

## Production Deployment

### Option 1: Docker Compose (Simple)

```bash
# On production server
git clone https://gitlab.com/{username}/ai-among-us.git
cd ai-among-us

# Start services
docker-compose up -d

# Setup reverse proxy (nginx/traefik)
# Point domain to localhost:8082
```

### Option 2: Kubernetes

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-among-us
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ai-among-us
  template:
    metadata:
      labels:
        app: ai-among-us
    spec:
      containers:
      - name: app
        image: ghcr.io/{username}/ai-among-us:latest
        ports:
        - containerPort: 8080
        env:
        - name: REDIS_ADDR
          value: "redis-service:6379"
        - name: SERVER_PORT
          value: "8080"
---
apiVersion: v1
kind: Service
metadata:
  name: ai-among-us-service
spec:
  selector:
    app: ai-among-us
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

```bash
# Deploy
kubectl apply -f deployment.yaml

# Check status
kubectl get pods
kubectl get services
```

### Option 3: Cloud Platforms

#### AWS ECS

```bash
# Create task definition
aws ecs register-task-definition --cli-input-json file://task-definition.json

# Create service
aws ecs create-service \
  --cluster my-cluster \
  --service-name ai-among-us \
  --task-definition ai-among-us:1 \
  --desired-count 2
```

#### Google Cloud Run

```bash
# Deploy
gcloud run deploy ai-among-us \
  --image ghcr.io/{username}/ai-among-us:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars REDIS_ADDR=redis:6379
```

#### Azure Container Instances

```bash
# Deploy
az container create \
  --resource-group myResourceGroup \
  --name ai-among-us \
  --image ghcr.io/{username}/ai-among-us:latest \
  --dns-name-label ai-among-us \
  --ports 8080 \
  --environment-variables REDIS_ADDR=redis:6379
```

---

## Environment Variables

### Required Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVER_PORT` | `:8080` | Port for HTTP server |
| `REDIS_ADDR` | `localhost:6379` | Redis server address |
| `REDIS_DB` | `0` | Redis database number |

### Setting Variables

#### Local Development
```bash
# Create .env file
cp .env.example .env

# Edit .env
nano .env

# Run with env file
export $(cat .env | xargs) && go run main.go
```

#### Docker
```bash
# Via command line
docker run -e REDIS_ADDR=redis:6379 -e SERVER_PORT=8080 ...

# Via .env file
docker run --env-file .env ...

# Via docker-compose.yml
services:
  app:
    environment:
      - REDIS_ADDR=redis:6379
      - SERVER_PORT=8080
```

#### Kubernetes
```yaml
env:
- name: REDIS_ADDR
  value: "redis-service:6379"
- name: SERVER_PORT
  value: "8080"
```

---

## Health Checks

### Endpoint
```bash
# Check if server is running
curl http://localhost:8080

# Should return HTML page (200 OK)
```

### Docker Health Check

Add to `Dockerfile`:
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080 || exit 1
```

### Kubernetes Liveness Probe

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 30
```

---

## Monitoring

### Logs

```bash
# Docker
docker logs -f ai-among-us

# Docker Compose
docker-compose logs -f app

# Kubernetes
kubectl logs -f deployment/ai-among-us
```

### Metrics

Server logs include emoji indicators:
- 📧 Login events
- 🔌 WebSocket connections
- 💬 Chat messages
- 🗳️ Voting events
- ✅ Success operations
- ❌ Errors

### Redis Monitoring

```bash
# Connect to Redis
redis-cli

# Check keys
KEYS *

# Monitor commands
MONITOR

# Get info
INFO
```

---

## Scaling

### Horizontal Scaling (Multiple Instances)

**Current Limitation**: Phase 1 uses in-memory state, not suitable for multiple instances.

**Phase 2 Solution**: Use Redis Pub/Sub for cross-instance communication.

### Vertical Scaling

```bash
# Docker: Increase resources
docker run --memory="512m" --cpus="1.0" ...

# Kubernetes: Update resources
kubectl set resources deployment ai-among-us \
  --limits=cpu=1000m,memory=512Mi \
  --requests=cpu=500m,memory=256Mi
```

---

## Backup & Recovery

### Redis Backup

```bash
# Manual backup
redis-cli SAVE

# Copy dump file
cp /var/lib/redis/dump.rdb /backup/dump-$(date +%Y%m%d).rdb

# Restore
cp /backup/dump-20260130.rdb /var/lib/redis/dump.rdb
redis-cli SHUTDOWN
redis-server
```

### Automated Backups

```bash
# Cron job (daily at 2 AM)
0 2 * * * redis-cli SAVE && cp /var/lib/redis/dump.rdb /backup/dump-$(date +\%Y\%m\%d).rdb
```

---

## Security

### Production Checklist

- [ ] Use HTTPS/WSS (not HTTP/WS)
- [ ] Restrict CORS origins
- [ ] Add rate limiting
- [ ] Enable Redis authentication
- [ ] Use secrets management (not env vars)
- [ ] Implement JWT authentication
- [ ] Add input validation
- [ ] Enable firewall rules
- [ ] Use private container registry
- [ ] Scan images for vulnerabilities

### HTTPS Setup (nginx)

```nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/ssl/certs/cert.pem;
    ssl_certificate_key /etc/ssl/private/key.pem;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Troubleshooting

### Application Won't Start

```bash
# Check logs
docker logs ai-among-us

# Common issues:
# 1. Redis not running
redis-cli ping  # Should return PONG

# 2. Port already in use
lsof -i :8080
kill -9 <PID>

# 3. Missing environment variables
docker exec ai-among-us env | grep REDIS
```

### WebSocket Connection Fails

```bash
# Check if WebSocket upgrade is working
curl -i -N \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  http://localhost:8080/ws

# Should return 101 Switching Protocols
```

### High Memory Usage

```bash
# Check Redis memory
redis-cli INFO memory

# Clear old data
redis-cli FLUSHALL

# Restart application
docker restart ai-among-us
```

---

## Performance Tuning

### Go Application

```bash
# Build with optimizations
CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o server main.go

# Profile CPU
go tool pprof http://localhost:8080/debug/pprof/profile

# Profile memory
go tool pprof http://localhost:8080/debug/pprof/heap
```

### Redis

```bash
# Increase max memory
redis-cli CONFIG SET maxmemory 512mb

# Set eviction policy
redis-cli CONFIG SET maxmemory-policy allkeys-lru
```

---

## Cost Estimation

### Small Deployment (100 concurrent users)
- **Server**: 1 vCPU, 1GB RAM (~$10/month)
- **Redis**: 512MB (~$5/month)
- **Total**: ~$15/month

### Medium Deployment (1000 concurrent users)
- **Server**: 2 vCPU, 2GB RAM (~$20/month)
- **Redis**: 1GB (~$10/month)
- **Total**: ~$30/month

### Large Deployment (10000 concurrent users)
- **Servers**: 4x (2 vCPU, 2GB) (~$80/month)
- **Redis**: 4GB (~$40/month)
- **Load Balancer**: (~$10/month)
- **Total**: ~$130/month

---

## Support

For deployment issues:
1. Check application logs
2. Verify Redis connection
3. Review this guide
4. Check GitLab CI/CD pipeline logs
5. Verify environment variables

---

**Last Updated**: January 30, 2026
**Version**: 1.0.0
