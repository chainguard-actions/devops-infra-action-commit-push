<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-commit-push/v1.5.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-commit-push/v1.5.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag rather than a SHA digest: `image: docker://devopsinfra/action-commit-push:v1.5.1`. Pin it to a digest, e.g. `docker://devopsinfra/action-commit-push@sha256:<digest> # v1.5.1`.

Locations:

- `action.yml:94`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-commit-push:v1.5.1@sha256:b267429f28400997c579fc6576529f2a990ba658e65517e5fd16752c32568399, keeping the docker:// scheme and the tag inline.

