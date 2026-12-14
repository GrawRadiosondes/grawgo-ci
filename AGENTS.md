# AGENTS.md

## Git

Push mode: feature-branch
Auto-merge: on

The `main` ruleset requires one approving review (stale approvals are dismissed on push) and a
green `image` check from `publish.yml`, with rebase as the only merge method and organization
admins as the only bypass. So:

- Direct pushes to `main` are blocked; every change lands through a pull request.
- Renovate's non-major, lock file maintenance and security PRs are approved by
  `renovate-approve` and merge on their own once `image` is green. Majors wait for a review.
