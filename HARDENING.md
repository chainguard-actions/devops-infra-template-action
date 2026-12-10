<!-- markdownlint-disable -->

# Hardening Report: devops-infra--template-action/v1.0.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--template-action/v1.0.10** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml points runs.image at a mutable Docker tag instead of a SHA256 digest: `image: docker://devopsinfra/template-action:v1.0.10`. Anyone who can push to that tag can change the image the action runs. Pin it as devopsinfra/template-action@sha256:<digest> # v1.0.10.

Locations:

- `action.yml:23`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In entrypoint.sh, the action input `foobar` is read from the caller-controlled environment variable `INPUT_FOOBAR` into `FOOBAR`, then written unsanitized to `$GITHUB_OUTPUT` via `write_output "foobar=${FOOBAR}"` and `write_output "barfoo=${FOOBAR}"`. The `write_output` helper uses `printf "%s\n" "${kv}" >> "${GITHUB_OUTPUT}"` with no newline stripping (`tr -d '\n\r'`) applied before the write. A caller supplying a newline-containing value for `foobar` can inject arbitrary key=value pairs into `$GITHUB_OUTPUT`, potentially poisoning downstream steps. Fix: sanitize the value before writing, e.g. `safe=$(printf '%s' "$FOOBAR" | tr -d '\n\r')` then `write_output "foobar=${safe}"`

Locations:

- `entrypoint.sh:17`
- `entrypoint.sh:51`
- `entrypoint.sh:52`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 52edf49..bc1c37a 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -48,8 +48,9 @@ info "Using input 'foobar' in main action."
 # ... your action logic goes here ...
 
 # Set outputs
-write_output "foobar=${FOOBAR}"
-write_output "barfoo=${FOOBAR}"
+FOOBAR_SAFE=$(printf '%s' "${FOOBAR}" | tr -d '\n\r')
+write_output "foobar=${FOOBAR_SAFE}"
+write_output "barfoo=${FOOBAR_SAFE}"
 
 info "Completed without errors."
 exit ${RET_CODE}

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, prior-fix

**Notes:**

Pinned runs.image to docker://devopsinfra/template-action:v1.0.10@sha256:dd618c7f..., keeping the docker:// scheme and the tag inline. In entrypoint.sh the foobar value is now stripped of newlines (tr -d '\n\r') before it is written to GITHUB_OUTPUT, the same change the previous harden made. Caveat: the image is pulled already built, so the published container runs the entrypoint.sh baked into that image, not this copy. The entrypoint.sh fix only takes effect if the image is rebuilt.

