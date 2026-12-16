<!-- markdownlint-disable -->

# Hardening Report: devops-infra--template-action/v1.0.11

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--template-action/v1.0.11** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image uses a mutable tag instead of a SHA256 digest: 'image: docker://devopsinfra/template-action:v1.0.11'. Pin to devopsinfra/template-action@sha256:<digest> # v1.0.11.

Locations:

- `action.yml:23`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/template-action:v1.0.11@sha256:6b21c08b6ae4bffebbbab021842e28c95d3511fe3b9d5b6fc779d309fcbe8cdc, keeping the docker:// scheme and tag inline.

