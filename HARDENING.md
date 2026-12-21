<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-commit-push/v1.5.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-commit-push/v1.5.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a changeable tag instead of a SHA digest: `image: docker://devopsinfra/action-commit-push:v1.5.2`. Whoever controls that tag can point it at a different image, and every run of the action would pull it. Pin the image by digest, e.g. `docker://devopsinfra/action-commit-push@sha256:<digest> # v1.5.2`.

Locations:

- `action.yml:95`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-commit-push:v1.5.2@sha256:6c700789f76fd5ff2be3d8beba80885b6fd817382c4e8c2b484c097dd822dfff, keeping the docker:// scheme and the tag inline.

