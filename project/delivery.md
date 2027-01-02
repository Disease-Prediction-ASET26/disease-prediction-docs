# Provisioning and delivery

Infrastructure, cluster configuration, and application images have different owners. This page
explains the path from a reviewed change to a running service. Use the owning repository for setup,
commands, and rollback.

## Provision and configure

```mermaid
flowchart LR
  Infra[Infrastructure repository] -->|Reviewed Terraform plan| OCI[Oracle resources]
  State[(Private versioned state bucket)] --- Infra
  GitOps[GitOps repository] -->|Separate Helmfile bootstrap| OracleArgo[Oracle Argo CD]
  GitOps -->|Separate Helmfile bootstrap| ProxmoxArgo[Proxmox Argo CD]
  OracleArgo -->|Sync declared resources| Oracle[Oracle K3s]
  ProxmoxArgo -->|Sync declared resources| Proxmox[Proxmox K3s]
```

The Terraform state bucket is created separately from the resources it tracks. Host configuration
and Argo CD bootstrap have explicit procedures. Adding a file to a cluster folder does not by itself
apply it. Argo CD syncs the paths declared by its Applications. The root Applications use
self-healing with pruning disabled; removing a manifest from Git does not automatically delete the
live resource.

## Build and promote

```mermaid
flowchart LR
  Feature[Feature pull request] -->|Required checks| Develop[develop]
  Develop -->|Selected checks and image inputs| CI[Application and shared CI]
  CI -->|Build, scan, and publish| Registry[GHCR image with tag and digest]
  Registry -->|Validated image-update pull request| Config[GitOps main]
  Config -->|Argo CD sync| Dev[Dev workload]
  Develop -->|Promotion pull request and full checks| Main[main]
  Main -->|Release-worthy change| ProdImage[Production image]
  ProdImage -->|Validated GitOps update| Prod[Production workload]
```

On `develop`, workflow validation and secret scanning always run. Other jobs are selected by changed
paths. Pull requests into `main` and pushes to `main` run all configured checks. Conventional
Commits determine release versions. Documentation-only commits do not create a new production image.

Published images use readable version tags and immutable digests. Deployment updates pass the GitOps
checks before merging. A failed update stays open for inspection. Argo CD then syncs the matching
environment.

## Model release boundary

The prediction service's base image and deployable model runtime are separate. Training runs on a
workstation in the pinned environment. The runtime workflow packages a reviewed classifier and
pinned parser assets; it does not train a model. Dev and production have separate classifier release
pins.

## Practical guides

- [Infrastructure](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra/tree/main/docs):
  setup, preview, apply, modify, and destroy.
- [Shared CI](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/docs):
  checks, versions, registry behavior, and image updates.
- [Prediction service](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs):
  training, model review, and runtime publication.
- [GitOps](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs):
  cluster bootstrap, rollout, rollback, secrets, backup, and recovery.
- [Docker](https://github.com/Disease-Prediction-ASET26/disease-prediction-docker/tree/main/docs):
  local profiles and image checks.
