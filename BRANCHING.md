# Branching Strategy

## Branch Naming Convention

The team will use the following branch prefixes:

| Prefix   | Purpose                   | Example                         |
| -------- | ------------------------- | ------------------------------- |
| feature/ | New functionality         | feature/user-authentication     |
| bugfix/  | Non-critical bug fixes    | bugfix/cart-total-calculation   |
| hotfix/  | Critical production fixes | hotfix/payment-processing-error |
| release/ | Release preparation       | release/v1.1.0                  |
| chore/   | Maintenance tasks         | chore/update-dependencies       |

## Protected Branches

### main

Protection Rules:

* Pull request required before merge
* Minimum 2 approvals required
* Status checks must pass
* Branch must be up to date before merge
* Direct pushes disabled

Reason:
These rules ensure all production code is reviewed and validated before deployment.

## Branch Lifecycle

1. Create a branch from main.
2. Make changes using small, meaningful commits.
3. Open a pull request.
4. Complete code review.
5. Pass all validation gates.
6. Merge into main.
7. Delete the branch after merge.

Maximum feature branch age: 14 days.

## Sync Policy

Developers must sync their branches with main at least every two days.

Command:

git pull origin main

This reduces merge conflicts and keeps branches current with production changes.
