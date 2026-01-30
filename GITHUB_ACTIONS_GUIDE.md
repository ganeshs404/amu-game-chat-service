# GitHub Actions CI/CD Guide

## 🎯 What This Does

Every time you push code to GitHub:
1. ✅ Builds your Go application
2. ✅ Creates Docker image
3. ✅ Publishes to GitHub Container Registry
4. ✅ Image available at: `ghcr.io/amu/chat-service:latest`

**No setup required!** Just push and it works.

---

## 🚀 Quick Start

### Step 1: Push Your Code

```bash
git add .
git commit -m "ci: add GitHub Actions"
git push origin main
```

### Step 2: Watch the Build

1. Go to: `https://github.com/AI-People-UK/amu-game-chat-service`
2. Click **"Actions"** tab
3. See your build running! ⏳

### Step 3: Wait for Success ✅

Build takes ~5 minutes. You'll see:
- ✅ Build and Test (2 min)
- ✅ Docker Build and Push (3 min)


---

## � Your Docker Image

### Image Name

```
ghcr.io/amu/chat-service:latest
```

**Breakdown**:
- `ghcr.io` = GitHub Container Registry
- `amu` = Short organization name
- `chat-service` = Application name
- `latest` = Tag (most recent build from main branch)

### All Available Tags

After pushing to `main` branch:
```
ghcr.io/amu/chat-service:latest          # Latest from main
ghcr.io/amu/chat-service:main            # Latest from main
ghcr.io/amu/chat-service:main-abc1234    # Specific commit
```

After pushing to `develop` branch:
```
ghcr.io/amu/chat-service:develop         # Latest from develop
ghcr.io/amu/chat-service:develop-xyz789  # Specific commit
```

After creating a version tag (e.g., `v1.0.0`):
```
ghcr.io/amu/chat-service:v1.0.0          # Version 1.0.0
ghcr.io/amu/chat-service:1.0             # Major.minor
ghcr.io/amu/chat-service:1               # Major only
```

---

## 🐳 Pull and Run Your Image

### Option 1: Pull Latest (Public Image)

```bash
# Pull the image
docker pull ghcr.io/amu/chat-service:latest

# Run the container
docker run -d \
  --name ai-among-us \
  -p 8080:8080 \
  -e REDIS_ADDR=host.docker.internal:6379 \
  ghcr.io/amu/chat-service:latest

# Test it
curl http://localhost:8080
```

### Option 2: Pull Latest (Private Image)

If the image is private, login first:

```bash
# Login to GitHub Container Registry
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin

# Pull the image
docker pull ghcr.io/amu/chat-service:latest

# Run the container
docker run -d \
  --name ai-among-us \
  -p 8080:8080 \
  -e REDIS_ADDR=host.docker.internal:6379 \
  ghcr.io/amu/chat-service:latest
```

### Option 3: Use Docker Compose

Update your `docker-compose.yml`:

```yaml
services:
  app:
    image: ghcr.io/amu/chat-service:latest
    ports:
      - "8080:8080"
    environment:
      - REDIS_ADDR=redis:6379
    depends_on:
      - redis

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

Then run:
```bash
docker-compose up -d
```

### Option 4: Pull Specific Version

```bash
# Pull specific commit
docker pull ghcr.io/amu/chat-service:main-abc1234

# Pull specific version
docker pull ghcr.io/amu/chat-service:v1.0.0

# Pull from develop branch
docker pull ghcr.io/amu/chat-service:develop
```

---

## 🔓 Make Image Public

By default, images are **private** (only organization members can pull).

### To Make Public:

1. Go to: `https://github.com/orgs/AI-People-UK/packages`
2. Click on `amu/chat-service` package
3. Click **"Package settings"** (right sidebar)
4. Scroll to **"Danger Zone"**
5. Click **"Change visibility"**
6. Select **"Public"**
7. Type `amu/chat-service` to confirm
8. Click **"I understand, change package visibility"**

**Now anyone can pull without login!**

```bash
# No login needed for public images
docker pull ghcr.io/amu/chat-service:latest
```

---

## 📍 Where to View Everything

### View Builds (Actions)
```
https://github.com/AI-People-UK/amu-game-chat-service/actions
```

**What you'll see**:
- ✅ Build status (success/failure)
- ⏱️ Build duration
- 📋 Detailed logs
- 🔄 Re-run failed builds

### View Docker Images (Packages)
```
https://github.com/orgs/AI-People-UK/packages
```

**What you'll see**:
- 📦 All published images
- 🏷️ All tags/versions
- 📊 Download statistics
- ⚙️ Package settings

### View Specific Package
```
https://github.com/orgs/AI-People-UK/packages/container/amu%2Fchat-service
```

---

## 🎨 Customize Image Name

Want a different image name? Edit `.github/workflows/build-and-publish.yml`:

```yaml
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: amu/chat-service  # Change this
```

Examples:
```yaml
IMAGE_NAME: amu/chat-service           # Current
IMAGE_NAME: ai-people/game-service     # Alternative 1
IMAGE_NAME: amu/ai-among-us            # Alternative 2
```

---

## 🔄 Common Workflows

### Deploy Latest to Production

```bash
# On your server
docker pull ghcr.io/amu/chat-service:latest
docker-compose up -d
```

### Deploy Specific Version

```bash
# Create and push a tag
git tag v1.0.0
git push origin v1.0.0

# On your server
docker pull ghcr.io/amu/chat-service:v1.0.0
docker run -d -p 8080:8080 ghcr.io/amu/chat-service:v1.0.0
```

### Test Before Deploying

```bash
# Pull the latest image
docker pull ghcr.io/amu/chat-service:latest

# Run locally for testing
docker run -d -p 8080:8080 ghcr.io/amu/chat-service:latest

# Test
curl http://localhost:8080

# If good, deploy to production
```

---

## 📊 Understanding the Workflow


### What Happens on Push

```
You push code
    ↓
GitHub Actions starts
    ↓
Job 1: Build and Test (2 min)
  - Checkout code
  - Setup Go
  - Download dependencies
  - Build application
  - Run tests
    ↓
Job 2: Docker Build and Push (3 min)
  - Build Docker image
  - Tag with multiple tags
  - Push to ghcr.io/amu/chat-service
    ↓
✅ Done! Image available
```

### Workflow File

Location: `.github/workflows/build-and-publish.yml`

**Key parts**:
```yaml
# When to run
on:
  push:
    branches: [main, develop]  # Run on push to these branches
  pull_request:
    branches: [main]            # Run on PRs to main

# Image name
env:
  IMAGE_NAME: amu/chat-service  # Your custom name

# Jobs
jobs:
  build-and-test:    # Job 1: Build Go app
  docker-build-push: # Job 2: Build & push Docker image
```

---

## 🐛 Troubleshooting

### Build Failed

**Check logs**:
1. Go to Actions tab
2. Click on failed workflow
3. Click on failed job
4. Read error message

**Common issues**:
- ❌ Go build error → Check `go.mod` and `go.sum` are committed
- ❌ Docker build error → Check `Dockerfile` syntax
- ❌ Permission denied → Check organization settings (see below)

### Can't Push Image

**Error**: `denied: permission denied`

**Fix**: Enable write permissions
1. Go to: `https://github.com/organizations/AI-People-UK/settings/actions`
2. Workflow permissions → Select **"Read and write permissions"**
3. Save

### Can't Pull Image

**Error**: `denied: requested access to the resource is denied`

**Fix**: Image is private. Either:
1. Make it public (see "Make Image Public" above)
2. Or login first:
   ```bash
   echo $GITHUB_TOKEN | docker login ghcr.io -u $USERNAME --password-stdin
   ```

### Actions Tab Not Visible

**Fix**: Enable Actions
1. Repository Settings → Actions → General
2. Enable "Allow all actions and reusable workflows"
3. Save

---

## ✅ Quick Checklist

After pushing code:

- [ ] Go to `https://github.com/AI-People-UK/amu-game-chat-service/actions`
- [ ] See workflow running (yellow circle 🟡)
- [ ] Wait for green checkmark ✅
- [ ] Go to `https://github.com/orgs/AI-People-UK/packages`
- [ ] See `amu/chat-service` package
- [ ] Pull and test: `docker pull ghcr.io/amu/chat-service:latest`
- [ ] Run: `docker run -d -p 8080:8080 ghcr.io/amu/chat-service:latest`
- [ ] Test: `curl http://localhost:8080`

---

## 📚 Quick Commands Reference

```bash
# View remote URL
git remote -v

# Push code (triggers build)
git push origin main

# Create version tag
git tag v1.0.0
git push origin v1.0.0

# Pull latest image
docker pull ghcr.io/amu/chat-service:latest

# Pull specific version
docker pull ghcr.io/amu/chat-service:v1.0.0

# Run container
docker run -d -p 8080:8080 ghcr.io/amu/chat-service:latest

# View running containers
docker ps

# View logs
docker logs -f <container-id>

# Stop container
docker stop <container-id>

# Remove container
docker rm <container-id>
```

---

## 🎯 Summary

**Your Setup**:
- ✅ Repository: `AI-People-UK/amu-game-chat-service`
- ✅ Image name: `ghcr.io/amu/chat-service`
- ✅ Workflow: `.github/workflows/build-and-publish.yml`
- ✅ Triggers: Push to main/develop, PRs, version tags

**To Use**:
1. Push code → Build runs automatically
2. Wait 5 minutes → Image published
3. Pull image → `docker pull ghcr.io/amu/chat-service:latest`
4. Run → `docker run -d -p 8080:8080 ghcr.io/amu/chat-service:latest`

**Links**:
- Actions: `https://github.com/AI-People-UK/amu-game-chat-service/actions`
- Packages: `https://github.com/orgs/AI-People-UK/packages`

---

**That's it!** Every push automatically builds and publishes your Docker image. 🚀
