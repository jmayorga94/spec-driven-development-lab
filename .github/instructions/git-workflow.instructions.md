---
name: Git Workflow
description: Git branch strategy and commit message conventions for this project
applyTo: "**"
---

# Git Workflow

Follow these conventions for all branches and commits.

---

## Branch strategy

**One branch per feature.** Every feature, bug fix, or task gets its own branch.

### Branch naming

Use this format: `<type>/<short-description>`

**Types:**
- `feature/` — new functionality
- `fix/` — bug fixes
- `refactor/` — code restructuring without behavior change
- `docs/` — documentation updates
- `test/` — adding or updating tests
- `chore/` — dependency updates, config changes, build scripts

**Examples:**
```
feature/add-nutrition-label-endpoint
fix/null-reference-in-order-handler
refactor/extract-validation-logic
docs/update-api-readme
test/add-integration-tests-for-orders
chore/upgrade-efcore-to-9
```

**Rules:**
- Use lowercase and hyphens (kebab-case)
- Keep it short but descriptive (3-5 words)
- No ticket numbers unless required by team policy

### Branch workflow

1. Create a branch from `main`:
   ```bash
   git checkout main
   git pull
   git checkout -b feature/your-feature-name
   ```

2. Work on your branch, commit frequently with meaningful messages (see below).

3. Push your branch:
   ```bash
   git push -u origin feature/your-feature-name
   ```

4. Open a pull request to merge into `main`.

5. After merge, delete the branch:
   ```bash
   git branch -d feature/your-feature-name
   git push origin --delete feature/your-feature-name
   ```

---

## Protected branches

**`main` is a protected branch. Never push to it directly.**

All changes must go through a pull request — no exceptions.

### Rules

- ❌ Never run `git push origin main`
- ❌ Never run `git push --force` on `main`
- ❌ Never commit directly on `main`
- ✅ Always branch from `main`, work there, then open a PR
- ✅ PRs must be reviewed and approved before merging
- ✅ Delete the branch after the PR is merged

### Pull request checklist

Before opening a PR, make sure:
- [ ] All tests pass
- [ ] Code compiles without errors or warnings
- [ ] The PR description explains **what** changed and **why**
- [ ] The branch is up to date with `main`

---

## Commit message format

Use **Conventional Commits** style:

```
<type>: <short summary>

[optional body]

[optional footer]
```

### Commit types

| Type | When to use |
|---|---|
| `feat` | A new feature or capability |
| `fix` | A bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `docs` | Documentation changes only |
| `chore` | Build scripts, dependencies, tooling, config |
| `style` | Formatting, missing semicolons, whitespace (no logic change) |
| `perf` | Performance improvements |

### Short summary rules

- Use imperative mood: "add", "fix", "update" (not "added", "fixing")
- No period at the end
- Keep it under 72 characters
- Lowercase first word (unless it's a proper noun like a class name)

### Examples

**Good:**
```
feat: add GET /api/orders endpoint
fix: handle null customer in OrderHandler
refactor: extract validation to separate service
test: add unit tests for OrderValidator
docs: update API documentation for orders endpoint
chore: upgrade EF Core to version 9.0
```

**Bad:**
```
Added stuff                        ❌ vague, past tense
Fix bug                            ❌ not specific
Updated code.                      ❌ has period, vague
WIP                                ❌ meaningless
asdfasdf                           ❌ not descriptive
Refactored everything in Orders    ❌ too broad
```

### Optional body and footer

Use the body to explain **why** the change was made, not **what** changed (the diff shows that).

Use the footer for:
- Breaking changes: `BREAKING CHANGE: description`
- Issue references: `Closes #123` or `Fixes #456`

**Example with body:**
```
fix: prevent crash when customer is null

OrderHandler assumed customer was always present but CreateOrder
can be called without one in guest checkout flows. Added null check
and return BadRequest when customer is required.

Fixes #234
```

---

## When to commit

Commit often, but each commit should represent a **logical unit of work** that you can describe in one sentence.

**Good commit boundaries:**
- ✅ After completing one acceptance criterion from the spec
- ✅ After adding a new test and making it pass
- ✅ After fixing one bug
- ✅ After refactoring one method or class

**Bad commit boundaries:**
- ❌ After changing half a file
- ❌ Before testing if the code compiles
- ❌ After making changes across unrelated parts of the codebase

---

## Never commit

- Secrets, API keys, passwords, connection strings
- Personal IDE settings (`.vscode/`, `.idea/` — should be in `.gitignore`)
- Build outputs (`bin/`, `obj/`, `node_modules/`)
- Large binary files (images, videos) unless tracked with Git LFS
- Code that doesn't compile or breaks existing tests

---

## Summary

✅ **Branch:** `feature/short-description` — one per feature  
✅ **Commit:** `type: short summary` — imperative, lowercase, no period  
✅ **Commit often** — logical units of work  
✅ **Never commit** secrets, build outputs, or broken code
