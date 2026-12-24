# renovate-config

Shareable Renovate presets for Caido repositories.

## Opt in to auto-merge

1. Keep the repository's usual preset in `extends`, then add `github>caido/renovate-config:automerge` after it. The repository keeps that usual preset's schedule and pull request limit.
2. Turn on Allow auto-merge in the repository settings, and require the repository's CI checks on the default branch. GitHub waits for the required CI checks before it merges.
3. Merge each major update by hand. The pull request stays open until that merge.
4. Leave each minor or patch update for GitHub. GitHub merges it after the required CI checks pass.
5. Leave each pin update for GitHub. GitHub merges it after the required CI checks pass. A pin update has no release timestamp, so that merge does not wait for the 7-day release age.
6. Leave each digest update for GitHub. GitHub merges it after the required CI checks pass. A digest update for a force-moved GitHub Actions tag can pass the 7-day release age immediately.
