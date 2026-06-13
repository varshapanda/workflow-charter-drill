# Workflow Charter

## Validation Gates

### Linting

Checks:

* Code style
* Formatting issues
* Basic syntax problems

Failure Impact:
The pull request cannot be merged.

Configuration:
.github/workflows/pr-validation.yml

### Unit Tests

Checks:

* Function and module correctness

Failure Impact:
The pull request cannot be merged.

Configuration:
.github/workflows/pr-validation.yml

### Build Verification

Checks:

* Application builds successfully

Failure Impact:
The pull request cannot be merged.

Configuration:
.github/workflows/pr-validation.yml

### Security Scan

Checks:

* Dependency vulnerabilities
* Exposed secrets

Failure Impact:
The pull request cannot be merged.

Configuration:
.github/workflows/pr-validation.yml

### Non-Negotiable Rule

Validation gates must never be bypassed due to deadlines, urgency, or seniority.

---

## Release Practices

### Versioning Format

The team uses Semantic Versioning:

vMAJOR.MINOR.PATCH

Example:

v1.2.3

### Release Tagging

Example command:

git tag -a v1.2.3 -m "release: v1.2.3"

git push origin v1.2.3

### Release Checklist

* All validation gates pass
* All required approvals are completed
* Release notes are prepared
* Changes are tested in staging
* An on-call engineer is identified

### Hotfix Process

1. Create a hotfix branch from main.
2. Apply the fix.
3. Open an expedited pull request.
4. Complete review and validation.
5. Merge and create a hotfix release tag.

---

## Rollback Readiness

### Method 1: Git Revert

Use when:
A specific commit causes a problem on a shared branch.

First command:

git revert <commit-hash>

### Method 2: Redeploy Previous Tag

Use when:
A release causes widespread production issues.

First command:

git checkout <stable-tag>
