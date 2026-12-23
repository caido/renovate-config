# renovate-config

Shareable Renovate presets for Caido repositories.

## Opt in to auto-merge

1. Keep the repository's usual preset in `extends`, then add `github>caido/renovate-config:automerge` after it. The repository keeps that usual preset's schedule and pull request limit.
2. Turn on Allow auto-merge in the repository settings, and require the repository's CI checks on the default branch. GitHub waits for those checks before it merges.
3. Merge each major Renovate pull request by hand. The pull request stays open until that merge.
4. Leave each minor or patch Renovate pull request for GitHub. GitHub merges it after the required CI checks pass.
5. Leave each pin Renovate pull request under the 7-day release age. A pin update with no release timestamp stays pending, and GitHub does not merge it.
6. Leave each digest Renovate pull request for GitHub. GitHub merges it after the required CI checks pass. A digest update for a force-moved GitHub Actions tag can pass the 7-day release age immediately.
