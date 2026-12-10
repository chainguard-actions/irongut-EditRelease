<!-- markdownlint-disable -->

# Hardening Report: irongut--EditRelease/v1.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **irongut--EditRelease/v1.1.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image points to a mutable tag, not a SHA digest: `image: 'docker://ghcr.io/irongut/editrelease:v1.1.0'`. Whoever controls that tag can change the image that runs, and the tag can be moved to a malicious image. Pin it to a digest, e.g. `docker://ghcr.io/irongut/editrelease@sha256:<digest> # v1.1.0`.

Locations:

- `action.yml:48`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/irongut/editrelease:v1.1.0@sha256:09249d3ea9ebd713d00eb246efb4df23b68b2cfa05921c21c4f1663630318383, keeping the docker:// scheme and tag inline. Docker args were left unchanged.

