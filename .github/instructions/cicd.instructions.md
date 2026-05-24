---
applyTo: ".github/workflows/**,azure-pipelines*.yml"
---

# CI/CD Rules

Rules that apply to all pipeline files in this project. Follow these whenever creating or modifying a workflow or pipeline file.

## Never skip tests before deploy

The build-and-test stage must complete successfully before any deploy stage runs.

- GitHub Actions: use `needs: [build-and-test]` on every deploy job
- Azure DevOps: use `dependsOn: BuildAndTest` and `condition: succeeded()` on every deploy stage

## Never hardcode secrets or environment values

All secrets and environment-specific values must come from the platform's secret store.

- GitHub Actions: `${{ secrets.SECRET_NAME }}` or `${{ vars.VAR_NAME }}`
- Azure DevOps: `$(SECRET_NAME)` from a variable group

Never put connection strings, API keys, passwords, or URLs directly in YAML.

## Always pin action versions to a major tag

Do not use `@main`, `@latest`, or a branch name. Use a pinned major version tag.

```yaml
# Correct
- uses: actions/checkout@v4
- uses: actions/setup-dotnet@v4

# Wrong
- uses: actions/checkout@main
- uses: actions/checkout@latest
```

## Filter E2E tests out of the CI stage

Unit and integration tests run in CI. Playwright E2E tests are a separate stage.

```bash
dotnet test --filter "Category!=E2E"
```

## Use environments for staging and production

Deploy jobs must target a named environment (`staging`, `production`). This enables:
- Audit logs per environment
- Approval gates on production
- Environment-scoped secrets

```yaml
environment: staging   # GitHub Actions
environment: production
```

## Publish test results

Always publish `.trx` test result files so failures are visible in the pipeline UI.

- GitHub Actions: use `dorny/test-reporter` or upload as artifact
- Azure DevOps: use `PublishTestResults@2` task with `testResultsFormat: VSTest`

## Production deploys require manual approval

Never configure production to auto-deploy. The `production` environment must have a Required Reviewers approval gate configured in the platform settings.
