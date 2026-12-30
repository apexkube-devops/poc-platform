# poc-platform

Shared GitHub Actions workflows for proof-of-concept apps in `apexkube-devops`.
Each POC repo (made from [`poc-template`](https://github.com/apexkube-devops/poc-template))
calls these instead of carrying its own copy, so a pipeline fix lands everywhere when
the `v1` tag moves.

The design and the decisions behind it are in [docs/PLAN.md](docs/PLAN.md).

| Workflow | Runs on | Does |
|---|---|---|
| `ci.yml` | GitHub-hosted | venv install, ruff, mypy, pytest; on PRs also builds the image without pushing |
| `build-deploy.yml` | GitHub-hosted, then `k8s-deploy` (in-cluster) | builds and pushes `ghcr.io/<owner>/<repo>:<sha12>`, renders `deploy/` with Kustomize, applies it to the app's namespace, waits for the rollout, checks `/healthz` |

## Using it

```yaml
# .github/workflows/pipeline.yml in a POC repo
name: pipeline
on:
  push: { branches: [main] }
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  ci:
    uses: apexkube-devops/poc-platform/.github/workflows/ci.yml@v1
  deploy:
    needs: ci
    if: github.ref == 'refs/heads/main' && vars.APP_NAME != ''
    permissions: { contents: read, packages: write }
    uses: apexkube-devops/poc-platform/.github/workflows/build-deploy.yml@v1
    secrets: inherit
```

The deploy job needs the repo to be onboarded (the `onboard-app` workflow in
`apexkube-devops/platform-admin`), which sets `KUBE_TOKEN`, `KUBE_CA`,
`KUBE_NAMESPACE`, `APP_NAME` and `APP_HOSTNAME`. Until then the caller skips it.

## What `build-deploy.yml` expects from the app repo

- A `Dockerfile` at the root. The app listens on **8080**, answers `GET /healthz`,
  runs as a numeric non-root user, and has `python` on the path (the health check uses it).
- `deploy/kustomization.yaml` with resources named `app` (Deployment, Service,
  HTTPRoute) and the image written as `app-image`. The workflow adds a throwaway
  overlay that sets the real image, the hostname, app labels and, when the
  `vault-secret` component is on, the Vault role and path.
- No `namespace:` fields. The deploy token only works in the app's own namespace,
  and the workflow refuses rendered manifests that set one.

Rules kept from the original homelab pipeline: deploys only from `main`, never from
pull requests; builds never run on the in-cluster runner; the deploy token only
lives in the runner's temp kubeconfig; one deploy at a time per repo.

## Rolling back

Revert the commit and push (preferred), or run the caller's workflow by hand with
the `ref` input set to an older commit if the caller passes it through.

## Versioning

- `v1.x.y` tags for each release, and a moving `v1` tag that callers use.
- Breaking changes (new required inputs, renamed resources) go to `v2`.
- Third-party actions are pinned to commit SHAs; Dependabot proposes updates.
