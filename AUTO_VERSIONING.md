# 🔢 Auto-Versioning Guide

## Overview

The release workflow now supports **automatic version determination** based on your last release. You can either let the system auto-generate the version or manually specify it.

## How It Works

### Option 1: Automatic Versioning (Recommended)

When creating a release, use any non-version tag name (e.g., `release`, `auto`, `latest`, or anything):

1. Go to GitHub → Releases → "Create a new release"
2. Tag: Use any name like `release`, `auto`, `latest`, or `my-release`
3. The workflow will:
   - Find your last release version
   - Automatically increment it
   - Apply the new version

### Option 2: Manual Version Override

If you need a specific version, use a version tag:

1. Go to GitHub → Releases → "Create a new release"
2. Tag: `v1.2.3` or `1.2.3` (explicit version)
3. The workflow will use your exact version

## Version Bump Rules

The workflow automatically determines the version bump type by analyzing your release:

### 🔴 Major Version Bump (Breaking Changes)
**From:** `1.5.3` **To:** `2.0.0`

Triggered when release title or body contains:
- The word "major"
- The tag `[major]`
- The word "BREAKING"

**Examples:**
```
Title: "Major Update - v2.0"
Body: "[major] Complete API redesign"
Body: "BREAKING CHANGE: Removed deprecated methods"
```

### 🟡 Minor Version Bump (New Features)
**From:** `1.5.3` **To:** `1.6.0`

Triggered when release title or body contains:
- The word "minor"
- The tag `[minor]`
- The word "feature"

**Examples:**
```
Title: "Minor Release - New Features"
Body: "[minor] Added new authentication module"
Body: "New feature: OAuth2 support"
```

### 🟢 Patch Version Bump (Bug Fixes) - Default
**From:** `1.5.3` **To:** `1.5.4`

This is the **default** if no keywords are detected.

**Examples:**
```
Title: "Bug fixes and improvements"
Body: "Fixed authentication issues"
Body: "Performance improvements"
```

## Usage Examples

### Example 1: Patch Release (Most Common)

```
Tag: "release" or "auto"
Title: "Bug Fix Release"
Body: "- Fixed login bug
       - Updated dependencies
       - Performance improvements"

Result: 1.5.3 → 1.5.4 (patch bump)
```

### Example 2: Minor Release (New Features)

```
Tag: "release" or "auto"
Title: "Feature Release [minor]"
Body: "New Features:
       - OAuth2 authentication
       - User profile management
       - Email notifications"

Result: 1.5.4 → 1.6.0 (minor bump)
```

### Example 3: Major Release (Breaking Changes)

```
Tag: "release" or "auto"
Title: "Major Version Release"
Body: "BREAKING CHANGES:
       - Removed old API endpoints
       - Changed database schema
       - Updated authentication flow"

Result: 1.6.0 → 2.0.0 (major bump)
```

### Example 4: Manual Version Override

```
Tag: "v3.5.0"
Title: "Special Release"
Body: "Skipping to version 3.5.0 for alignment"

Result: Uses exactly 3.5.0 (ignores auto-versioning)
```

## Step-by-Step Instructions

### Automatic Versioning (Recommended)

**Step 1:** Go to your repository on GitHub

**Step 2:** Click **Releases** → **"Draft a new release"**

**Step 3:** Configure the release:
- **Tag:** Enter any non-version name (e.g., `release`, `auto`, `v1`)
- **Title:** Descriptive title (can include version hints)
- **Description:** Release notes (can include `[major]`, `[minor]`, or `BREAKING`)

**Step 4:** Click **"Publish release"**

**Step 5:** The workflow will:
- Detect version type from your description
- Generate the appropriate version
- Create/update the tag with proper version
- Deploy to GitHub Packages

### Manual Version Override

**Step 1-2:** Same as above

**Step 3:** Configure the release:
- **Tag:** `v1.2.3` (explicit version number)
- **Title:** Any title
- **Description:** Any description

**Step 4:** Click **"Publish release"**

**Step 5:** The workflow uses your exact version

## Version Detection Logic

```
┌─────────────────────────────────────────────────────────────┐
│                    VERSION DETECTION FLOW                    │
└─────────────────────────────────────────────────────────────┘

Is tag a version number (vX.Y.Z or X.Y.Z)?
    │
    ├─ YES → Use explicit version
    │         (e.g., v1.2.3 → 1.2.3)
    │
    └─ NO → Auto-generate version
              │
              ├─ Get last release version
              │
              ├─ Check release title/body for keywords:
              │   │
              │   ├─ "major" or "[major]" or "BREAKING"
              │   │   → Major bump (1.5.3 → 2.0.0)
              │   │
              │   ├─ "minor" or "[minor]" or "feature"
              │   │   → Minor bump (1.5.3 → 1.6.0)
              │   │
              │   └─ None found (default)
              │       → Patch bump (1.5.3 → 1.5.4)
              │
              └─ Apply version to pom.xml and deploy
```

## First Release

If no previous releases exist:
- Auto-versioning starts at `1.0.0`
- Or use explicit version tag: `v0.1.0`, `v1.0.0`, etc.

## Version Keyword Reference

| Keyword | Location | Bump Type | Example |
|---------|----------|-----------|---------|
| `major` | Title or Body | Major | `1.5.3 → 2.0.0` |
| `[major]` | Body | Major | `1.5.3 → 2.0.0` |
| `BREAKING` | Title or Body | Major | `1.5.3 → 2.0.0` |
| `minor` | Title or Body | Minor | `1.5.3 → 1.6.0` |
| `[minor]` | Body | Minor | `1.5.3 → 1.6.0` |
| `feature` | Body | Minor | `1.5.3 → 1.6.0` |
| *(none)* | - | Patch (default) | `1.5.3 → 1.5.4` |

## Best Practices

### ✅ DO:
- Use descriptive release titles
- Include release notes in the body
- Use keywords (`[major]`, `[minor]`) for clarity
- Let auto-versioning handle regular releases
- Use manual versioning only when necessary

### ❌ DON'T:
- Use version numbers as tags for auto-versioning (it will override)
- Mix versioning strategies inconsistently
- Skip releases (version gaps are fine, but track them)

## Examples in Practice

### Scenario 1: Regular Development Cycle

```
Release 1: (Current: none)
  Tag: auto
  Title: "Initial Release"
  Result: 1.0.0

Release 2: (Current: 1.0.0)
  Tag: auto
  Title: "Bug fixes"
  Result: 1.0.1

Release 3: (Current: 1.0.1)
  Tag: auto
  Title: "New features [minor]"
  Result: 1.1.0

Release 4: (Current: 1.1.0)
  Tag: auto
  Title: "Major redesign with BREAKING changes"
  Result: 2.0.0
```

### Scenario 2: Coordinated Release

```
Current version: 1.8.5
Requirement: Align with another project at 2.0.0

Release:
  Tag: v2.0.0
  Title: "Version alignment"
  Result: 2.0.0 (exactly as specified)
```

## Troubleshooting

### "No previous release found. Starting with version: 1.0.0"
- This is normal for the first release
- The system will start at `1.0.0`
- Subsequent releases will increment properly

### Wrong version bump type
- Check your release title and body for keywords
- Use explicit keywords: `[major]`, `[minor]` for clarity
- Remember: Default is patch bump

### Want to override auto-versioning
- Use a version number as the tag: `v1.2.3`
- This will ignore all auto-versioning logic

## GitHub CLI Examples

### Auto-versioning release:
```bash
gh release create auto \
  --title "Bug Fix Release" \
  --notes "- Fixed authentication bug
           - Updated dependencies"
```

### Minor feature release:
```bash
gh release create release \
  --title "Feature Release [minor]" \
  --notes "New OAuth2 support and user management"
```

### Major breaking changes:
```bash
gh release create release \
  --title "Major Update" \
  --notes "BREAKING CHANGE: API v2 released"
```

### Manual version:
```bash
gh release create v2.5.0 \
  --title "Release 2.5.0" \
  --notes "Special version for customer deployment"
```

## Semantic Versioning Reminder

The auto-versioning follows Semantic Versioning (SemVer):

- **MAJOR** (X.0.0): Breaking changes, incompatible API changes
- **MINOR** (1.X.0): New features, backwards-compatible
- **PATCH** (1.0.X): Bug fixes, backwards-compatible

---

**For complete CI/CD documentation, see: [CI_CD_GUIDE.md](CI_CD_GUIDE.md)**

