# af-parent

Parent Project for Aurora Forge Interactive

A parent POM for Aurora Forge Interactive projects, providing standardized dependency management, plugin configuration, and build settings for Spring Boot applications.

## 🚀 Features

- Spring Boot 3.5.4 parent configuration
- Java 25 support
- Standardized dependency versions for:
  - Spring Boot & Spring Security
  - PostgreSQL
  - MapStruct
  - Lombok
  - JWT
  - OpenAPI/Swagger
  - Logstash & Loki logging
  - Micrometer tracing
- Automated CI/CD with GitHub Actions
- **Auto-versioning** for releases (or manual override)
- GitHub Packages integration

## 📦 Automated Deployment

This project includes fully automated CI/CD workflows:

- **🔄 SNAPSHOT Deployment**: Automatically deploys when pushing to `develop` branch
- **🎉 Release Deployment**: Automatically deploys when publishing a GitHub Release
- **✨ Auto-Versioning**: System auto-generates next version, or you can specify manually

See [CI_CD_GUIDE.md](CI_CD_GUIDE.md) for complete automation documentation.

## 📚 Documentation

- **[CI_CD_GUIDE.md](CI_CD_GUIDE.md)** - Complete CI/CD automation guide
- **[AUTO_VERSIONING.md](AUTO_VERSIONING.md)** - Auto-versioning feature guide ⭐ NEW
- **[GITHUB_PACKAGES_SETUP.md](GITHUB_PACKAGES_SETUP.md)** - GitHub Packages configuration
- **[DEPLOY.md](DEPLOY.md)** - Quick manual deployment commands

## 🔧 Usage in Other Projects

To use this parent POM in your projects:

```xml
<parent>
    <groupId>com.af</groupId>
    <artifactId>af-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</parent>
```

Add the repository configuration:

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/Aurora-Forge-Interactive/af-parent</url>
    </repository>
</repositories>
```

## 🛠️ Manual Deployment

For manual deployment (see [DEPLOY.md](DEPLOY.md) for details):

```bash
mvn clean deploy --settings .github-settings.xml
```

## 📋 Prerequisites

- Java 25
- Maven 3.9+
- GitHub Personal Access Token (for manual deployment)

## 🤝 Contributing

1. Create a feature branch from `develop`
2. Make your changes
3. Push to `develop` branch
4. SNAPSHOT version deploys automatically

## 📄 License

See [LICENSE](LICENSE) file for details.

## 🔗 Links

- [GitHub Packages](https://github.com/Aurora-Forge-Interactive/af-parent/packages)
- [GitHub Repository](https://github.com/Aurora-Forge-Interactive/af-parent)

