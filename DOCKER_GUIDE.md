# Docker Deployment Guide

This guide explains how to run AI Among Us using Docker and Docker Compose.

## Prerequisites

- Docker 20.10+
- Docker Compose 2.0+

## Quick Start

### 1. Using Docker Compose (Recommended)

```bash
# Start all services (app + Redis)
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down

# Stop and remove volumes (clears Redis data)
docker-compose down -v
```

Access the application at: http://localhost:8080

### 2. Using Pre-built Image from GitHub Container Registry

```bash
# Pull the latest image
docker pull ghcr.io/ai-people-uk/chat-service:latest

# Run with Docker (requires Redis separately)
docker run -d \
  --name ai-among-us \
  -p 8080:8080 \
  -e REDIS_ADDR=host.docker.internal:6379 \
  -e REDIS_DB=0 \
  ghcr.io/ai-people-uk/chat-service:latest
```

## Configuration

### Environment Variables

All configuration is done via environment variables. Create a `.env` file or set them directly:

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `APP_PORT` | Port exposed to host | `8080` | `8080` |
| `SERVER_PORT` | Internal server port | `8080` | `8080` |
| `REDIS_ADDR` | Redis server address | `redis:6379` | `redis:6379` or `localhost:6379` |
| `REDIS_PASSWORD` | Redis password (optional) | `` | `mypassword123` |
| `REDIS_DB` | Redis database number | `0` | `0-15` |
| `REDIS_PORT` | Redis port exposed to host | `6379` | `6379` |

### Example .env File

```bash
# Application
APP_PORT=8080
SERVER_PORT=8080

# Redis
REDIS_ADDR=redis:6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_PORT=6379

# Docker Compose
COMPOSE_PROJECT_NAME=ai-among-us
```

## Docker Compose Services

### Service: `app`
- **Image**: Built from local Dockerfile
- **Ports**: `8080:8080` (configurable via `APP_PORT`)
- **Dependencies**: Redis
- **Health Check**: Checks `/api/status` endpoint
- **Restart Policy**: `unless-stopped`

### Service: `redis`
- **Image**: `redis:7-alpine`
- **Ports**: `6379:6379` (configurable via `REDIS_PORT`)
- **Persistence**: Data stored in `redis_data` volume
- **Health Check**: Redis PING command
- **Restart Policy**: `unless-stopped`

## Common Commands

### Development

```bash
# Build and start services
docker-compose up --build

# Rebuild only the app
docker-compose build app

# View real-time logs
docker-compose logs -f app

# View Redis logs
docker-compose logs -f redis

# Execute commands in running container
docker-compose exec app sh

# Access Redis CLI
docker-compose exec redis redis-cli
```

### Production

```bash
# Start in detached mode
docker-compose up -d

# Check service status
docker-compose ps

# Restart a service
docker-compose restart app

# Update to latest image
docker-compose pull
docker-compose up -d

# View resource usage
docker stats
```

### Cleanup

```bash
# Stop services
docker-compose down

# Stop and remove volumes (WARNING: deletes Redis data)
docker-compose down -v

# Remove unused images
docker image prune -a

# Full cleanup
docker system prune -a --volumes
```

## Networking

All services run in a custom bridge network: `ai-among-us-network`

- **App** can reach Redis at: `redis:6379`
- **Host** can reach App at: `localhost:8080`
- **Host** can reach Redis at: `localhost:6379`

## Volumes

### `redis_data`
- **Purpose**: Persist Redis data across container restarts
- **Location**: Docker managed volume
- **Backup**: 
  ```bash
  docker run --rm -v redis_data:/data -v $(pwd):/backup alpine tar czf /backup/redis-backup.tar.gz -C /data .
  ```
- **Restore**:
  ```bash
  docker run --rm -v redis_data:/data -v $(pwd):/backup alpine tar xzf /backup/redis-backup.tar.gz -C /data
  ```

## Health Checks

### App Health Check
- **Endpoint**: `http://localhost:8080/api/status`
- **Interval**: 30 seconds
- **Timeout**: 10 seconds
- **Retries**: 3
- **Start Period**: 40 seconds

### Redis Health Check
- **Command**: `redis-cli ping`
- **Interval**: 10 seconds
- **Timeout**: 5 seconds
- **Retries**: 5

## Troubleshooting

### App won't start
```bash
# Check logs
docker-compose logs app

# Common issues:
# 1. Redis not ready - wait for health check
# 2. Port already in use - change APP_PORT in .env
# 3. Build failed - check Dockerfile syntax
```

### Can't connect to Redis
```bash
# Test Redis connection
docker-compose exec redis redis-cli ping

# Check Redis logs
docker-compose logs redis

# Verify environment variables
docker-compose exec app env | grep REDIS
```

### Port conflicts
```bash
# Change ports in .env file
APP_PORT=8081
REDIS_PORT=6380

# Restart services
docker-compose down
docker-compose up -d
```

### Clear all data and restart
```bash
docker-compose down -v
docker-compose up -d
```

## Production Deployment

### Using Docker Compose

1. **Set environment variables**:
   ```bash
   export REDIS_PASSWORD=your-secure-password
   export APP_PORT=8080
   ```

2. **Start services**:
   ```bash
   docker-compose up -d
   ```

3. **Monitor**:
   ```bash
   docker-compose logs -f
   ```

### Using Kubernetes (Future)

See `k8s/` directory for Kubernetes manifests (coming soon).

### Using Docker Swarm

```bash
# Initialize swarm
docker swarm init

# Deploy stack
docker stack deploy -c docker-compose.yml ai-among-us

# Check services
docker service ls

# Scale app service
docker service scale ai-among-us_app=3
```

## Security Best Practices

1. **Set Redis Password**:
   ```bash
   REDIS_PASSWORD=your-strong-password-here
   ```

2. **Use HTTPS** (add reverse proxy like Nginx):
   ```yaml
   services:
     nginx:
       image: nginx:alpine
       ports:
         - "443:443"
       volumes:
         - ./nginx.conf:/etc/nginx/nginx.conf
         - ./ssl:/etc/nginx/ssl
   ```

3. **Limit exposed ports** (remove Redis port in production):
   ```yaml
   redis:
     # ports:
     #   - "6379:6379"  # Comment out in production
   ```

4. **Use secrets** (Docker Swarm/Kubernetes):
   ```bash
   echo "mypassword" | docker secret create redis_password -
   ```

## Performance Tuning

### Redis Configuration

```yaml
redis:
  command: >
    redis-server
    --maxmemory 256mb
    --maxmemory-policy allkeys-lru
    --appendonly yes
```

### App Scaling

```bash
# Scale to 3 instances (requires load balancer)
docker-compose up -d --scale app=3
```

## Monitoring

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f app

# Last 100 lines
docker-compose logs --tail=100 app
```

### Resource Usage
```bash
# Real-time stats
docker stats

# Specific container
docker stats ai-among-us-app
```

### Health Status
```bash
# Check health
docker-compose ps

# Inspect health
docker inspect --format='{{.State.Health.Status}}' ai-among-us-app
```

## CI/CD Integration

The project includes GitHub Actions workflow that:
1. Builds Docker image
2. Pushes to GitHub Container Registry
3. Tags with version and branch name

See `.github/workflows/build-and-publish.yml` for details.

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Redis Docker Hub](https://hub.docker.com/_/redis)
- [Go Fiber Documentation](https://docs.gofiber.io/)

## Support

For issues or questions:
1. Check logs: `docker-compose logs -f`
2. Verify configuration: `docker-compose config`
3. Test connectivity: `docker-compose exec app wget -O- http://localhost:8080/api/status`
4. Check Redis: `docker-compose exec redis redis-cli ping`
