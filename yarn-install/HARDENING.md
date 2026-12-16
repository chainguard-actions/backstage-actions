<!-- markdownlint-disable -->

# Hardening Report: backstage--actions--yarn-install/v0.8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **backstage--actions--yarn-install/v0.8.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'find location of global yarn cache' writes `echo dir="$dir"` to $GITHUB_OUTPUT without first running it through `printf '%s' ... | tr -d '\n\r'`. `$dir` is not a literal set in the script. It is the output of `yarn cache dir` or `yarn config get cacheFolder`, and both of those read from the inherited process environment (for example YARN_CACHE_FOLDER, set by the calling workflow) and from repository config files (.yarnrc / .yarnrc.yml) that a pull request can change. If the value contains a newline, extra key=value lines get added to the step outputs. That would let an attacker overwrite `install-flag` (passed to `yarn install`) or `dir`, which is used as the cache path. Fix: `dir=$(printf '%s' "$dir" | tr -d '\n\r')` before the write.

Locations:

- `action.yml:57`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'find location of global yarn cache' step now strips newlines from $dir with dir=$(printf '%s' "$dir" | tr -d '\n\r') before writing it to $GITHUB_OUTPUT. The yarn commands still run in their own bare assignments, so if one fails the step still stops (errexit), as upstream did.

