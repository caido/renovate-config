# renovate-config

Shareable Renovate presets for Caido repositories.

## Opt in to auto-merge

1. Keep the repository's usual preset in `extends`, then add `github>caido/renovate-config:automerge` after it. The repository keeps that usual preset's schedule and pull request limit.
2. Require the repository's CI checks on the default branch. GitHub native auto-merge waits for those checks before it merges.
3. Merge a major Renovate pull request by hand. GitHub merges a minor, patch, pin, or digest Renovate pull request after the required CI checks pass.
