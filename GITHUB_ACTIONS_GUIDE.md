# GitHub Actions CI/CD Guide

## 🎯 Overview

Your code is on **GitHub**, so you need **GitHub Actions** (not GitLab CI/CD).

GitHub Actions will:
1. ✅ Build your Go application
2. ✅ Create Docker image
3. ✅ Publish to GitHub Container Registry (GHCR)
4. ✅ Run automatically on every push

---

## 🚀 Quick Start (2 Minutes)

### Step 1: Enable GitHub Actions

GitHub Actions is **automatically enabled** for all repositories. No setup needed!

### Step 2: Push the Workflow Files

```bash
# Add the workflow files
git add .github/workflows/
git commit -m "ci: add GitHub Actions workflows"
git push origin main
```

### Step 3: Watch the Pipeline

1. Go to your GitHub repository
2. Click on **"Actions"** tab at the top
3. You'll see your workflows running!

**That's it!** No tokens or secrets needed for public repos.

---

## 📊 Where to See Your Pipeline

### On GitHub.com

```
https://github.com/{org-name}/{repo-name}/actions
```

**Navigation**:
1. Go to your repository on GitHub
2. Click the **"Actions"** tab (between "Pull requests" and "Projects")
3. You'll see:
   - ✅ All workflow runs
   - ✅ Build status (success/failure)
   - ✅ Logs for each step
   - ✅ Build artifacts

### Example URL Structure

```
Repository: https://github.com/myorg/ai-among-us
Actions:    https://github.com/myorg/ai-among-us/actions
Packages:   https://github.com/orgs/myorg/packages
```

---

## 🔍 Understanding Your Workflows

### Workflow 1: Build and Test (`build.yml`)

**Triggers**: Push to main/develop, Pull Requests

**What it does**:
- ✅ Checks out code
- ✅ Sets up Go 1.21
- ✅ Downloads dependencies
- ✅ Builds the application
- ✅ Runs tests (if available)
- ✅ Uploads binary as artifact

**Duration**: ~2-3 minutes

### Workflow 2: Docker Build and Publish (`docker-publish.yml`)

**Triggers**: Push to main/develop, Tags

**What it does**:
- ✅ Builds Docker image
- ✅ Publishes to GitHub Container Registry
- ✅ Tags with branch name, commit SHA, and latest
- ✅ Uses build cache for faster builds

**Duration**: ~3-5 minutes

---

## 📦 Accessing Your Docker Images

### View Published Images

**For Organization**:
```
https://github.com/orgs/{org-name}/packages
```

**For Personal Account**:
```
https://github.com/{username}?tab=packages
```

### Pull Your Image

```bash
# For public images (no login needed)
docker pull ghcr.io/{org-name}/ai-among-us:latest

# For private images (login required)
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin
docker pull ghcr.io/{org-name}/ai-among-us:latest
```

### Image Tags

Your images will be tagged as:
```
ghcr.io/{org-name}/ai-among-us:latest          # Latest from main branch
ghcr.io/{org-name}/ai-among-us:main            # Latest from main branch
ghcr.io/{org-name}/ai-among-us:develop         # Latest from develop branch
ghcr.io/{org-name}/ai-among-us:main-abc1234    # Specific commit on main
ghcr.io/{org-name}/ai-among-us:pr-123          # Pull request #123
```

---

## 🔐 Permissions (Important!)

### For Public Repositories

**No setup needed!** GitHub Actions automatically has permission to:
- ✅ Read your code
- ✅ Build Docker images
- ✅ Publish to GHCR

The `GITHUB_TOKEN` is automatically provided.

### For Private Repositories

Same as public - no additional setup needed!

### For Organization Repositories

If you get permission errors:

1. Go to Organization Settings
2. Actions → General
3. Workflow permissions → Select "Read and write permissions"
4. Save

**Path**: `https://github.com/organizations/{org-name}/settings/actions`

---

## 🎨 Making Your Image Public

By default, images are **private** (only org members can pull).

### To Make Public:

1. Go to: `https://github.com/orgs/{org-name}/packages`
2. Click on `ai-among-us` package
3. Click "Package settings" (right side)
4. Scroll to "Danger Zone"
5. Click "Change visibility"
6. Select "Public"
7. Type the package name to confirm
8. Click "I understand, change package visibility"

Now anyone can pull without authentication!

---

## 📈 Monitoring Your Workflows

### Check Status

**In Repository**:
- Green checkmark ✅ = Success
- Red X ❌ = Failed
- Yellow circle 🟡 = Running

**In Actions Tab**:
- See all runs
- Filter by workflow, branch, status
- View detailed logs
- Download artifacts

### Status Badge

Add to your `README.md`:

```markdown
![Build Status](https://github.com/{org-name}/{repo-name}/actions/workflows/docker-publish.yml/badge.svg)
```

Example:
```markdown
![Build Status](https://github.com/myorg/ai-among-us/actions/workflows/docker-publish.yml/badge.svg)
```

---

## 🐛 Troubleshooting

### "Actions" Tab Not Visible

**Solution**: Actions might be disabled for your repository.

1. Go to repository Settings
2. Actions → General
3. Enable "Allow all actions and reusable workflows"
4. Save

### Workflow Not Running

**Check**:
1. Workflow file is in `.github/workflows/` directory
2. File has `.yml` or `.yaml` extension
3. YAML syntax is valid
4. Branch matches trigger conditions

**Trigger manually**:
1. Go to Actions tab
2. Select workflow
3. Click "Run workflow"
4. Select branch
5. Click "Run workflow"

### Build Fails: "Cannot find go.mod"

**Solution**: Ensure `go.mod` and `go.sum` are committed:

```bash
git add go.mod go.sum
git commit -m "Add Go modules"
git push
```

### Docker Push Fails: "denied: permission_denied"

**Solution**: Check organization workflow permissions:

1. Organization Settings → Actions → General
2. Workflow permissions → "Read and write permissions"
3. Save

### Can't Pull Image: "denied: requested access to the resource is denied"

**Solution**: Image is private. Either:
1. Make image public (see above)
2. Or authenticate:
   ```bash
   echo $GITHUB_TOKEN | docker login ghcr.io -u $USERNAME --password-stdin
   ```

---

## 🔄 Workflow Triggers Explained

### On Push to Main/Develop

```yaml
on:
  push:
    branches: [ main, develop ]
```

**When**: Every time you push to main or develop branch
**Result**: Builds and publishes Docker image

### On Pull Request

```yaml
on:
  pull_request:
    branches: [ main ]
```

**When**: When PR is opened/updated targeting main
**Result**: Builds and tests (doesn't publish)

### On Tag

```yaml
on:
  push:
    tags:
      - 'v*'
```

**When**: When you push a version tag (e.g., `v1.0.0`)
**Result**: Builds and publishes with version tag

**Create a tag**:
```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## 🎯 Common Workflows

### Deploy on Every Push to Main

```bash
# Make changes
git add .
git commit -m "feat: add new feature"
git push origin main

# GitHub Actions automatically:
# 1. Builds Docker image
# 2. Publishes to ghcr.io/{org}/ai-among-us:latest
# 3. Tags with commit SHA
```

### Create a Release

```bash
# Tag a release
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# GitHub Actions automatically:
# 1. Builds Docker image
# 2. Publishes to ghcr.io/{org}/ai-among-us:v1.0.0
# 3. Also tags as :1.0 and :1
```

### Test Pull Request

```bash
# Create feature branch
git checkout -b feature/new-feature
git push origin feature/new-feature

# Create PR on GitHub
# GitHub Actions automatically:
# 1. Builds the code
# 2. Runs tests
# 3. Shows status on PR
```

---

## 📝 Customization

### Change Image Name

Edit `.github/workflows/docker-publish.yml`:

```yaml
env:
  IMAGE_NAME: ${{ github.repository_owner }}/custom-name
```

### Add Tests

Edit `.github/workflows/build.yml`:

```yaml
- name: Run tests
  run: go test -v ./...
```

### Add Linting

Add to `.github/workflows/build.yml`:

```yaml
- name: Run golangci-lint
  uses: golangci/golangci-lint-action@v4
  with:
    version: latest
```

### Deploy to Production

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to server
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            docker pull ghcr.io/${{ github.repository }}:latest
            docker-compose up -d
```

---

## 🆚 GitHub Actions vs GitLab CI/CD

| Feature | GitHub Actions | GitLab CI/CD |
|---------|---------------|--------------|
| **Config File** | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| **Where to View** | Actions tab | CI/CD → Pipelines |
| **Free Minutes** | 2,000/month | 400/month |
| **Registry** | ghcr.io | registry.gitlab.com |
| **Token** | `GITHUB_TOKEN` (auto) | Manual setup |

**You're using GitHub**, so use **GitHub Actions** (not GitLab CI/CD).

---

## 📚 Quick Reference

### View Workflows
```
https://github.com/{org}/{repo}/actions
```

### View Packages
```
https://github.com/orgs/{org}/packages
```

### Pull Image
```bash
docker pull ghcr.io/{org}/{repo}:latest
```

### Trigger Workflow Manually
```
Actions tab → Select workflow → Run workflow
```

### View Logs
```
Actions tab → Click on workflow run → Click on job
```

---

## ✅ Checklist

After pushing your code:

- [ ] Go to GitHub repository
- [ ] Click "Actions" tab
- [ ] See workflows running
- [ ] Wait for green checkmark ✅
- [ ] Go to "Packages" (in org or profile)
- [ ] See `ai-among-us` package
- [ ] Pull and test the image

---

## 🆘 Still Need Help?

### Check These:

1. **Actions Tab**: `https://github.com/{org}/{repo}/actions`
   - See if workflows are running
   - Check for errors in logs

2. **Workflow Files**: Ensure they're in `.github/workflows/`
   ```bash
   ls -la .github/workflows/
   ```

3. **Permissions**: Organization Settings → Actions → General
   - Enable "Read and write permissions"

4. **Syntax**: Validate YAML syntax
   - Use online YAML validator
   - Check indentation (use spaces, not tabs)

### Common Issues:

| Issue | Solution |
|-------|----------|
| No "Actions" tab | Enable Actions in repository settings |
| Workflow not running | Check file location and YAML syntax |
| Build fails | Check logs in Actions tab |
| Can't push image | Check organization permissions |
| Can't pull image | Make package public or authenticate |

---

## 🎉 Success!

Once your workflow runs successfully:

✅ Your code is built automatically
✅ Docker image is published to GHCR
✅ Image is available at `ghcr.io/{org}/ai-among-us:latest`
✅ You can pull and deploy anywhere

**Next Steps**:
1. Make package public (if desired)
2. Add status badge to README
3. Set up automatic deployment
4. Add tests to workflow

---

**Quick Links**:
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

---

**Last Updated**: January 30, 2026
