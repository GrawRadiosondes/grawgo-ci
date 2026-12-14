# AGENTS.md

The container image every grawgo CI job runs inside. [README.md](README.md) explains what is in
it, what is left out on purpose, and how a change reaches grawgo. Read it before you change
the `Dockerfile`.

## Verify

A change is done when the image builds and the smoke test passes. CI on the pull request runs
the same steps:

```bash
docker build -t grawgo-ci:candidate .
scripts/smoke-test.sh grawgo-ci:candidate
```

When you add something to the image, add an assertion for it to `scripts/smoke-test.sh`.

## Gotchas

- **Every merge to `main` publishes.** `publish.yml` tags the next patch version and pushes the
  image. grawgo picks it up through a Renovate PR that has to go green first.
- **The PHP extension list mirrors grawgo's `composer.json`** (`ext-*`). grawgo is private, so
  nothing here can check that list. Keep both in step by hand.
- **PHP is held at 8.5** by a rule in `renovate.json`, because pcov does not build on 8.6 yet.
  The rule's description says when to drop it.

## Git

Push mode: feature-branch
Auto-merge: on

The `main` ruleset requires one approving review (stale approvals are dismissed on push) and a
green `image` check from `publish.yml`, with rebase as the only merge method and organization
admins as the only bypass. So:

- Every change lands through a pull request. Direct pushes to `main` are blocked.
- `renovate-approve` approves Renovate's non-major, lock file maintenance and security PRs, so
  they merge on their own once `image` is green. Majors wait for a review.
