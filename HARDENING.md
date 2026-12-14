<!-- markdownlint-disable -->

# Hardening Report: irongut--CodeCoverageSummary/v1.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **irongut--CodeCoverageSummary/v1.3.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points runs.image at a mutable tag instead of a SHA256 digest: `image: 'docker://ghcr.io/irongut/codecoveragesummary:v1.3.0'`. Anyone who can push to that tag can change the image this action runs. Pin it to a digest, e.g. `docker://ghcr.io/irongut/codecoveragesummary@sha256:<digest> # v1.3.0`.

Locations:

- `action.yml:44`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/irongut/codecoveragesummary:v1.3.0@sha256:daebdede906ca84788b94378a1504a88d38621198d3836df24d60d6215e64a86 (digest from lookup_container_digest). The docker:// scheme and the tag stay in the reference. Args are unchanged.

