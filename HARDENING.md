<!-- markdownlint-disable -->

# Hardening Report: devops-infra--template-action/v1.0.8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--template-action/v1.0.8** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: docker://devopsinfra/template-action:v1.0.8`. Pin it to an immutable digest, e.g. `docker://devopsinfra/template-action@sha256:<digest> # v1.0.8`.

Locations:

- `action.yml:23`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. entrypoint.sh writes the caller-controlled input value `${FOOBAR}` (sourced from `INPUT_FOOBAR`, which maps to the action's `foobar` input) to `$GITHUB_OUTPUT` via the `write_output` helper without first sanitizing newline characters. The calls `write_output "foobar=${FOOBAR}"` and `write_output "barfoo=${FOOBAR}"` pass the raw value directly to `printf "%s\n" "${kv}" >> "${GITHUB_OUTPUT}"`. An attacker-controlled value containing newline characters (e.g. `foo\nsome_key=injected_value`) can inject arbitrary key-value pairs into the GITHUB_OUTPUT file, potentially overwriting other outputs or injecting environment variables consumed by downstream steps. The required sanitization step — `safe=$(printf '%s' "$FOOBAR" | tr -d '\n\r')` — must be applied before writing to $GITHUB_OUTPUT.

Locations:

- `entrypoint.sh:47`
- `entrypoint.sh:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 52edf49..19e77ef 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -48,8 +48,9 @@ info "Using input 'foobar' in main action."
 # ... your action logic goes here ...
 
 # Set outputs
-write_output "foobar=${FOOBAR}"
-write_output "barfoo=${FOOBAR}"
+SAFE_FOOBAR="$(printf '%s' "${FOOBAR}" | tr -d '\n\r')"
+write_output "foobar=${SAFE_FOOBAR}"
+write_output "barfoo=${SAFE_FOOBAR}"
 
 info "Completed without errors."
 exit ${RET_CODE}

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, prior-fix

**Notes:**

Pinned runs.image to docker://devopsinfra/template-action:v1.0.8@sha256:46a3b381e36380529ee518a68020577adfc8397308fe0c8d9174aba621872055, keeping the docker:// scheme and the tag. In entrypoint.sh, CR and LF characters are now removed from FOOBAR (tr -d '\n\r') before the foobar and barfoo outputs are written to GITHUB_OUTPUT, which reapplies the previous harden's patch. This doesn't swallow errors: the pipeline only runs printf and tr, and the script sets pipefail. Note: the action runs the prebuilt published image, not this repo's files, so the entrypoint.sh fix only takes effect if the image is rebuilt from this source. The pinned upstream image still contains the unfixed script.

