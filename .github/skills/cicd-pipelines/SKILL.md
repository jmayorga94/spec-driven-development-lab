# CI/CD Pipelines

Reference guide for this project's pipeline structure across GitHub Actions and Azure DevOps. Use when writing, reviewing, or extending pipeline files.

---

## Pipeline stages

Both platforms follow the same logical stage order:

```
Build & Restore → Unit Tests → Deploy to Staging → Manual Approval → (Deploy to Prod — future)
```

E2E tests (Playwright) and security scans are planned as future stages.

---

## GitHub Actions

Pipeline files live in `.github/workflows/`.

### `ci.yml` — runs on every push and pull request

```yaml
name: CI

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.x'   # match the project TFM (net8.0 or net10.0)

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore --configuration Release

      - name: Unit Tests
        run: dotnet test --no-build --configuration Release --filter "Category!=E2E" --logger trx
```

### `cd-staging.yml` — runs on merge to main

```yaml
name: Deploy to Staging

on:
  push:
    branches: [main]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging          # requires environment to be configured in repo settings

    needs: []                     # add build-and-test job here once CI and CD are in the same workflow

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.x'

      - name: Publish
        run: dotnet publish --configuration Release --output ./publish

      # TODO: replace this step with the actual deploy action once target is decided
      - name: Deploy
        run: echo "Deploy target not yet configured. See cicd-pipelines skill."

  deploy-production:
    runs-on: ubuntu-latest
    environment: production        # 'Required reviewers' approval gate configured in GitHub environment settings
    needs: [deploy-staging]

    steps:
      # TODO: same deploy step as staging, pointed at prod target
      - name: Deploy
        run: echo "Deploy target not yet configured."
```

**Manual approval gate**: configure it in GitHub → repo Settings → Environments → `production` → Required reviewers. No YAML needed — GitHub blocks the job until a reviewer approves.

---

## Azure DevOps

Pipeline file: `azure-pipelines.yml` at the repo root.

```yaml
trigger:
  branches:
    include:
      - main
      - master

pool:
  vmImage: ubuntu-latest

variables:
  buildConfiguration: Release
  dotnetVersion: '8.x'

stages:

  - stage: BuildAndTest
    displayName: Build & Test
    jobs:
      - job: Build
        steps:
          - task: UseDotNet@2
            inputs:
              version: $(dotnetVersion)

          - script: dotnet restore
            displayName: Restore

          - script: dotnet build --no-restore --configuration $(buildConfiguration)
            displayName: Build

          - script: dotnet test --no-build --configuration $(buildConfiguration) --filter "Category!=E2E" --logger trx
            displayName: Unit Tests

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: VSTest
              testResultsFiles: '**/*.trx'

  - stage: DeployStaging
    displayName: Deploy to Staging
    dependsOn: BuildAndTest
    condition: succeeded()
    jobs:
      - deployment: DeployStaging
        environment: staging       # approval gates configured in Azure DevOps Environments
        strategy:
          runOnce:
            deploy:
              steps:
                # TODO: replace with actual deploy task once target is decided
                - script: echo "Deploy target not yet configured."

  - stage: DeployProduction
    displayName: Deploy to Production
    dependsOn: DeployStaging
    condition: succeeded()
    jobs:
      - deployment: DeployProduction
        environment: production    # manual approval gate configured in Azure DevOps Environments
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploy target not yet configured."
```

**Manual approval gate**: configure it in Azure DevOps → Pipelines → Environments → `production` → Approvals and checks → Approvals. No YAML needed.

---

## Secrets and environment variables

| Secret name | Platform | Where to configure |
|---|---|---|
| `AZURE_CREDENTIALS` | GitHub Actions | Repo → Settings → Secrets → Actions |
| `CONNECTION_STRING` | GitHub Actions | Repo → Settings → Environments → staging / production |
| `AzureWebAppPublishProfile` | GitHub Actions | Repo → Settings → Secrets → Actions |
| (same values) | Azure DevOps | Pipelines → Library → Variable groups, linked to each stage |

**Never hardcode values in pipeline YAML.** Always reference as `${{ secrets.SECRET_NAME }}` (GitHub) or `$(SECRET_NAME)` (Azure DevOps).

---

## Adding a deploy target

Once the deploy target is decided, replace the `TODO` steps with one of these:

**Azure App Service (GitHub Actions):**
```yaml
- uses: azure/webapps-deploy@v3
  with:
    app-name: ${{ vars.APP_NAME }}
    publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
    package: ./publish
```

**Azure Container Apps (GitHub Actions):**
```yaml
- uses: azure/container-apps-deploy-action@v1
  with:
    appSourcePath: ${{ github.workspace }}/publish
    acrName: ${{ vars.ACR_NAME }}
    containerAppName: ${{ vars.CONTAINER_APP_NAME }}
    resourceGroup: ${{ vars.RESOURCE_GROUP }}
```

---

## Future stages (not yet implemented)

| Stage | Trigger | Tool |
|---|---|---|
| E2E tests | After staging deploy | Playwright (`Category=E2E`) |
| Security scan | On PR | OWASP Dependency-Check or `dotnet-security-check` |
| Container build | On merge | `docker build` + push to ACR |
