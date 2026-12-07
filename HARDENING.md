<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-commit-push/v1.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-commit-push/v1.4.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: docker://devopsinfra/action-commit-push:v1.4.0`. Pin it to an immutable digest (e.g. devopsinfra/action-commit-push@sha256:<digest> # v1.4.0).

Locations:

- `action.yml:87`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 23f8bbc..57ddb0c 100644
--- a/action.yml
+++ b/action.yml
@@ -81,7 +81,7 @@ outputs:
     description: Name of the branch code was pushed into
 runs:
   using: docker
-  image: docker://devopsinfra/action-commit-push:v1.4.0
+  image: docker://devopsinfra/action-commit-push@sha256:9ef8bd7dbf6a80ebf398ec95a400cdd2e5ea57d619340eb39afe58e10aa4b508 # v1.4.0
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
index ee3e62e..4390173 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -440,11 +440,12 @@ elif [[ "${SKIP_BRANCH_CREATION}" != "true" && ( -n ${FILES_CHANGED} || "${INPUT
 fi
 
 # Finish
+SAFE_BRANCH="$(printf '%s' "${BRANCH}" | tr -d '\n\r')"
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

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

I pinned runs.image in action.yml to the image's digest and kept the tag in place: docker://devopsinfra/action-commit-push:v1.4.0@sha256:9ef8bd7d… (the digest lookup returned the same value the previous harden used). I also re-applied the previous harden's change to entrypoint.sh: newlines are now stripped from the branch name before it is written as the branch_name output. On top of that, the multi-line files_changed output used a fixed 'EOF' delimiter, which a changed-file line could end early. It now uses a random delimiter read from /dev/urandom on each run. Nothing has been run or tested. Caveat: the action runs a prebuilt image, so the entrypoint.sh change only takes effect if that image is rebuilt from this source.

