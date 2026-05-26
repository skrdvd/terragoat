# Terraform Security Scan — Setup Guide

This package adds automated security scanning to any Terraform repository. On every pull request that touches `.tf` / `.tfvars` files, three scanners run in parallel and findings appear in three places: inline annotations on the diff, GitHub's Code Scanning tab, and a single pinned summary comment on the PR.

## What's in the package

```
.github/
├── workflows/
│   └── terraform-security-scan.yml    # main workflow
└── checkov.yml                         # Checkov scope + skip rules
```

## What gets scanned

- **Checkov** — IaC misconfigurations across all major clouds, deepest policy library, also catches secrets in HCL
- **Trivy** — IaC misconfigurations as a cross-check, plus dedicated **CIS AWS Foundations 1.5** compliance report
- **Gitleaks** — secrets in committed code and full git history

## Deploying to a target repo

```bash
# In your target repo
git checkout -b chore/add-terraform-security-scan

# Copy the .github/ folder from this package
cp -r /path/to/proposed-workflow/.github .

git add .github/
git commit -m "Add Terraform security scan workflow"
git push -u origin chore/add-terraform-security-scan
gh pr create --fill
```

Merge the PR. From that point, every subsequent PR is scanned automatically.

## Required: nothing — works out of the box

The workflow uses GitHub's built-in `GITHUB_TOKEN`. No PAT, no secrets to configure for the basic install.

## Recommended: Bridgecrew API key (free tier)

For full severity grading and CIS/NIST/PCI compliance mapping in Checkov findings, add a Bridgecrew API key:

1. Sign up at **https://www.bridgecrew.cloud/** (free tier, no credit card)
2. Generate an API key under integrations
3. In the target repo: **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `BC_API_KEY`
   - Value: (the key from Bridgecrew)

The workflow detects and uses it automatically.

## Current configuration: soft fail (advisory)

Initial rollout is configured so findings are reported but never block merges. This is intentional — your team needs time to triage and learn the feedback loop before scans become a gate. Premature hard-fail is the #1 reason security scanning gets disabled by frustrated devs.

## Flipping to hard fail later

Three coordinated changes when ready:

1. **`terraform-security-scan.yml`** — change `soft_fail: true` to `soft_fail: false` in the Checkov step, and change `exit-code: '0'` to `exit-code: '1'` in the Trivy SARIF step.
2. **`.github/checkov.yml`** — uncomment the `hard-fail-on` section and set severities (start with `HIGH` + `CRITICAL`).
3. **Branch protection** — Settings → Branches → Branch protection rules for `main`: require the `Checkov (IaC policy + CIS mapping)` and `Trivy (IaC + CIS compliance)` checks to pass before merging.

### Failing only on new findings (not pre-existing)

To gate on regressions only without forcing teams to fix the entire backlog first:

```bash
# In the target repo, generate a baseline of current findings
checkov -d . --create-baseline
git add .checkov.baseline
git commit -m "Baseline current Checkov findings"
```

Then add `baseline: .checkov.baseline` to the Checkov action inputs. Subsequent scans will only fail on findings not in the baseline.

## Tuning false positives

Expect the first few weeks of soft-fail mode to surface checks that don't apply to your environment. Add them to `.github/checkov.yml` under `skip-check`. **Always include a `# WHY` comment** — un-explained skips become permanent technical debt nobody will be brave enough to remove.

## Where to look for findings

| Where | What you see |
|---|---|
| **Pull request diff** | Inline annotations on changed lines (via SARIF upload) |
| **Code Scanning tab** | Full historical view, filterable by tool / severity / file / branch |
| **PR comment** | One pinned comment with summary counts + top 5 violations, updated on each push |
| **Action run artifacts** | Raw JSON + SARIF, retained 14 days |

## Adding CIS reporting for other clouds

Trivy's `--compliance` flag supports named benchmarks. Uncomment the EKS example in the workflow, or add new jobs for other specs. Currently available specs (subject to Trivy version):

`aws-cis-1.2`, `aws-cis-1.4`, `aws-cis-1.5`, `eks-cis-1.4`, `k8s-cis-1.23`, `docker-cis-1.6.0`

Run `trivy config --list-all-pkgs` locally to see what your installed version supports.

## Costs

All three scanners are free. Workflow runs on GitHub-hosted runners; average runtime is 2–4 minutes per PR. The only cost is GitHub Actions minutes (free for public repos, included up to monthly quotas on Team/Enterprise plans).

## What this workflow does NOT do

- **Runtime cloud scanning.** Catches issues at code-review time, not in deployed state. For drift / live-account auditing, complement with **Prowler** or **Steampipe** on a schedule.
- **Module deep-dive.** External modules from the Terraform registry are not scanned by default. Set `download-external-modules: true` in `checkov.yml` if you depend on registry modules and want full coverage.
- **State file scanning.** State files contain plaintext secrets and live in remote backends, not in the repo. Audit your state backend separately: encrypted (KMS), versioned, locked (DynamoDB or equivalent), access-restricted.
- **Block leaked secrets immediately.** Gitleaks reports leaks but cannot un-leak them. If a real secret lands in history, you must rotate it AND scrub the history (BFG / `git filter-repo`).

## Updating the workflow

Action versions are pinned to majors (`@v4`, `@v12`). Dependabot or Renovate will propose updates; review them like any dependency bump.
