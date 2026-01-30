# GitLab CI/CD Setup Guide

This guide explains how to set up the GitLab CI/CD pipeline to automatically build and publish Docker images to GitHub Container Registry.

---

## Overview

The pipeline consists of 2 stages:

1. **Build**: Builds the Docker image and saves it as an artifact
2. **Publish**: Publishes the Docker image to GitHub Container Registry (GHCR)

### Image Tags

The pipeline creates multiple tags for each build:

- `ghcr.io/{username}/ai-among-us:{commit-sha}` - Unique tag for each commit
- `ghcr.io/{username}/ai-among-us:{branch-name}` - Latest build for each branch
- `ghcr.io/{username}/ai-among-us:latest` - Latest build from main/master branch only

---

## Prerequisites

### 1. GitHub Personal Access Token

You need a GitHub Personal Access Token with `write:packages` permission.

**Steps to create:**

1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Give it a descriptive name: `GitLab CI/CD - AI Among Us`
4. Select scopes:
   - ✅ `write:packages` (Upload packages to GitHub Package Registry)
   - ✅ `read:packages` (Download packages from GitHub Package Registry)
5. Click "Generate token"
6. **Copy the token immediately** (you won't see it again!)

### 2. GitLab CI/CD Variables

Add these variables to your GitLab project:

**Path**: Project → Settings → CI/CD → Variables

| Variable Name | Value | Protected | Masked | Description |
|--------------|-------|-----------|--------|-------------|
| `GITHUB_USERNAME` | Your GitHub username | ❌ No | ❌ No | GitHub account username |
| `GITHUB_TOKEN` | Your GitHub PAT | ✅ Yes | ✅ Yes | Personal Access Token from step 1 |

**How to add variables:**
1. Go to your GitLab project
2. Settings → CI/CD → Variables → Expand
3. Click "Add variable"
4. Enter key and value
5. Check "Mask variable" for `GITHUB_TOKEN`
6. Check "Protect variable" for `GITHUB_TOKEN` (optional, recommended)
7. Click "Add variable"

---

## Pipeline Configuration

### Stages

#### 1. Build Stage
- Uses `docker:24-dind` image
- Builds Docker image using the Dockerfile
- Tags image with commit SHA and branch name
- Saves image as artifact for next stage
- Runs on all branches and tags

#### 2. Publish Stage
- Loads Docker image from artifact
- Logs in to GitHub Container Registry
- Pushes image with multiple tags
- Pushes `latest` tag only for main/master branch
- Logs out after completion

### Triggers

The pipeline runs automatically on:
- ✅ Push to any branch
- ✅ Push tags
- ✅ Merge requests (optional, can be configured)

---

## Usage

### Automatic Deployment

Once configured, the pipeline runs automatically:

```bash
# Make changes to your code
git add .
git commit -m "feat: add new feature"
git push origin main

# GitLab CI/CD will automatically:
# 1. Build the Docker image
# 2. Publish to ghcr.io/{username}/ai-among-us:latest
# 3. Publish to ghcr.io/{username}/ai-among-us:main
# 4. Publish to ghcr.io/{username}/ai-among-us:{commit-sha}
```

### Pulling the Image

After the pipeline succeeds, you can pull the image:

```bash
# Login to GitHub Container Registry
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin

# Pull latest image
docker pull ghcr.io/{username}/ai-among-us:latest

# Or pull specific version
docker pull ghcr.io/{username}/ai-among-us:abc1234

# Run the container
docker run -d \
  -p 8080:8080 \
  -e REDIS_ADDR=redis:6379 \
  ghcr.io/{username}/ai-among-us:latest
```

### Making the Image Public

By default, GitHub Container Registry images are private. To make it public:

1. Go to GitHub → Your profile → Packages
2. Click on `ai-among-us` package
3. Package settings → Change visibility
4. Select "Public"
5. Confirm

Once public, anyone can pull without authentication:
```bash
docker pull ghcr.io/{username}/ai-among-us:latest
```

---

## Customization

### Change Image Name

Edit `.gitlab-ci.yml`:

```yaml
variables:
  IMAGE_NAME: ${GHCR_REGISTRY}/${GITHUB_USERNAME}/your-custom-name
```

### Add Additional Tags

Edit the `publish` stage in `.gitlab-ci.yml`:

```yaml
script:
  # ... existing commands ...
  
  # Add version tag
  - docker tag ${IMAGE_TAG_COMMIT} ${IMAGE_NAME}:v1.0.0
  - docker push ${IMAGE_NAME}:v1.0.0
```

### Run Only on Specific Branches

Edit `.gitlab-ci.yml`:

```yaml
publish:
  # ... existing config ...
  only:
    - main
    - develop
    - /^release-.*$/  # Regex for release branches
```

### Add Build Arguments

Edit the `build` stage:

```yaml
script:
  - docker build 
      --build-arg GO_VERSION=1.21 
      --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
      -t ${IMAGE_TAG_COMMIT} .
```

---

## Troubleshooting

### Error: "Cannot connect to Docker daemon"

**Solution**: Ensure your GitLab Runner has Docker-in-Docker (dind) enabled.

Add to `.gitlab-ci.yml`:
```yaml
services:
  - docker:24-dind
```

### Error: "unauthorized: authentication required"

**Cause**: GitHub token is invalid or missing permissions.

**Solution**:
1. Verify `GITHUB_TOKEN` variable is set correctly in GitLab
2. Ensure token has `write:packages` scope
3. Check token hasn't expired
4. Regenerate token if needed

### Error: "denied: installation not allowed to Write organization package"

**Cause**: Token doesn't have permission to write to organization packages.

**Solution**:
- Use personal account instead of organization
- Or configure organization to allow package writes
- Or use organization-level token

### Pipeline Stuck on "Pending"

**Cause**: No GitLab Runner available with `docker` tag.

**Solution**:
1. Remove `tags: - docker` from `.gitlab-ci.yml` to use any runner
2. Or configure a GitLab Runner with Docker support

### Build Fails: "go.mod: no such file or directory"

**Cause**: Files not properly copied in Dockerfile.

**Solution**: Ensure all files are committed to Git:
```bash
git add go.mod go.sum
git commit -m "Add Go modules"
git push
```

---

## Pipeline Status Badge

Add a pipeline status badge to your README:

```markdown
[![Pipeline Status](https://gitlab.com/{username}/{project}/badges/{branch}/pipeline.svg)](https://gitlab.com/{username}/{project}/-/commits/{branch})
```

Replace:
- `{username}` with your GitLab username
- `{project}` with your project name
- `{branch}` with your branch name (e.g., `main`)

---

## Security Best Practices

### 1. Protect Sensitive Variables
- ✅ Always mask `GITHUB_TOKEN`
- ✅ Mark as "Protected" to limit to protected branches
- ✅ Never commit tokens to Git

### 2. Use Minimal Permissions
- ✅ Token should only have `write:packages` scope
- ❌ Don't use tokens with `repo` or `admin` scopes

### 3. Rotate Tokens Regularly
- Regenerate tokens every 90 days
- Update GitLab CI/CD variables with new token

### 4. Scan Images for Vulnerabilities
Add to `.gitlab-ci.yml`:
```yaml
scan:
  stage: test
  image: aquasec/trivy:latest
  script:
    - trivy image ${IMAGE_TAG_COMMIT}
  allow_failure: true
```

---

## Advanced Configuration

### Multi-Architecture Builds

Build for multiple platforms (amd64, arm64):

```yaml
build:
  script:
    - docker buildx create --use
    - docker buildx build 
        --platform linux/amd64,linux/arm64 
        --push 
        -t ${IMAGE_TAG_COMMIT} .
```

### Build Cache

Speed up builds with Docker layer caching:

```yaml
build:
  script:
    - docker pull ${IMAGE_TAG_LATEST} || true
    - docker build 
        --cache-from ${IMAGE_TAG_LATEST} 
        -t ${IMAGE_TAG_COMMIT} .
```

### Notifications

Send Slack notifications on success/failure:

```yaml
notify:
  stage: .post
  script:
    - 'curl -X POST -H "Content-type: application/json" 
        --data "{\"text\":\"Pipeline ${CI_PIPELINE_STATUS}\"}" 
        ${SLACK_WEBHOOK_URL}'
  when: always
```

---

## Example: Complete Workflow

### 1. Initial Setup
```bash
# Clone repository
git clone https://gitlab.com/username/ai-among-us.git
cd ai-among-us

# Verify Dockerfile exists
ls -la Dockerfile

# Commit CI/CD configuration
git add .gitlab-ci.yml
git commit -m "ci: add GitLab CI/CD pipeline"
git push origin main
```

### 2. Configure GitLab
1. Go to GitLab project → Settings → CI/CD → Variables
2. Add `GITHUB_USERNAME` and `GITHUB_TOKEN`
3. Save variables

### 3. Trigger Pipeline
```bash
# Make a change
echo "# Update" >> README.md
git add README.md
git commit -m "docs: update README"
git push origin main

# Watch pipeline
# Go to GitLab → CI/CD → Pipelines
```

### 4. Verify Image
```bash
# Login to GHCR
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin

# Pull image
docker pull ghcr.io/$GITHUB_USERNAME/ai-among-us:latest

# Run container
docker run -d -p 8080:8080 ghcr.io/$GITHUB_USERNAME/ai-among-us:latest

# Test
curl http://localhost:8080
```

---

## Monitoring

### View Pipeline Logs

1. Go to GitLab → CI/CD → Pipelines
2. Click on pipeline number
3. Click on job name (build/publish)
4. View logs in real-time

### Check Image on GitHub

1. Go to GitHub → Your profile → Packages
2. Click on `ai-among-us`
3. View versions, tags, and download statistics

---

## Cost Considerations

### GitLab CI/CD
- Free tier: 400 CI/CD minutes per month
- Shared runners: Free for public projects
- Self-hosted runners: Free, unlimited

### GitHub Container Registry
- Free for public images
- Free tier: 500MB storage for private images
- Bandwidth: Free for public images

---

## Next Steps

### Add Testing Stage
```yaml
test:
  stage: test
  image: golang:1.21-alpine
  script:
    - go test -v ./...
  before_script:
    - apk add --no-cache git
```

### Add Linting
```yaml
lint:
  stage: test
  image: golangci/golangci-lint:latest
  script:
    - golangci-lint run
```

### Deploy to Production
```yaml
deploy:
  stage: deploy
  script:
    - kubectl set image deployment/ai-among-us 
        app=${IMAGE_TAG_COMMIT}
  only:
    - main
  when: manual
```

---

## Support

For issues:
1. Check GitLab pipeline logs
2. Verify GitHub token permissions
3. Review this documentation
4. Check GitLab Runner status

---

**Last Updated**: January 30, 2026
**Pipeline Version**: 1.0.0
