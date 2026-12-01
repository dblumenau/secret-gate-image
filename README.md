# secret-gate-image

Prebuilt image for the merge request secret gate: `node:24-alpine` (pinned by digest) with `git`, `curl`, `jq`, `@anthropic-ai/claude-code` and `gitleaks` (SHA-256 checked) installed.

Published as `ghcr.io/dblumenau/secret-gate`, linux/amd64, tagged by Claude Code version (`2.1.332`) and commit SHA. Pin the digest in CI, not the tag.

The image holds no secrets and no tokens; the gate job gets its credentials from CI variables at run time.

## Bump a version

1. Edit the `ARG` defaults in `Dockerfile` (`CLAUDE_CODE_VERSION`, or `GITLEAKS_VERSION` together with `GITLEAKS_SHA256` from the release's `checksums.txt`). To change the base, replace the `node:24-alpine@sha256:` digest.
2. Update the same version tag in `.github/workflows/build.yml` (`CLAUDE_CODE_VERSION`).
3. Push to `main`. The workflow builds and pushes; copy the digest from the run summary into the gate's `image:` line.
