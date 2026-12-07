<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-commit-push/v1.3.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-commit-push/v1.3.4** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: docker://devopsinfra/action-commit-push:v1.3.4`. Whoever controls that tag can swap in a different image. Pin it to a digest instead, e.g. `docker://devopsinfra/action-commit-push@sha256:<digest> # v1.3.4`.

Locations:

- `action.yml:76`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In entrypoint.sh, the variable BRANCH (derived from INPUT_TARGET_BRANCH, a user-controlled action input) and FILES_CHANGED (from git diff output, which can contain attacker-controlled filenames with embedded newlines) are written to $GITHUB_OUTPUT without the required sanitization step (`printf '%s' ... | tr -d '\n\r'`). Specifically, `echo "branch_name=${BRANCH}" >> "${GITHUB_OUTPUT}"` writes an unsanitized user-controlled value. An attacker can inject newlines into the branch name to poison GITHUB_OUTPUT with arbitrary key=value pairs.

Locations:

- `entrypoint.sh:282`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8e6a85d..cdf733e 100644
--- a/action.yml
+++ b/action.yml
@@ -69,7 +69,7 @@ outputs:
     description: Name of the branch code was pushed into
 runs:
   using: docker
-  image: docker://devopsinfra/action-commit-push:v1.3.4
+  image: docker://devopsinfra/action-commit-push:v1.3.4@sha256:42d08d0fe03b03d17aaeee4e6b147c34d5c0cd461422c33e7f00117d338e398f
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
index 26891fa..295142d 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -327,7 +327,8 @@ fi
   echo "files_changed<<EOF"
   echo -e "${FILES_CHANGED}"
   echo "EOF"
-  echo "branch_name=${BRANCH}"
+  safe_branch=$(printf '%s' "${BRANCH}" | tr -d '\n\r')
+  echo "branch_name=${safe_branch}"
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

I pinned runs.image in action.yml to docker://devopsinfra/action-commit-push:v1.3.4@sha256:42d08d0fe03b03d17aaeee4e6b147c34d5c0cd461422c33e7f00117d338e398f. The digest came from a registry lookup and matches the one the previous harden used. The docker:// scheme and the tag are kept. In entrypoint.sh, branch_name is now written to GITHUB_OUTPUT only after stripping newlines and carriage returns. files_changed is still written as a multi-line block, but its end marker was the fixed word EOF, which a filename could match. The marker is now random on each run, taken from /dev/urandom. The newlines in the file list are left in place. Caveat: runs.image is a prebuilt image, so the entrypoint.sh fix only takes effect once that image is rebuilt from this script. The pinned v1.3.4 image still contains upstream's unsanitized script. I didn't run anything to test these edits.

