<!-- markdownlint-disable -->

# Hardening Report: backstage--actions--yarn-install/v0.8.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **backstage--actions--yarn-install/v0.8.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'find location of global yarn cache' writes `dir="$dir"` to $GITHUB_OUTPUT without stripping newlines first. `$dir` is not a fixed string written by the script. It is the output of `yarn cache dir` / `yarn config get cacheFolder`, and anyone who controls the yarn config can set it: the repo's .yarnrc/.yarnrc.yml, or env vars such as YARN_CACHE_FOLDER that the composite action inherits from the calling workflow. A value containing a newline can add extra output entries (for example a forged install-flag). Fix: run `printf '%s' "$dir" | tr -d '\n\r'` on the value before writing it.

Locations:

- `action.yml:57`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'find location of global yarn cache' step of action.yml, $dir now has CR and LF stripped (dir="$(printf '%s' "$dir" | tr -d '\n\r')") before it is written to $GITHUB_OUTPUT. Errors still stop the step as before: `yarn cache dir` and `yarn config get cacheFolder` are still captured in their own assignments, so a failure there still triggers errexit. install-flag is a fixed literal and was left as is.

