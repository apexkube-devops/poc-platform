# POC starter template plan

Approved Dec 30, 2026. Built Dec 30 to Jan 1: milestones 1 to 7 are done, and `poc-web` is the first real POC on the template. Still open: removing `poc-hello`, and testing a rollback and a secret delivered by the Vault Secrets Operator.

This is the plan as approved, with what changed during the build marked in place and collected in section 15.

## 1. Goal

Start a new proof-of-concept and have it running on the homelab cluster at `http://<app>.lab.apexkube.xyz/` within minutes, with GitHub Actions driving every step: lint, tests, image build, push and deploy. A new POC should need no copy-pasting from other repos and no hand edits to pipeline files.

Success looks like this:

- Click **Use this template**, ask for onboarding, push to `main`, and the app is live.
- Pipeline fixes are made once and every POC picks them up.
- The same repo runs locally in a Python virtual environment with one command.

## 2. What exists today

**A working deploy path already exists.** It's documented in `woodez-ansible/infra-test-setup` (`dev-howto-k8s.md`):

- **Build:** a GitHub-hosted runner builds `ghcr.io/<owner>/<repo>:<12-char sha>` for linux/amd64 with a GHA build cache.
- **Deploy:** a second job on the in-cluster runner (`runs-on: k8s-deploy`, Actions Runner Controller, max 2 runners) swaps `__APP__`, `__IMAGE__` and `__HOST__` in `k8s/*.yaml` with `sed`, then runs `kubectl apply` and `rollout status`. Deploys only from `main`.
- **Onboarding:** an admin runs `playbooks/k8s/app-onboard.yml -e app=<name> -e repo=<owner>/<repo>`. It makes the namespace, quota (1/2 CPU, 1/2 GiB, 10 pods), a namespace-scoped deploy token and a GHCR pull secret, and sets the repo's `KUBE_TOKEN`, `KUBE_CA`, `KUBE_NAMESPACE`, `APP_NAME` and `APP_HOSTNAME`. `app-offboard.yml` removes it.
- **Traffic:** Envoy Gateway, Gateway `public` at 192.168.2.240, one `HTTPRoute` per app. Plain HTTP on the LAN only.
- **Container rules:** listen on 8080, answer `GET /healthz`, run as numeric UID 10001, amd64. Namespaces enforce Pod Security `baseline` and warn on `restricted`.
- **Secrets:** Vault on vault01. Pods in namespace `<ns>` can log in with their service account and read `secret/k8s/<ns>/*`. No injector or Secrets Operator was installed before this plan.

**The POCs this is for** are almost all Python 3.13 (FastAPI, Django or plain scripts), several call a local Ollama server, and some run on a schedule. None used the cluster pipeline before.

**Two things the template fixes rather than carries forward:**

- The in-cluster runner is registered to the `woodez` org only. POCs live in `apexkube-devops`, so that org needs its own runner before its repos can deploy. Section 9 lists the changes.
- Editing YAML with `sed` is fragile: an older pipeline's `sed` step once duplicated a line into every line of a manifest. The template sets the image with Kustomize instead.

## 3. Recommended approach

Two repos, both in the `apexkube-devops` org:

1. **`apexkube-devops/poc-platform`**: the shared pipeline as **reusable GitHub Actions workflows**, versioned with tags (`v1`, `v1.2.0`). It holds `ci.yml` (lint, test, build check), `build-push.yml` and `deploy.yml`.
2. **`apexkube-devops/poc-template`**: a **GitHub template repository** with the app skeleton, Kustomize manifests and a short caller workflow that just calls `poc-platform`'s workflows.

Why this pick:

- **GitHub template repo over cookiecutter or copier.** It's one click in GitHub, needs nothing installed, and fits “GitHub Actions drives everything”. The usual weakness of template repos is that copies never get updates. Reusable workflows solve that for the part that matters most, the pipeline: bump `@v1` once and every POC gets the fix.
- **Copier stays an option for later** if you want several flavours (API, Django, job) with prompts. I'd skip it for v1.
- **Kustomize over Helm.** It's built into `kubectl`, works with the namespace-scoped deploy token, needs no chart repo, and replaces the `sed` placeholders with `kustomize edit set image`. Helm adds templating that a single-app POC doesn't need.

The caller workflow in each POC would be about this short:

```yaml
name: pipeline
on:
  push: { branches: [main] }
  pull_request:
  workflow_dispatch:
jobs:
  ci:
    uses: apexkube-devops/poc-platform/.github/workflows/ci.yml@v1
  deploy:
    needs: ci
    if: github.ref == 'refs/heads/main'
    uses: apexkube-devops/poc-platform/.github/workflows/build-deploy.yml@v1
    secrets: inherit
```

## 4. Repo layout

```
poc-template/
├── .github/
│   ├── workflows/pipeline.yml      # thin caller (above)
│   ├── workflows/init.yml          # one-time: renames the package to the repo name, opens a PR
│   └── dependabot.yml              # pip, docker, github-actions
├── src/app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI app: /, /healthz, /version
│   ├── config.py                   # pydantic-settings: env vars and .env
│   └── static/                     # simple HTML/JS page, served by FastAPI at /
├── tests/
│   └── test_health.py
├── deploy/
│   ├── base/                       # Deployment, Service, HTTPRoute, kustomization.yaml
│   └── components/                 # opt-in: cronjob, pvc, configmap, vault-secret
├── Dockerfile                      # multi-stage, python:3.13-slim, USER 10001, :8080
├── compose.yaml                    # local run; optional Ollama profile
├── pyproject.toml                  # deps, ruff, mypy, pytest config
├── requirements.lock               # pinned deps for the image
├── Makefile                        # venv, install, run, test, lint, image
├── .env.example
├── CLAUDE.md                       # conventions for Claude sessions working in the repo
└── README.md                       # how to start a POC from this template
```

## 5. Stack defaults

- **Python 3.13**, `src/` layout, `pyproject.toml`. Matches `fi-agent`.
- **FastAPI + uvicorn** as the web server, with `/healthz` and `/version` built in so probes work from day one.
- **Front end:** a simple HTML/JS page in `static/`, served by the same container at `/`. On by default, with no Node build step.
- **Config** through `pydantic-settings`: environment variables, then `.env` locally. In the cluster, secrets arrive as environment variables from a Secret that the Vault Secrets Operator keeps in sync, so the app has no Vault code.
- **LLM:** `OLLAMA_HOST` and `OLLAMA_MODEL` settings ready to use, defaulting to your Ollama box. Namespaces have no NetworkPolicy, so pods should reach it, but I haven't tested that yet.
- **Tooling:** ruff (lint and format), mypy, pytest with coverage.

## 6. Container build

- Multi-stage Dockerfile: install the pinned requirements into a venv in a builder stage, copy only the venv and `src/` into the final `python:3.13-slim` image.
- `USER 10001`, port 8080, `ARG APP_VERSION` passed in as the commit SHA so `/version` shows what's running.
- `.dockerignore` keeps `.venv`, tests and `.env` out of the image.
- linux/amd64 only, to match the nodes.

## 7. CI/CD in GitHub Actions

All in `poc-platform`, called from each POC:

| When | Job | Runs on | Does |
| --- | --- | --- | --- |
| Every PR and push | `lint-test` | ubuntu-latest | venv, install, ruff, mypy, pytest |
| Every PR | `build-check` | ubuntu-latest | builds the image without pushing; optional Trivy scan for critical CVEs |
| Push to `main` | `build-push` | ubuntu-latest | builds and pushes `ghcr.io/<owner>/<repo>:<sha12>`, same as today |
| Push to `main` | `deploy` | `k8s-deploy` | `kustomize edit set image`, `kubectl apply -k`, `rollout status`, then a `/healthz` check through the Service |
| Manual | `workflow_dispatch` |  | redeploy, or deploy an older SHA as a rollback |

Kept from today: deploys only from `main`, never from PRs; the deploy token only lives in the runner's temp kubeconfig; builds never run on the in-cluster runner; one deploy at a time per repo.

Added: third-party actions pinned to commit SHAs, a run summary with the image and URL, and Dependabot to keep actions and base images current.

## 8. Kubernetes deploy

Fitted to what the cluster already enforces:

- **Base:** Deployment (2 replicas, probes on `/healthz`, 50m–500m CPU and 64–256 MiB, non-root, no privilege escalation, all capabilities dropped), Service on port 80, HTTPRoute on Gateway `public` with host `<app>.lab.apexkube.xyz` (public DNS `*.lab.apexkube.xyz` points at the Gateway, so POCs answer on the LAN only). No `namespace:` fields, so the deploy token's limits hold.
- **Components you switch on in `kustomization.yaml`:**
  - `vault-secret`: a `VaultAuth` and a `VaultStaticSecret` for the Vault Secrets Operator (section 10).
  - `cronjob`: for scheduled POCs like `fi-agent`, so they stop depending on your Mac staying awake.
  - `pvc`: `local-path` storage, for a cache or a small SQLite file (single node, not backed up).
  - `configmap`: non-secret settings.
- **Image and names** come from the onboarding variables (`APP_NAME`, `APP_HOSTNAME`), so nobody edits manifests to rename an app.

## 9. Changes for the apexkube-devops org

The POCs, `poc-template` and `poc-platform` all live in `apexkube-devops`. The cluster's Gateway, Vault and namespace setup work the same for any org, so the changes are in GitHub settings and the infra repo:

| Area | Change | Where |
| --- | --- | --- |
| Deploy runner | A second ARC runner scale set with `githubConfigUrl: https://github.com/apexkube-devops`, its own Helm release name and its own namespace (`arc-runners-apexkube-devops`), and the scale set still named `k8s-deploy` so workflows keep `runs-on: k8s-deploy`. The `woodez` set stays as it is. | `65-cicd.yml`, `arc-runner-values.yaml.j2`, `vars.yml` (a list of orgs in place of one `github_org`) |
| Runner login | Install the ARC GitHub App the `woodez` runner already uses on `apexkube-devops`, and store that installation ID. The App's settings must allow installs on any account. | GitHub org settings, Ansible vault |
| Runner group | The org's `Default` group, since GitHub Free has no custom runner groups. Public repos must be allowed on it if any POC is public. | `65-cicd.yml` creates a custom group today; for this org it uses `Default` |
| Runner capacity | 2 runners per org, 4 in total; each runner pod requests 250m CPU and 256 MiB | `arc_max_runners` |
| Images | `ghcr.io/apexkube-devops/<repo>:<sha12>`. The org must let members create packages. The cluster's pull secret uses an org member's read:packages token. | org Packages settings |
| Onboarding | Done by the `onboard-app` workflow (below) for repos in `apexkube-devops`, in place of running `app-onboard.yml` from your Mac. | `apexkube-devops/platform-admin`; `dev-howto-k8s.md` gets a section on it |
| Shared workflows | `poc-platform` is public, so POC repos call its workflows with no extra setting. It holds no secrets. | `poc-platform` settings |
| Actions minutes | Public repos build on GitHub-hosted runners at no cost. The private `platform-admin` repo runs on its own in-cluster runner, which uses no minutes. | org billing |
| Claude access | No `apexkube-devops` repos are visible to Claude yet, so the Claude GitHub App needs installing on the org before the build starts | org settings |

The org settings and app installs are yours to do. The infra repo changes can go in as one PR for your review. They are milestone 3 and must land before the first deploy in milestone 5; milestones 1 and 2 don't depend on them.

Decided on Dec 30: the org is on GitHub Free, the new runner reuses the existing ARC GitHub App, and existing POCs stay in their current orgs. Only new POCs start in `apexkube-devops`.

**Public POC repos:** the deploy job runs on the in-cluster runner only for pushes to `main`, never for pull requests. The org setting that makes fork pull requests wait for approval before any workflow runs stays on.

### Onboarding workflow

A manual `onboard-app` workflow replaces running `app-onboard.yml` from your Mac. You open **Actions → onboard-app → Run workflow** in `apexkube-devops/platform-admin` and type the app name and repo. It runs these steps:

1. Checks the inputs with the playbook's rules: lowercase, at most 32 characters, not a system namespace, repo in `apexkube-devops`.
2. Creates the namespace, quota, LimitRange, deployer ServiceAccount, RoleBinding and GHCR pull secret.
3. Creates the Vault Kubernetes role `<app>` and policy `k8s-<app>`, so the Vault Secrets Operator can read `secret/k8s/<app>/*`.
4. Sets `KUBE_TOKEN`, `KUBE_CA`, `KUBE_NAMESPACE`, `APP_NAME` and `APP_HOSTNAME` on the app's repo.
5. Checks that the deploy token works in its own namespace and nowhere else, then writes the app's URL to the run summary.

An `offboard-app` workflow undoes all of it. This workflow holds the most power in the setup, so it is fenced in:

- **Private repo:** `apexkube-devops/platform-admin`, with write access for you only. Anyone with write access can start a manual run.
- **Its own runner:** a second ARC scale set registered to that one repo, not to the org. On GitHub Free, every org-level runner is open to every repo in the org, public POCs included.
- **No cluster-admin:** the runner's ServiceAccount gets a ClusterRole limited to onboarding: namespaces, quotas, LimitRanges, ServiceAccounts, Secrets, and RoleBindings to the `edit` role only. The workflow refuses system namespace names; a ValidatingAdmissionPolicy can enforce that in the cluster too.
- **GitHub access:** a small GitHub App on `apexkube-devops` with write access to repo Actions secrets and variables only. Each run gets a short-lived token from it; no personal access token is stored.
- **Vault access:** GitHub OIDC login to Vault's `jwt` method, the pattern already used for Vault admin workflows, with a role bound to `platform-admin` on `main`. Its policy writes only `auth/kubernetes/role/*` and `sys/policies/acl/k8s-*`, and reads the GHCR pull token.
- **Remaining risk:** a policy named `k8s-<anything>` could still grant wide reads, so the workflow writes the policy text from a fixed template and never from an input.

## 10. Secrets

- **Local:** `.env` (git-ignored), with `.env.example` listing every setting.
- **Cluster:** the Vault Secrets Operator copies `secret/k8s/<app>/app` into a Kubernetes Secret named `<app>-secrets`. The app's `vault-secret` component holds the `VaultAuth` (Kubernetes login, Vault role `<app>`) and the `VaultStaticSecret`, which refreshes every 5 minutes and restarts the Deployment when a value changes. The Deployment reads the Secret with `envFrom`.
- **Adding a secret:** `vault kv put secret/k8s/<app>/app KEY=value` from your Mac, as today.
- **Pipeline:** only `KUBE_TOKEN` and `KUBE_CA` live in GitHub. No app secrets.
- **Infra changes:** install the `vault-secrets-operator` Helm chart (in `60-addons.yml`), with a default `VaultConnection` to `https://192.168.2.128:8200` that trusts Vault's CA. An aggregate-to-edit ClusterRole lets each app's deploy token create `VaultAuth` and `VaultStaticSecret` in its own namespace, as `gateway-routes-edit` does for routes. The onboarding workflow makes each namespace's Vault role and policy.
- **Security notes:** synced values sit in a Kubernetes Secret, so anything that can read Secrets in that namespace sees them, the deploy token included. Each Vault role reads only its own `secret/k8s/<app>/*`. I haven't checked whether etcd encrypts Secrets at rest on this cluster.

## 11. Local development

```
make venv      # python3.13 -m venv .venv, never the system Python
make install   # .venv/bin/pip install -e .[dev]
make run       # uvicorn with reload on :8080
make test      # ruff, mypy, pytest
make image     # docker build, then run it on :8080
```

`compose.yaml` runs the same image locally, with an optional `ollama` profile when you're away from the Ollama box.

## 12. Starting a new POC

1. **Use this template** on `apexkube-devops/poc-template` and name the repo. If its Actions runs never start, check that the org's Actions policy includes the new repo.
2. Run **Actions → init → Run workflow** once. It renames the package and README to the repo name and commits the change. (It also runs on the first push to `main`; GitHub runs no workflow for the commit that creates the repo.)
3. Run **onboard-app** in `apexkube-devops/platform-admin` with the app name and repo. The app is published at `http://<app>.lab.apexkube.xyz/`.
4. If the app needs secrets, put them in Vault at `secret/k8s/<app>/app` and switch on the `vault-secret` component.
5. Push to `main`. The pipeline builds, deploys and posts the URL in the run summary.
6. When the POC is done, run **offboard-app** and archive the repo.

## 13. Build milestones

1. **Platform workflows:** `apexkube-devops/poc-platform` with `ci.yml` and `build-deploy.yml`, tagged `v1`. *Done; now at `v1.0.1`.*
2. **Template skeleton:** FastAPI app with its web page, Dockerfile, Makefile, tests, Kustomize base, caller workflow. Local run and CI green. *Done.*
3. **Cluster and org setup:** one infra repo PR for the `apexkube-devops` deploy runner, the admin runner, the Vault Secrets Operator and the RBAC changes. The GitHub App installs and org settings are yours. *Done (infra #39 and #40).*
4. **Onboarding workflows:** `platform-admin` with `onboard-app` and `offboard-app`, tested on a throwaway app, `poc-hello`. *onboard-app done and tested; offboard-app not run yet.*
5. **First deploy:** `poc-hello` from push to live, a rollback, and a secret delivered by the operator. *Push to live done at `poc-hello.lab.apexkube.xyz`; rollback and operator secret not tested yet.*
6. **More components:** CronJob and PVC, each tested on `poc-hello`. *Done.*
7. **Port one real POC** to the template as proof. You'll pick which one later. *Done: `poc-web`, a new site styled like apexkube.xyz.*
8. **Docs and polish:** README, `CLAUDE.md`, `init` workflow, Dependabot. Remove `poc-hello`. *init and Dependabot fixed; this plan updated; removing `poc-hello` waits on your go-ahead.*

Each milestone would be its own PR for you to review.

## 14. Decisions and open questions

| Topic | Decision (Dec 30) |
| --- | --- |
| GitHub org | `apexkube-devops`, on GitHub Free |
| Deploy runner login | Reuse the ARC GitHub App the `woodez` runner uses |
| Existing POCs | Stay in their current orgs |
| Onboarding | Manual `onboard-app` GitHub Actions workflow |
| Secrets | Vault Secrets Operator |
| Default app shape | API plus a simple web page |
| HTTPS | Plain HTTP on the LAN for now |
| Hostnames | `<app>.lab.apexkube.xyz`; public DNS `*.lab` points at the Gateway, so POCs answer on the LAN only (Jan 1) |
| Repo names | `poc-template` and `poc-platform`, public |
| First real POC | `poc-web` (Jan 1) |

## 15. What changed during the build

- **Kustomize overlay:** the CI overlay sits beside `deploy/` (`deploy-ci/`), because Kustomize rejects an overlay whose base is one of its parent folders.
- **Runner namespaces:** each org's `k8s-deploy` scale set needs its own namespace, because the chart names its ServiceAccount and Roles after the scale set name.
- **Onboarder token:** `create-github-app-token` can't request a Variables permission by name, so the token takes the onboarder App's own permissions, still limited to the one repo.
- **Org secrets:** on GitHub Free a private repo can't read org-level secrets, so `ONBOARDER_APP_ID` and `ONBOARDER_APP_PRIVATE_KEY` live on `platform-admin` itself.
- **First commit:** GitHub runs no workflow for the commit that creates a repo from a template, so `init` runs on the first push or by hand.
- **Dependabot:** ignores minor and major `python` image bumps; POCs stay on 3.13 until moved on purpose.
- **Hostnames:** `<app>.lab.apexkube.xyz`, set by onboarding. The domain is an onboarding choice, so a public domain can be added later.
