# GitHub Actions Workflows Quick Reference

## Available Workflows

### 1️⃣ Deploy SNAPSHOT
**File**: `.github/workflows/deploy-develop.yml`  
**Trigger**: Push to `develop` branch  
**Purpose**: Deploy SNAPSHOT versions for development

```bash
git checkout develop
git add .
git commit -m "Your changes"
git push origin develop
```

### 2️⃣ Release
**File**: `.github/workflows/release.yml`  
**Trigger**: Publishing a GitHub Release  
**Purpose**: Deploy stable release versions

**Via GitHub UI:**
1. Go to repository → Releases → "Create a new release"
2. Create tag: `v1.0.0` (or `1.0.0`)
3. Add title and description
4. Click "Publish release"

**Via GitHub CLI:**
```bash
gh release create v1.0.0 --title "Release v1.0.0" --notes "Release notes"
```

## Workflow Status

Check workflow status:
- Go to repository → Actions tab
- ✅ Green = Success
- ❌ Red = Failed
- 🟡 Yellow = In progress

## What Each Workflow Does

### Deploy SNAPSHOT Workflow
1. ✓ Checkout code
2. ✓ Setup JDK 25
3. ✓ Verify version is SNAPSHOT
4. ✓ Build project
5. ✓ Deploy to GitHub Packages
6. ✓ Upload artifacts

### Release Workflow
1. ✓ Checkout code
2. ✓ Setup JDK 25
3. ✓ Extract version from tag
4. ✓ Update pom.xml to release version
5. ✓ Build project
6. ✓ Deploy to GitHub Packages
7. ✓ Commit release version to `main`
8. ✓ Create next SNAPSHOT version
9. ✓ Commit SNAPSHOT to `develop`
10. ✓ Upload artifacts

## Version Examples

| Branch/Tag | Version in pom.xml | Deployed As |
|------------|-------------------|-------------|
| `develop` | `0.1.0-SNAPSHOT` | `0.1.0-SNAPSHOT` |
| Release `v1.0.0` | `1.0.0` | `1.0.0` |
| After release (develop) | `1.0.1-SNAPSHOT` | `1.0.1-SNAPSHOT` |

## Common Issues

**"Version must be a SNAPSHOT"**
- Ensure `pom.xml` has `-SNAPSHOT` suffix on develop branch
- Example: `<version>0.1.0-SNAPSHOT</version>`

**Workflow not triggering**
- For develop: Ensure pushing to exact branch name `develop`
- For release: Must publish release (not save as draft)

**Authentication errors**
- Go to Settings → Actions → General
- Set "Workflow permissions" to "Read and write permissions"

## Configuration

Both workflows use:
- **Authentication**: GitHub's built-in `GITHUB_TOKEN` (automatic)
- **Settings file**: `.github-settings.xml`
- **Java version**: 25
- **Distribution**: Temurin (Eclipse Adoptium)

## Monitoring

View logs:
1. Go to Actions tab
2. Click on workflow run
3. Click on job name
4. Expand steps to see details

## Need Help?

📖 **Full Documentation**: See [CI_CD_GUIDE.md](CI_CD_GUIDE.md)  
🚀 **Quick Deploy**: See [DEPLOY.md](DEPLOY.md)  
⚙️ **Setup Guide**: See [GITHUB_PACKAGES_SETUP.md](GITHUB_PACKAGES_SETUP.md)

