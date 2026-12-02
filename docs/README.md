# Architecture, Evidence, and Demo

This guide presents the branded architecture image, project walkthrough videos, and evidence captures. The current delivery model uses GitHub Actions for CI and Argo CD for CD; Jenkins and its Jenkins-specific Ansible host configuration were removed from the project.

## Architecture diagram

![iVolve architecture with GitHub Actions CI and Argo CD CD](images/ivolve-platform-architecture.png)

- Editable vector diagram: [`images/ivolve-platform-architecture.svg`](images/ivolve-platform-architecture.svg).
- PNG used by the repository README and presentations: [`images/ivolve-platform-architecture.png`](images/ivolve-platform-architecture.png).
- Pillow source: [`images/render_architecture.py`](images/render_architecture.py). From the repository root, run `python docs/images/render_architecture.py` to regenerate the PNG from the editable source. This command requires Python and Pillow.

The diagram shows GitHub Actions building and scanning images, publishing to ECR, committing new immutable image references, and Argo CD syncing Git manifests to EKS. Terraform provisions the AWS network, EKS, ECR, IAM, and S3 state. EKS runs the frontend, APIs, and persistent MySQL database; the AWS Load Balancer Controller exposes the frontend through an ALB.

## Demo videos

The silent video set is designed for GitHub/portfolio and LinkedIn. It uses the iVolve and NTI branding plus technology and AWS logos, with animated process graphics. The CI scene now shows three separate service workflows: Frontend, Auth Service, and Roadmap Service. Captions are available as separate sidecar files; clean versions have no transcript panels or captions.

| Use | Video | Cover | Captions |
|---|---|---|---|
| GitHub / portfolio | [`demo/ivolve-devops-explainer.mp4`](demo/ivolve-devops-explainer.mp4) | [`demo/ivolve-devops-explainer-cover.png`](demo/ivolve-devops-explainer-cover.png) | [`demo/ivolve-devops-explainer.srt`](demo/ivolve-devops-explainer.srt) |
| LinkedIn | [`demo/ivolve-devops-linkedin.mp4`](demo/ivolve-devops-linkedin.mp4) | [`demo/ivolve-devops-linkedin-cover.png`](demo/ivolve-devops-linkedin-cover.png) | [`demo/ivolve-devops-linkedin.srt`](demo/ivolve-devops-linkedin.srt) |
| GitHub / portfolio, clean | [`demo/ivolve-devops-explainer-no-captions.mp4`](demo/ivolve-devops-explainer-no-captions.mp4) | [`demo/ivolve-devops-explainer-no-captions-cover.png`](demo/ivolve-devops-explainer-no-captions-cover.png) | None |
| LinkedIn, clean | [`demo/ivolve-devops-linkedin-no-captions.mp4`](demo/ivolve-devops-linkedin-no-captions.mp4) | [`demo/ivolve-devops-linkedin-no-captions-cover.png`](demo/ivolve-devops-linkedin-no-captions-cover.png) | None |

The videos explain the application and Docker Compose, Terraform, GitHub Actions CI, Trivy, ECR, Argo CD, EKS workloads, persistent MySQL storage, and the public ALB. The CI portion explicitly presents three independent workflows: Frontend CI, Auth Service CI, and Roadmap Service CI. The cover in the repository README links to the updated MP4 file.

## Evidence screenshots

These captures document the local stack, the Argo CD handoff, and the EKS application. The former single-workflow CI screenshot has been removed because it did not represent the three independent service workflows. See the [GitHub Actions guide](../.github/README.md) for all three workflow definitions and their separate GitHub run pages. Older Jenkins and direct GitHub Actions-to-EKS deployment screenshots are omitted because the current design uses GitHub Actions CI plus Argo CD CD.

<details>
<summary>Docker Compose started the local services</summary>

![Docker Compose build and local services](images/evidence/docker-compose-started.png)

</details>

<details>
<summary>Argo CD synced the Git revision and reported the application healthy</summary>

![Argo CD application showing Healthy, Synced, and a successful sync](images/evidence/argocd-healthy-synced.png)

</details>

<details>
<summary>EKS nodes, workloads, persistent storage, and Ingress</summary>

![EKS verification showing ready nodes, services, MySQL persistence, and ALB Ingress](images/evidence/eks-workloads-healthy.png)

</details>

<details>
<summary>Application served through the AWS ALB</summary>

![IVOLVE roadmap application served through the ALB](images/evidence/application-live-on-alb.png)

</details>

Logo license information for the project visuals is in [`demo/assets/SIMPLE-ICONS-LICENSE.md`](demo/assets/SIMPLE-ICONS-LICENSE.md).
