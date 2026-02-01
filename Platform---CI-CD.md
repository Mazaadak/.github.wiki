# 1. Overview
The Mazadak platform employs a centralized CI/CD architecture using reusable GitHub Actions workflows. All build and deployment logic resides in the organization-level `.github` repository, ensuring consistency across microservices and shared libraries.

All the published artifacts can be found in [Mazadak's Packages](https://github.com/orgs/Mazaadak/packages)

# 2. Shared Workflows

## 2.1 Service Build & Deploy
**Workflow:** [java-build-package-push.yml](https://github.com/Mazaadak/.github/blob/main/.github/workflows/java-build-package-push.yml)

**Purpose:** Builds and containerizes microservices, pushes Docker images to GHCR.

**Triggered By:** Push to `main` branch or manual workflow dispatch

**Used By:** All services (auctions, cart, inventory, orders, payment, user, etc.)

**Service Integration:**
Each service includes `.github/workflows/build.yml`:
```yaml
name: Build
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  build:
    uses: Mazaadak/.github/.github/workflows/java-build-package-push.yml@main
    with:
      java-version: '21'
      skip-tests: true
```

**Pipeline Steps:**
1. Maven build with dependency caching
2. Test execution (configurable via `skip-tests`)
3. JAR packaging
4. Jib containerization and push to `ghcr.io/mazaadak/<service-name>:{sha,latest}`

**Tagging Strategy:**
- `latest`: Mutable pointer to most recent main build
- `<commit-sha>`: Immutable reference for reproducible deployments

## 2.2 Maven Library Publishing
**Workflow:** [java-publish-maven-package.yml](https://github.com/Mazaadak/.github/blob/main/.github/workflows/java-publish-maven-package.yml)

**Purpose:** Publishes shared libraries to GitHub Packages Maven registry.

**Triggered By:** Push to `main` branch or manual workflow dispatch

**Used By:** `common-module` only

**Module Integration:**
The common-module includes `.github/workflows/publish.yml`:
```yaml
name: Publish Maven Package
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  publish:
    uses: Mazaadak/.github/.github/workflows/java-publish-maven-package.yml@main
    with:
      java-version: '21'
      skip-tests: true
```

**Pipeline Steps:**
1. Checkout with full git history for version computation
2. Determine version:
   - **Tagged commit**: Extract version from tag (`v1.2.3` → `1.2.3`)
   - **Untagged main**: Generate version `1.0.<run-number>`
   - **Feature branch**: Snapshot version `0.0.<run-number>-SNAPSHOT`
3. Update `pom.xml` with computed version
4. Build and test
5. Publish to Github Packages

**Version Management:**
Git tags serve as the authoritative source for releases. Automated versioning ensures every main commit produces a unique artifact version, eliminating version conflicts across dependent services.

---