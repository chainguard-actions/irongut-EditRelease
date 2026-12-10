<!-- markdownlint-disable -->

# Hardening Report: irongut--EditRelease/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **irongut--EditRelease/v1.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA256 digest: `image: 'docker://ghcr.io/irongut/editrelease:v1.2.0'`. If someone retags that image, they can change the code the action runs. Pin it as ghcr.io/irongut/editrelease@sha256:<digest> # v1.2.0.

Locations:

- `action.yml:48`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/irongut/editrelease:v1.2.0@sha256:a68ecd1ac7ba32ca07bc03b069f250200cf9e532e9496872aa4a3cb1d82bb167, keeping the docker:// scheme and the tag inline. Docker args left unchanged.

