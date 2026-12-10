<!-- markdownlint-disable -->

# Hardening Report: devops-infra--template-action/v1.0.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--template-action/v1.0.9** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA256 digest: `image: docker://devopsinfra/template-action:v1.0.9`. Whoever controls the registry can move the tag to a different image. Pin it to a digest, e.g. `docker://devopsinfra/template-action@sha256:<digest> # v1.0.9`.

Locations:

- `action.yml:23`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In entrypoint.sh, the action input `foobar` (caller-controlled via `INPUT_FOOBAR`) is assigned to `FOOBAR` and then written to `$GITHUB_OUTPUT` via `write_output "foobar=${FOOBAR}"` and `write_output "barfoo=${FOOBAR}"`. The `write_output` helper uses `printf "%s\n" "${kv}" >> "${GITHUB_OUTPUT}"` with no newline-stripping sanitization (`printf '%s' ... | tr -d '\n\r'`) applied before the write. A caller-supplied value containing a newline character could inject additional key=value pairs into `$GITHUB_OUTPUT`, potentially overwriting subsequent outputs.

Locations:

- `entrypoint.sh:47`
- `entrypoint.sh:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 52edf49..fa3078d 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -47,9 +47,10 @@ fi
 info "Using input 'foobar' in main action."
 # ... your action logic goes here ...
 
-# Set outputs
-write_output "foobar=${FOOBAR}"
-write_output "barfoo=${FOOBAR}"
+# Set outputs (sanitize inputs to prevent newline injection into $GITHUB_OUTPUT)
+FOOBAR_SAFE="$(printf '%s' "${FOOBAR}" | tr -d '\n\r')"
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

Pinned runs.image to docker://devopsinfra/template-action:v1.0.9@sha256:d2a0871c2cbb0c8513de5e466c15b8bc3c0bba2dd455cfc9d7c4b37a1d83055c, keeping the docker:// scheme and the tag. Put the previous harden's entrypoint.sh fix back: FOOBAR now has \n and \r removed with tr before it is written to $GITHUB_OUTPUT. This is safe under set -Eeuo pipefail. One limit: the action runs a prebuilt image, so the entrypoint.sh change only takes effect when that image is rebuilt from this source.

