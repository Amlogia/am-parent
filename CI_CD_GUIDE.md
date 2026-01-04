# CI/CD Automation Guide

This guide explains the automated deployment workflows configured for the af-parent project using GitHub Actions.

## Overview

The project has two automated workflows:

1. **Deploy SNAPSHOT** - Automatically deploys SNAPSHOT versions when code is pushed to the `develop` branch
2. **Release** - Automatically deploys release versions when a GitHub Release is published

## Workflows

### 1. Deploy SNAPSHOT (`deploy-develop.yml`)

**Trigger**: Push to `develop` branch

**What it does**:
- Checks out the code
- Sets up JDK 25
- Verifies the version is a SNAPSHOT version
- Builds and deploys to GitHub Packages
- Uploads build artifacts

**Prerequisites**:
- The version in `pom.xml` must end with `-SNAPSHOT` (e.g., `0.1.0-SNAPSHOT`)
- The `develop` branch exists

**Usage**:
```bash
# Simply push to develop branch
git checkout develop
git add .
git commit -m "Your changes"
git push origin develop
```

The workflow will automatically run and deploy the SNAPSHOT version to GitHub Packages.

### 2. Release (`release.yml`)

**Trigger**: Publishing a GitHub Release

**What it does**:
1. Checks out the code
2. Sets up JDK 25
3. Extracts the version from the release tag
4. Updates `pom.xml` with the release version
5. Builds and deploys the release to GitHub Packages
6. Commits the release version to `main` branch
7. Creates the next SNAPSHOT version (increments patch version)
8. Commits the SNAPSHOT version to `develop` branch
9. Uploads release artifacts

**Prerequisites**:
- The repository has both `main` and `develop` branches
- You have permissions to create releases

**Usage**:

#### Option A: Using GitHub Web UI

1. Go to your repository on GitHub
2. Click on "Releases" → "Create a new release"
3. Create a new tag (e.g., `v1.0.0` or `1.0.0`)
4. Fill in the release title and description
5. Click "Publish release"

The workflow will automatically:
- Update pom.xml to version `1.0.0`
- Deploy to GitHub Packages
- Create next SNAPSHOT version `1.0.1-SNAPSHOT`
- Push changes to `main` and `develop` branches

#### Option B: Using GitHub CLI

```bash
# Create and publish a release
gh release create v1.0.0 \
  --title "Release v1.0.0" \
  --notes "Release notes here"
```

#### Option C: Using Git Tags (Manual)

```bash
# Create and push a tag
git tag v1.0.0
git push origin v1.0.0

# Then create a release from the tag in GitHub UI
```

## Workflow Permissions

Both workflows use the built-in `GITHUB_TOKEN` which is automatically provided by GitHub Actions. The workflows have the following permissions:

- **Deploy SNAPSHOT**:
  - `contents: read` - Read repository contents
  - `packages: write` - Write to GitHub Packages

- **Release**:
  - `contents: write` - Write to repository (for version commits)
  - `packages: write` - Write to GitHub Packages

## Version Management

### SNAPSHOT Versions
- Used for development builds
- Format: `X.Y.Z-SNAPSHOT` (e.g., `0.1.0-SNAPSHOT`)
- Automatically deployed from `develop` branch
- Can be overwritten with each deployment

### Release Versions
- Used for stable releases
- Format: `X.Y.Z` (e.g., `1.0.0`)
- Deployed when a GitHub Release is published
- Immutable (cannot be overwritten)

### Auto-Versioning Feature ⭐ NEW

The release workflow now supports **automatic version determination**!

**Automatic Versioning:**
- Use any non-version tag (e.g., `release`, `auto`, `latest`)
- System automatically determines next version from last release
- Version bump type detected from release title/body:
  - **Major bump** (1.5.3 → 2.0.0): Include "major", "[major]", or "BREAKING"
  - **Minor bump** (1.5.3 → 1.6.0): Include "minor", "[minor]", or "feature"
  - **Patch bump** (1.5.3 → 1.5.4): Default if no keywords found

**Manual Override:**
- Use explicit version tag (e.g., `v1.2.3` or `1.2.3`)
- System uses your exact version

**For complete auto-versioning documentation, see: [AUTO_VERSIONING.md](AUTO_VERSIONING.md)**

### Versioning Strategy

The release workflow follows this versioning strategy:

**With Auto-Versioning:**
1. Release is created with tag `release` (or any non-version tag)
2. Workflow auto-generates version (e.g., `1.0.0`)
3. `pom.xml` is updated to `1.0.0` (release version)
4. Release is deployed to GitHub Packages
5. Tag is updated to `v1.0.0`
6. `pom.xml` is updated to `1.0.1-SNAPSHOT` (next development version)

**With Manual Version:**
1. Release is created with tag `v1.0.0` (explicit version)
2. `pom.xml` is updated to `1.0.0` (release version)
3. Release is deployed to GitHub Packages
4. `pom.xml` is updated to `1.0.1-SNAPSHOT` (next development version)

## Monitoring Workflows

### View Workflow Runs
1. Go to your repository on GitHub
2. Click on the "Actions" tab
3. You'll see all workflow runs with their status

### Check Deployment Status
- ✅ Green checkmark = Successful deployment
- ❌ Red X = Failed deployment
- 🟡 Yellow dot = In progress

### View Logs
1. Click on a workflow run
2. Click on the job name (e.g., `deploy-snapshot` or `release`)
3. Expand each step to view detailed logs

## Troubleshooting

### Workflow Not Triggering

**For develop branch deployments**:
- Ensure you're pushing to the `develop` branch (not `dev` or `development`)
- Check that the workflow file exists in `.github/workflows/deploy-develop.yml`

**For releases**:
- Ensure you're creating a Release, not just a tag
- The release must be published (not draft)
- Check that the workflow file exists in `.github/workflows/release.yml`

### Authentication Errors

The workflows use the built-in `GITHUB_TOKEN` which should work automatically. If you encounter authentication issues:

1. Check repository settings → Actions → General
2. Ensure "Workflow permissions" is set to "Read and write permissions"
3. Ensure "Allow GitHub Actions to create and approve pull requests" is enabled (if needed)

### Version Errors

**"Error: Version must be a SNAPSHOT version for develop branch"**:
- The develop branch workflow requires a SNAPSHOT version
- Update your `pom.xml` to use a version ending with `-SNAPSHOT`
- Example: `<version>0.1.0-SNAPSHOT</version>`

**Version conflicts during release**:
- Ensure the release tag matches semantic versioning (e.g., `v1.0.0` or `1.0.0`)
- Don't use suffixes like `-SNAPSHOT` in release tags

### Build Failures

1. Check the workflow logs for specific error messages
2. Common issues:
   - Compilation errors in the code
   - Test failures
   - Missing dependencies
   - Incorrect Java version

### Push Failures After Release

If the workflow fails to push version changes back to `main` or `develop`:
- Check branch protection rules
- Ensure the workflow has write permissions
- You may need to adjust branch protection to allow `github-actions[bot]` to push

## Best Practices

### Branch Strategy

```
main (production)
  └─ Latest stable release version

develop (development)
  └─ SNAPSHOT versions for ongoing development

feature/* (feature branches)
  └─ Merge into develop when complete
```

### Release Process

1. **Development Phase**:
   - Work on `feature/*` branches
   - Merge to `develop` branch
   - SNAPSHOT builds deploy automatically

2. **Release Phase**:
   - Create a GitHub Release with appropriate version tag
   - Workflow automatically handles version updates and deployment

3. **Post-Release**:
   - Continue development on `develop` branch
   - Next SNAPSHOT version is automatically set

### Semantic Versioning

Follow semantic versioning (SemVer):
- `MAJOR.MINOR.PATCH` (e.g., `1.2.3`)
- **MAJOR**: Incompatible API changes
- **MINOR**: Add functionality (backwards-compatible)
- **PATCH**: Bug fixes (backwards-compatible)

Examples:
- `1.0.0` - First stable release
- `1.1.0` - Added new features
- `1.1.1` - Bug fixes
- `2.0.0` - Breaking changes

## Manual Deployment (If Needed)

If you need to deploy manually (not recommended for regular use):

### From Local Machine

```powershell
# Set environment variables
$env:GITHUB_USERNAME = "your-username"
$env:GITHUB_TOKEN = "your-token"

# Deploy
mvn clean deploy --settings .github-settings.xml
```

See `DEPLOY.md` for more details.

## Artifacts

Both workflows upload artifacts that you can download:

### SNAPSHOT Builds
- **Name**: `build-logs`
- **Contains**: JAR files and test reports
- **Retention**: 7 days

### Releases
- **Name**: `release-artifacts`
- **Contains**: JAR files
- **Retention**: 30 days

To download artifacts:
1. Go to the workflow run
2. Scroll to the "Artifacts" section at the bottom
3. Click to download

## Security Notes

1. **Never commit credentials**: The workflows use GitHub's built-in `GITHUB_TOKEN`
2. **Token scope**: The `GITHUB_TOKEN` is scoped to the repository and expires after the workflow
3. **Secrets**: If you need additional secrets, add them in Settings → Secrets and variables → Actions
4. **Branch protection**: Consider enabling branch protection for `main` and `develop`

## Next Steps

1. ✅ Push code to `develop` branch to test SNAPSHOT deployment
2. ✅ Create a release to test the release workflow
3. Configure branch protection rules (optional)
4. Set up status checks (optional)
5. Configure notifications for workflow failures (optional)

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Packages Documentation](https://docs.github.com/en/packages)
- [Maven Deploy Plugin](https://maven.apache.org/plugins/maven-deploy-plugin/)
- [Semantic Versioning](https://semver.org/)

---

For quick deploy commands, see: `DEPLOY.md`
For GitHub Packages setup, see: `GITHUB_PACKAGES_SETUP.md`

