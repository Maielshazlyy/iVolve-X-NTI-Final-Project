# GitHub Actions CI

This guide covers the three independent workflows in `.github/workflows/`. Each workflow builds and scans one service image, publishes successful `main` builds to ECR with an immutable commit-SHA tag, and updates only that service's Kubernetes image reference in Git. Argo CD handles deployment after the Git change; no GitHub Actions workflow deploys directly to EKS.

## Workflow

| Workflow | Trigger scope | What it does |
|---|---|---|
| [`workflows/frontend-ci.yml`](workflows/frontend-ci.yml) | Changes under `app/frontend/` or this workflow file | Builds and scans `frontend`, pushes it to ECR on `main`, and updates `kubernetes/base/frontend.yaml`. |
| [`workflows/auth-service-ci.yml`](workflows/auth-service-ci.yml) | Changes under `app/auth-service/` or this workflow file | Builds and scans `auth-service`, pushes it to ECR on `main`, and updates `kubernetes/base/auth-service.yaml`. |
| [`workflows/roadmap-service-ci.yml`](workflows/roadmap-service-ci.yml) | Changes under `app/roadmap-service/` or this workflow file | Builds and scans `roadmap-service`, pushes it to ECR on `main`, and updates `kubernetes/base/roadmap-service.yaml`. |

Open the corresponding [Frontend CI run page](https://github.com/Maielshazlyy/iVolve-X-NTI-Final-Project/actions/workflows/frontend-ci.yml), [Auth Service CI run page](https://github.com/Maielshazlyy/iVolve-X-NTI-Final-Project/actions/workflows/auth-service-ci.yml), or [Roadmap Service CI run page](https://github.com/Maielshazlyy/iVolve-X-NTI-Final-Project/actions/workflows/roadmap-service-ci.yml) to inspect runs for each service separately.

Each workflow runs on matching pull requests and pushes to `main`; each can also be started manually with `workflow_dispatch`. Pull requests build and scan only: they do not use AWS credentials or push images. A successful `main` run authenticates to ECR, publishes an image tagged with the commit SHA and run attempt, and commits the matching single-service manifest update. Trivy fails the run for HIGH or CRITICAL findings that are not ignored as unfixed.

Argo CD detects the updated Git manifests and syncs `kubernetes/overlays/dev` to the `ivolve` namespace. Check sync/health from Argo CD; use `kubectl get pods -n ivolve` to verify runtime state.

## Required GitHub repository secrets

Configure these under **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key for the existing CI IAM user. |
| `AWS_SECRET_ACCESS_KEY` | Secret key for that user. |

Terraform limits the user to push images to the three project ECR repositories. The AWS Organizations policy blocks GitHub OIDC provider creation in this account, so this implementation uses the existing access-key based identity. Rotate credentials if they were exposed; never put them in a workflow file.

Application database/session secrets are created in the Kubernetes cluster once by an administrator and are not consumed by this CI workflow. See [`../kubernetes/README.md`](../kubernetes/README.md).

## Verify a run

In GitHub, open **Actions** and choose the workflow for the service you changed. A successful `main` run should show that service's image build and scan, its ECR push, and a commit updating only its manifest. Argo CD should then report the `ivolve-dev` Application as synced and healthy.

## Permissions and behavior

Each workflow uses `contents: write` so it can commit its image reference. It does not need an EKS deployment identity, Kubernetes API access, self-hosted runner, or Jenkins. A change to one service triggers only its workflow; image tags remain immutable and identify the source commit and run attempt.
