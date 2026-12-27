github-action-release-drafter
======

Create release draft based on pull requests merged since last release.

Usage example:

```yaml
name: Release Drafter

on:
  push:
    branches:
      - develop

permissions:
  contents: read

jobs:
  update_release_draft:
    permissions:
      contents: write
      pull-requests: read
    runs-on: ubuntu-latest
    steps:
      - uses: brdgm/github-action-release-drafter@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Releasing

GitHub automatically generates release notes for new releases.

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags). Push the release tag as a user or with a token other than `GITHUB_TOKEN` so it triggers the workflows.
