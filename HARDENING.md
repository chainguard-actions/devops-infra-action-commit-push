<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-commit-push/v1.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-commit-push/v1.5.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag rather than a SHA digest: `image: docker://devopsinfra/action-commit-push:v1.5.0`. Pin it to a digest instead, e.g. `docker://devopsinfra/action-commit-push@sha256:<digest> # v1.5.0`.

Locations:

- `action.yml:95`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In entrypoint.sh, the final block writes `branch_name=${BRANCH}` directly to `$GITHUB_OUTPUT` without sanitization. `BRANCH` is derived from `INPUT_TARGET_BRANCH` (the `target_branch` action input), which is fully user-controlled. A caller can supply a value containing newline characters to inject arbitrary key=value pairs into GITHUB_OUTPUT, potentially overwriting other outputs or poisoning downstream steps. The required sanitization step (`safe=$(printf '%s' "$BRANCH" | tr -d '\n\r')`) is absent before the write. The `FILES_CHANGED` value is also written via a heredoc (`files_changed<<EOF ... EOF`) which is safer for the content itself, but the `branch_name` line remains unsanitized.

Locations:

- `entrypoint.sh:349`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a9ae649..7e4398e 100644
--- a/action.yml
+++ b/action.yml
@@ -89,7 +89,7 @@ outputs:
     description: Name of the branch code was pushed into
 runs:
   using: docker
-  image: docker://devopsinfra/action-commit-push:v1.5.0
+  image: docker://devopsinfra/action-commit-push:v1.5.0@sha256:4fbcf57ccf8ef7059c46026d3e0f65d16478c3eab47b535f4b7c99ca59c6ca94
   env:
     GITHUB_TOKEN: ${{ inputs.github_token }}
 branding:

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 4832355..1ae3c3e 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -446,11 +446,12 @@ elif [[ "${SKIP_BRANCH_CREATION}" != "true" && ( -n ${FILES_CHANGED} || "${INPUT
 fi
 
 # Finish
+SAFE_BRANCH=$(printf '%s' "${BRANCH}" | tr -d '\n\r')
 {
   echo "files_changed<<EOF"
   echo -e "${FILES_CHANGED}"
   echo "EOF"
-  echo "branch_name=${BRANCH}"
+  echo "branch_name=${SAFE_BRANCH}"
 } >> "${GITHUB_OUTPUT}"
 if [[ ${RET_CODE} != "0" ]]; then
   echo -e "\n[ERROR] Check log for errors."

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, prior-fix

**Notes:**

I pinned runs.image in action.yml to docker://devopsinfra/action-commit-push:v1.5.0@sha256:4fbcf57c… (kept the docker:// scheme and the tag). I got the digest from the registry lookup, and it matches the previous harden. In entrypoint.sh, branch_name is now written from SAFE_BRANCH, which is BRANCH with newlines removed. I also made a change no finding asked for: files_changed used the fixed delimiter 'EOF', and it now uses a random one built from /dev/urandom. The multi-line value itself is unchanged. Caveat: the action runs the prebuilt published image, so the entrypoint.sh changes only reach users if the image is rebuilt from this script. I haven't run anything to test these edits.

