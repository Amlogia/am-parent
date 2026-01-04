# GitHub Packages Setup Guide

This guide explains how to configure and deploy the af-parent project to GitHub Packages.

## Prerequisites

1. A GitHub account with access to the `Aurora-Forge-Interactive/af-parent` repository
2. A GitHub Personal Access Token (PAT) with `write:packages` and `read:packages` permissions
3. Maven installed on your system

## Step 1: Create a GitHub Personal Access Token

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Give it a descriptive name (e.g., "Maven GitHub Packages")
4. Select the following scopes:
   - `write:packages` (to upload packages)
   - `read:packages` (to download packages)
   - `repo` (if working with private repositories)
5. Click "Generate token"
6. **Important**: Copy the token immediately - you won't be able to see it again!

## Step 2: Configure Environment Variables

### On Windows (PowerShell):
```powershell
# Set environment variables for current session
$env:GITHUB_USERNAME = "your-github-username"
$env:GITHUB_TOKEN = "your-github-personal-access-token"

# To make them permanent (User level):
[System.Environment]::SetEnvironmentVariable('GITHUB_USERNAME', 'your-github-username', 'User')
[System.Environment]::SetEnvironmentVariable('GITHUB_TOKEN', 'your-github-personal-access-token', 'User')
```

### On Windows (Command Prompt):
```cmd
setx GITHUB_USERNAME "your-github-username"
setx GITHUB_TOKEN "your-github-personal-access-token"
```

### On Linux/Mac:
Add to your `~/.bashrc` or `~/.zshrc`:
```bash
export GITHUB_USERNAME="your-github-username"
export GITHUB_TOKEN="your-github-personal-access-token"
```

Then reload:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

## Step 3: Configure Maven Settings

You have two options:

### Option A: Use the provided settings file (Recommended)
Copy the `.github-settings.xml` to your Maven settings location or use it directly:

```powershell
mvn clean deploy --settings .github-settings.xml
```

### Option B: Update your global Maven settings
Edit your `~/.m2/settings.xml` (or `%USERPROFILE%\.m2\settings.xml` on Windows) and add:

```xml
<settings>
    <servers>
        <server>
            <id>github</id>
            <username>${env.GITHUB_USERNAME}</username>
            <password>${env.GITHUB_TOKEN}</password>
        </server>
    </servers>
</settings>
```

**Note**: The `<id>` must match the `<id>` in the `<distributionManagement>` section of your pom.xml (which is `github`).

## Step 4: Deploy to GitHub Packages

### Deploy the package:
```powershell
# If using the provided settings file:
mvn clean deploy --settings .github-settings.xml

# If using global settings:
mvn clean deploy
```

### Deploy a specific version:
```powershell
mvn versions:set -DnewVersion=1.0.0
mvn clean deploy --settings .github-settings.xml
```

## Step 5: Use the Package in Other Projects

To use this parent POM in other projects, they need to:

1. Configure the same GitHub Packages authentication (Steps 2-3)
2. Add the parent reference in their `pom.xml`:

```xml
<parent>
    <groupId>com.af</groupId>
    <artifactId>af-parent</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</parent>
```

3. Add the repository to their `pom.xml` (if not already configured):

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/Aurora-Forge-Interactive/af-parent</url>
    </repository>
</repositories>
```

## GitHub Actions CI/CD (Automated)

✅ **CI/CD workflows are already configured!**

This project includes automated deployment workflows:

1. **Deploy SNAPSHOT** (`.github/workflows/deploy-develop.yml`)
   - Triggers on push to `develop` branch
   - Automatically deploys SNAPSHOT versions to GitHub Packages
   
2. **Release** (`.github/workflows/release.yml`)
   - Triggers when a GitHub Release is published
   - Automatically deploys release versions
   - Updates version numbers
   - Creates next SNAPSHOT version

**No additional configuration needed!** The workflows use GitHub's built-in `GITHUB_TOKEN` for authentication.

### Quick Start:

**For SNAPSHOT deployments:**
```bash
git checkout develop
git add .
git commit -m "Your changes"
git push origin develop
```

**For releases:**
1. Go to GitHub → Releases → "Create a new release"
2. Create a tag (e.g., `v1.0.0`)
3. Publish the release

**For complete documentation, see: [CI_CD_GUIDE.md](CI_CD_GUIDE.md)**

## Troubleshooting

### Error: 401 Unauthorized
- Verify your GitHub username and token are correct
- Ensure your token has `write:packages` permission
- Check that the repository name in the URL matches your actual repository

### Error: 403 Forbidden
- Ensure you have write access to the repository
- Verify the package name doesn't conflict with an existing package you don't own

### Error: Cannot find settings
- Make sure you're using the correct path to `.github-settings.xml`
- Or ensure your global `~/.m2/settings.xml` is properly configured

### Environment variables not found
- Restart your terminal/IDE after setting environment variables
- Verify variables are set: `echo $env:GITHUB_USERNAME` (PowerShell) or `echo %GITHUB_USERNAME%` (CMD)

## Current Configuration

- **Group ID**: `com.af`
- **Artifact ID**: `af-parent`
- **Version**: `0.1.0-SNAPSHOT`
- **Repository URL**: `https://maven.pkg.github.com/Aurora-Forge-Interactive/af-parent`
- **Server ID**: `github` (must match in settings.xml)

## Security Best Practices

1. **Never commit your GitHub token to version control**
2. Use environment variables or secure credential storage
3. Rotate your tokens periodically
4. Use minimal required permissions for tokens
5. Consider using GitHub Actions secrets for CI/CD deployments

## Next Steps

1. Set up your GitHub Personal Access Token
2. Configure environment variables
3. Run `mvn clean deploy --settings .github-settings.xml`
4. Verify the package appears in your GitHub repository under "Packages"

For more information, visit:
- [GitHub Packages Documentation](https://docs.github.com/en/packages)
- [Maven Deploy Plugin](https://maven.apache.org/plugins/maven-deploy-plugin/)

