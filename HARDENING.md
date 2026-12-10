<!-- markdownlint-disable -->

# Hardening Report: irongut--EditRelease/v1.1.0-beta

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **irongut--EditRelease/v1.1.0-beta** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/irongut/editrelease:v1.1.0-beta'`. Pin to an immutable @sha256:<digest>.

Locations:

- `action.yml:48`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/irongut/editrelease:v1.1.0-beta@sha256:4a43be223b763c2285198789ad351887b3140cdacf0ac1c01a13e1ff7f66d41b, keeping the docker:// scheme and the tag inline. Docker args were left as they were.

