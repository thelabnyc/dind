# AGENTS.md

Builds an Ubuntu-based **Docker-in-Docker (dind)** image bundling Python 3, `uv`, common Python utilities, Docker (client + daemon), the Docker Compose plugin, and Git, used as a GitLab CI runner image.

## Build

Defaults for `BASE_IMAGE`, `UBUNTU_VERSION`, and `DOCKER_VERSION` live in `mise.toml` (locally) and `.gitlab-ci.yml` (CI matrix):

```bash
# Local build (runs ./bin/build.sh with mise.toml env vars)
mise run build
```

`bin/build.sh` reads `BASE_IMAGE`, `UBUNTU_VERSION`, `DOCKER_VERSION`, and optional `OUTPUT_TAG_NAME` / `TAG_SUFFIX` / `ARCH` from the environment and runs `docker build`.

## CI/CD & Dependencies

- `.gitlab-ci.yml` builds native `amd64` and `arm64` images per Ubuntu matrix variant and publishes multi-arch manifests (`bin/push-manifest.sh`) on the default branch to both the GitLab Container Registry and Docker Hub (`thelab/dind`). MR builds append `-mr<IID>` and do not push.
- Renovate updates pinned `sha256` base image digests via custom regex managers in `renovate.json` (major Ubuntu version bumps are disabled).
- Pre-commit hooks are configured in `.pre-commit-config.yaml`.
