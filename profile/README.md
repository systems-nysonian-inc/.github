<p align="center">
  <img src="../nysonian-logo.png" alt="Nysonian logo" width="120" />
</p>

<p align="center"><strong>Nysonian</strong></p>

<p align="center">This organization account holds the source code and engineering standards for every Nysonian project.</p>

## Introduction

Welcome to Nysonian engineering. This document sets the rules every project in this organization must follow. Read it once before you open your first pull request. These standards keep our work clear, safe, and consistent across teams.

## Branch naming rules

Use the shared branches only for their stated purpose. Do your day to day work on a personal branch.

| Branch | Purpose |
| --- | --- |
| `dev` | Active development work |
| `staging` | Test deployments before release |
| `testing` | QA test environment |
| `main` | Production only. Nothing is pushed here directly |

Personal work branches follow this pattern: `[name]/[purpose]`. Use lowercase only. Separate words in the purpose with a hyphen.

Examples: `sara/login-fix`, `imran/payment-retry`.

## Commit message rules

Start every commit with a short tag, then a plain description of the change.

Format: `tag: description`

Allowed tags: `fix`, `feature`, `hotfix`, `docs`

Examples:

- `fix: correct total calculation on checkout`
- `feature: add password reset email`
- `hotfix: restore payment webhook handler`
- `docs: update API setup steps`

## Pull request rules

No one pushes directly to `main` or `staging`. All changes go through a pull request.

- At least one other developer must review and approve before merging.
- Link the pull request to the related task or ticket number when one exists.
- Keep the pull request focused on a single change.

## Code review expectations

Before you approve a pull request, confirm that:

- The logic works as intended
- Names are clear and easy to follow
- No leftover debug code remains
- No hardcoded secrets are present

If something is unclear, ask. Do not approve work you do not understand.

## Secrets and credentials policy

Never commit a password, key, or token to a repo. Use the approved secrets store for credentials. A secrets scanner runs before code is merged. If a secret is exposed by mistake, report it at once and rotate the credential.

## Access and account rules

Every developer joins with a company email. You are placed into a team based on your role. Access is removed the same day someone leaves the company or changes role. Do not share accounts or personal access tokens.

## Environment and deployment notes

Branch to environment flow:

1. `dev` → development environment
2. `staging` → pre release test environment
3. `testing` → QA test environment
4. `main` → production

Work moves from `dev` toward `main` through pull requests. Production receives only approved releases from `main`.

## Contact

| Need | Contact |
| --- | --- |
| Repo access | Engineering lead or your team manager |
| Process questions | Engineering lead |
| Security concern | Security team or engineering lead, same day |

When in doubt, ask before you push.
