# CI/CD Platform Comparison

## Quick Answer

**Your code is on GitHub** → Use **GitHub Actions** ✅

**Your code is on GitLab** → Use **GitLab CI/CD** ✅

---

## Platform Detection

### How to Know Which Platform You're Using

**GitHub**:
- URL: `https://github.com/{username}/{repo}`
- Logo: Octocat 🐙
- File: `.github/workflows/*.yml`

**GitLab**:
- URL: `https://gitlab.com/{username}/{repo}`
- Logo: Fox/Tanuki 🦊
- File: `.gitlab-ci.yml`

---

## File Locations

### GitHub Actions
```
.github/
└── workflows/
    ├── build.yml
    ├── docker-publish.yml
    └── deploy.yml
```

### GitLab CI/CD
```
.gitlab-ci.yml  (root of repository)
```

---

## Where to View Pipelines

### GitHub Actions
```
https://github.com/{org}/{repo}/actions
```

**Navigation**: Repository → **Actions** tab

### GitLab CI/CD
```
https://gitlab.com/{org}/{repo}/-/pipelines
```

**Navigation**: Repository → CI/CD → **Pipelines**

---

## This Project

### Current Setup

✅ **GitHub Actions** (`.github/workflows/`)
- `build.yml` - Build and test
- `docker-publish.yml` - Build and publish Docker image

❌ **GitLab CI/CD** (`.gitlab-ci.yml`)
- Included for reference if you migrate to GitLab
- Not used if code is on GitHub

### What to Use

**If your code is on GitHub** (most likely):
1. Use `.github/workflows/` files
2. View pipelines at: `https://github.com/{org}/{repo}/actions`
3. Images published to: `ghcr.io/{org}/{repo}`

**If you move to GitLab**:
1. Use `.gitlab-ci.yml` file
2. View pipelines at: `https://gitlab.com/{org}/{repo}/-/pipelines`
3. Images published to: `registry.gitlab.com/{org}/{repo}`

---

## Feature Comparison

| Feature | GitHub Actions | GitLab CI/CD |
|---------|---------------|--------------|
| **Config File** | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| **Multiple Workflows** | ✅ Yes (multiple files) | ❌ No (single file) |
| **Free Minutes** | 2,000/month | 400/month |
| **Storage** | 500MB free | 10GB free |
| **Concurrent Jobs** | 20 | 5 |
| **Matrix Builds** | ✅ Yes | ✅ Yes |
| **Caching** | ✅ Yes | ✅ Yes |
| **Artifacts** | ✅ Yes | ✅ Yes |
| **Container Registry** | ghcr.io (free) | registry.gitlab.com (free) |
| **Self-Hosted Runners** | ✅ Yes | ✅ Yes |
| **Marketplace** | ✅ 20,000+ actions | ❌ Limited |
| **Secrets Management** | ✅ Yes | ✅ Yes |
| **Environment Protection** | ✅ Yes | ✅ Yes |

---

## Syntax Comparison

### Trigger on Push

**GitHub Actions**:
```yaml
on:
  push:
    branches: [ main ]
```

**GitLab CI/CD**:
```yaml
only:
  - main
```

### Build Job

**GitHub Actions**:
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: go build
```

**GitLab CI/CD**:
```yaml
build:
  stage: build
  image: golang:1.21
  script:
    - go build
```

### Docker Build

**GitHub Actions**:
```yaml
- uses: docker/build-push-action@v5
  with:
    push: true
    tags: ghcr.io/${{ github.repository }}:latest
```

**GitLab CI/CD**:
```yaml
script:
  - docker build -t $CI_REGISTRY_IMAGE:latest .
  - docker push $CI_REGISTRY_IMAGE:latest
```

---

## Migration Guide

### From GitLab to GitHub

1. **Copy code to GitHub**:
   ```bash
   git remote add github https://github.com/{org}/{repo}.git
   git push github main
   ```

2. **Use GitHub Actions**:
   - Files already in `.github/workflows/`
   - No additional setup needed

3. **Update documentation**:
   - Change URLs from gitlab.com to github.com
   - Update badge URLs

### From GitHub to GitLab

1. **Copy code to GitLab**:
   ```bash
   git remote add gitlab https://gitlab.com/{org}/{repo}.git
   git push gitlab main
   ```

2. **Use GitLab CI/CD**:
   - File already exists: `.gitlab-ci.yml`
   - Add CI/CD variables (see `CICD_SETUP.md`)

3. **Update documentation**:
   - Change URLs from github.com to gitlab.com
   - Update badge URLs

---

## Which Should You Choose?

### Choose GitHub Actions if:
- ✅ Your code is already on GitHub
- ✅ You want more free CI/CD minutes (2,000 vs 400)
- ✅ You want access to GitHub Marketplace actions
- ✅ You prefer multiple workflow files
- ✅ You're building open source projects

### Choose GitLab CI/CD if:
- ✅ Your code is already on GitLab
- ✅ You want built-in DevOps features (issues, boards, etc.)
- ✅ You prefer single configuration file
- ✅ You want more free storage (10GB vs 500MB)
- ✅ You need advanced CI/CD features (parent-child pipelines, etc.)

---

## Cost Comparison

### Free Tier

| Feature | GitHub | GitLab |
|---------|--------|--------|
| **CI/CD Minutes** | 2,000/month | 400/month |
| **Storage** | 500MB | 10GB |
| **Private Repos** | Unlimited | Unlimited |
| **Collaborators** | Unlimited | 5 per private repo |
| **Container Registry** | Free | Free |

### Paid Plans

| Plan | GitHub | GitLab |
|------|--------|--------|
| **Team** | $4/user/month | $19/user/month |
| **Enterprise** | $21/user/month | $99/user/month |

---

## Current Project Status

### ✅ What's Configured

**GitHub Actions**:
- ✅ Build workflow (`.github/workflows/build.yml`)
- ✅ Docker publish workflow (`.github/workflows/docker-publish.yml`)
- ✅ Ready to use immediately
- ✅ No setup required

**GitLab CI/CD**:
- ✅ Configuration file (`.gitlab-ci.yml`)
- ⚠️ Requires setup (see `CICD_SETUP.md`)
- ⚠️ Only use if code is on GitLab

### 📍 Where to Go

**If code is on GitHub**:
```
https://github.com/{org}/{repo}/actions
```

**If code is on GitLab**:
```
https://gitlab.com/{org}/{repo}/-/pipelines
```

---

## Quick Start

### For GitHub (Recommended if on GitHub)

```bash
# 1. Push code
git push origin main

# 2. View pipelines
# Go to: https://github.com/{org}/{repo}/actions

# 3. Done! No setup needed.
```

### For GitLab (If you migrate)

```bash
# 1. Create GitHub token
# Go to: https://github.com/settings/tokens

# 2. Add to GitLab variables
# Go to: Settings → CI/CD → Variables
# Add: GITHUB_USERNAME and GITHUB_TOKEN

# 3. Push code
git push origin main

# 4. View pipelines
# Go to: https://gitlab.com/{org}/{repo}/-/pipelines
```

---

## Troubleshooting

### "I don't see any pipelines"

**Check**:
1. Which platform is your code on? (GitHub or GitLab)
2. Are you looking at the correct URL?
3. Are workflow files in the correct location?

**GitHub**: `.github/workflows/*.yml`
**GitLab**: `.gitlab-ci.yml`

### "Which file should I use?"

**If on GitHub**: Use `.github/workflows/` files
**If on GitLab**: Use `.gitlab-ci.yml`

### "Can I use both?"

Yes! But typically you only need one:
- Code on GitHub → Use GitHub Actions
- Code on GitLab → Use GitLab CI/CD

---

## Recommendations

### For This Project

Since you mentioned **GitHub organization page**:

1. ✅ **Use GitHub Actions** (already configured)
2. ✅ View at: `https://github.com/{org}/ai-among-us/actions`
3. ✅ No additional setup needed
4. ✅ Images at: `ghcr.io/{org}/ai-among-us`

### Keep GitLab CI/CD File?

✅ **Yes, keep it** for:
- Future migration option
- Reference for GitLab users
- Documentation purposes

❌ **It won't run** on GitHub (different platforms)

---

## Summary

| Question | Answer |
|----------|--------|
| **Code on GitHub?** | Use GitHub Actions |
| **Code on GitLab?** | Use GitLab CI/CD |
| **Where to view?** | Actions tab (GitHub) or Pipelines (GitLab) |
| **Setup required?** | No (GitHub), Yes (GitLab) |
| **Which is better?** | Use whichever platform hosts your code |

---

**Quick Check**:

```bash
# What's your repository URL?
git remote -v

# If it shows github.com → Use GitHub Actions
# If it shows gitlab.com → Use GitLab CI/CD
```

---

**Last Updated**: January 30, 2026
