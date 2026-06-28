# armbrain-io/.github

Org-shared reusable workflows. Move a repo into `armbrain-io` and wire these in once
instead of copying YAML around.

## Why these exist

`armbrain-io` is on GitHub's **free** plan, which **cannot enforce branch protection or
required checks on private repos**, and makes `gitleaks-action` demand a paid license for
org-owned repos. These reusable workflows replace both, for $0, running on the org's
self-hosted `fellowship` runners (all 19 are shared org-wide via the Default runner group,
so any repo here gets them automatically).

## Inherited automatically (no per-repo setup)

- **Runners** — the org Default runner group serves every repo. `runs-on: [self-hosted, linux, x64, fellowship]` just works.
- **Actions** — enabled for all repos, all actions allowed.

## Wire in per repo (copy these two files)

`.github/workflows/main-guard.yml` — the branch-protection replacement (alerts, doesn't block):

```yaml
name: main-guard
on: { push: { branches: [main] } }
permissions: { checks: read, contents: read }
jobs:
  guard:
    uses: armbrain-io/.github/.github/workflows/main-guard.yml@main
    secrets: inherit
    # with: { required_checks: "build test lint" }   # override the default set per repo
```

`.github/workflows/secret-scan.yml` — license-free gitleaks:

```yaml
name: Secret Scan
on:
  pull_request: { branches: [main] }
  push: { branches: [main] }
jobs:
  gitleaks:
    uses: armbrain-io/.github/.github/workflows/secret-scan.yml@main
```

## Org secrets needed for alerts

`main-guard` Slack-alerts via `SLACK_ALERT_WEBHOOK`. Add it as an **org secret**
(Settings → Secrets and variables → Actions) scoped to all repos, and `secrets: inherit`
passes it through to every caller — set once, every repo alerts.

## If you upgrade to GitHub Team

Real branch protection becomes available on private repos. You can re-enable required
status checks and keep `main-guard` as a belt-and-suspenders alert, or drop it.
