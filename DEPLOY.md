# Quick Deploy Commands

## 1. Set Environment Variables (First Time Only)

### PowerShell:
```powershell
$env:GITHUB_USERNAME = "your-github-username"
$env:GITHUB_TOKEN = "your-github-personal-access-token"
```

### Make them permanent:
```powershell
[System.Environment]::SetEnvironmentVariable('GITHUB_USERNAME', 'your-github-username', 'User')
[System.Environment]::SetEnvironmentVariable('GITHUB_TOKEN', 'your-github-personal-access-token', 'User')
```

## 2. Deploy to GitHub Packages

```powershell
mvn clean deploy --settings .github-settings.xml
```

## 3. Set a Release Version (Optional)

```powershell
mvn versions:set -DnewVersion=1.0.0
mvn clean deploy --settings .github-settings.xml
```

---

**Note**: You need a GitHub Personal Access Token with `write:packages` permission.
Get it from: https://github.com/settings/tokens

For full documentation, see: GITHUB_PACKAGES_SETUP.md

