# Workflows

[![Lint](https://github.com/jose-mclanghlin/workflows/actions/workflows/lint.yaml/badge.svg)](https://github.com/jose-mclanghlin/workflows/actions/workflows/lint.yaml)
[![Release](https://img.shields.io/github/v/release/jose-mclanghlin/workflows)](https://github.com/jose-mclanghlin/workflows/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-reusable-2088FF?logo=githubactions&logoColor=white)
![AWS ECR](https://img.shields.io/badge/AWS-ECR-FF9900?logo=amazonwebservices&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)

**One set of reusable GitHub Actions workflows that every service pipeline calls.**
A service repository does not copy CI/CD code. It chains five versioned workflows
from this repository: quality, security, build, deploy and notify. One change here
reaches every service at its next version bump.

The workflows are modeled on a platform that runs dozens of Go, Node.js and Python
services on Kubernetes, with images in Amazon ECR and deployments driven by Argo CD
through a GitOps repository. Deployments target the Helm charts in
[borneo](https://github.com/jose-mclanghlin/borneo). All names, registry paths and
account IDs are placeholders.

## Contents

- [Highlights](#highlights)
- [Pipeline](#pipeline)
- [Repository layout](#repository-layout)
- [Use the workflows](#use-the-workflows)
- [Workflow reference](#workflow-reference)
- [Secrets](#secrets)
- [CI and releases](#ci-and-releases)
- [Design decisions](#design-decisions)
- [License](#license)

## Highlights

| Area | What the workflows do |
| --- | --- |
| **Reuse** | Every workflow is a `workflow_call`. A service pipeline is about 40 lines of YAML. |
| **Multi-language quality** | One `language` input switches linting between Go, Node.js (npm or pnpm) and Python. |
| **Security** | Gitleaks, OWASP Dependency-Check, a Trivy filesystem scan and a Trivy image scan on every run. |
| **Scan before push** | The image is built and scanned in one job. Only then does a second job push it to ECR. |
| **Arm64 builds** | Images build natively on `ubuntu-24.04-arm` by default, with the GitHub Actions layer cache. |
| **Keyless AWS auth** | Branches can push to ECR through an IAM role assumed via OIDC, with no long-lived keys. |
| **GitOps** | Deploys write the new image into the GitOps repository; Argo CD syncs it to the cluster. |
| **Safe prod** | Dev and QA deploy by direct commit. Prod deploys through a pull request that needs review. |
| **One report** | A summary table in the run page counts critical, high and medium findings per scanner. |
| **Versioned** | semantic-release tags every change, so services pin a version and upgrade on purpose. |

## Pipeline

```mermaid
flowchart LR
    Q[quality.yaml<br/>linters + SonarQube] --> S[security.yaml<br/>Gitleaks, OWASP, Trivy fs]
    S --> B[build.yaml<br/>build, Trivy image scan, push]
    B --> D[deploy.yaml<br/>update GitOps repo]
    S -. JSON reports .-> N[notify.yaml<br/>summary table]
    B -. JSON report .-> N
    D --> G[(GitOps repo)] --> A[Argo CD] --> K[Kubernetes]
    B --> E[(Amazon ECR)]
```

## Repository layout

```text
.github/
├── CODEOWNERS
├── actionlint.yaml        # actionlint configuration
└── workflows/
    ├── quality.yaml       # reusable: linters, unit/integration test stages, SonarQube
    ├── security.yaml      # reusable: Gitleaks, OWASP Dependency-Check, Trivy filesystem
    ├── build.yaml         # reusable: Docker build, Trivy image scan, push to ECR
    ├── deploy.yaml        # reusable: write the image into the GitOps repo
    ├── notify.yaml        # reusable: security summary in the run page
    ├── lint.yaml          # this repo's CI: actionlint and markdownlint
    └── release.yaml       # this repo's releases: semantic-release
```

## Use the workflows

Add a pipeline to the service repository and pin a released version:

```yaml
# .github/workflows/pipeline.yaml in a service repository
name: Pipeline

on:
  push:
    branches: [main, qa, dev]
  pull_request:

# A called workflow never gets more permissions than its caller grants.
permissions:
  contents: read
  packages: read
  id-token: write
  security-events: write
  actions: read
  pull-requests: write

jobs:
  quality:
    uses: jose-mclanghlin/workflows/.github/workflows/quality.yaml@v1.0.0
    with:
      language: go
    secrets: inherit

  security:
    needs: quality
    uses: jose-mclanghlin/workflows/.github/workflows/security.yaml@v1.0.0
    secrets: inherit

  build:
    needs: security
    uses: jose-mclanghlin/workflows/.github/workflows/build.yaml@v1.0.0
    with:
      service-name: catalog
    secrets: inherit

  deploy:
    needs: build
    if: github.event_name == 'push'
    uses: jose-mclanghlin/workflows/.github/workflows/deploy.yaml@v1.0.0
    with:
      service-name: catalog
    secrets: inherit

  notify:
    needs: [security, build]
    if: always()
    uses: jose-mclanghlin/workflows/.github/workflows/notify.yaml@v1.0.0
```

The service repository also keeps one values file per environment in `.k8s/`
(`dev.yaml`, `qa.yaml`, `prod.yaml`). `deploy.yaml` copies the file for the target
environment into the GitOps repository and sets its first `image:` line.

| Reference | Use |
| --- | --- |
| `@vX.Y.Z` | Production pipelines. The workflow never changes under you. |
| `@main` | Trying out a change before it is released. |

## Workflow reference

### `quality.yaml`

Runs the linters for the chosen stack and a SonarQube scan with its quality gate.
Lint reports are uploaded as the `linting-reports` artifact, including an HTML summary.

| Input | Default | Description |
| --- | --- | --- |
| `language` | `go` | `go` (golangci-lint, gofmt, go vet), `node` (ESLint) or `python` (Flake8, Black, Pylint). |
| `private-repositories` | `""` | Private repositories that Go modules or packages come from. Creates a GitHub App token. |
| `node-version` | `20` | Node.js version when `language` is `node`. pnpm is used when a `pnpm-lock.yaml` exists. |

The `unit-tests` and `integration-tests` jobs are placeholders that mark where test
stages plug in. SonarQube reads its settings from `sonar-project.properties` in the
service repository.

### `security.yaml`

| Job | Tool | Report artifacts |
| --- | --- | --- |
| `secret-scan` | Gitleaks over the full git history | `gitleaks-report` |
| `owasp-scan` | OWASP Dependency-Check, database cached between runs | `owasp-report`, `owasp-report-json` |
| `trivy-scan` | Trivy filesystem scan, CRITICAL and HIGH, fixable only | `trivy-report`, `trivy-report-json` |

| Input | Default | Description |
| --- | --- | --- |
| `lockfile-pattern` | `**/go.sum` | Lockfile glob for the OWASP cache key, such as `**/package-lock.json`. |

The scanners report and do not fail the pipeline. `notify.yaml` turns their JSON
output into the summary table.

### `build.yaml`

Two jobs. `docker-build` builds the image on the configured runner, scans it with
Trivy and saves it as an artifact. `push-to-ecr` loads that exact image and pushes it.

| Input | Default | Description |
| --- | --- | --- |
| `service-name` | required | ECR repository name, such as `catalog`. |
| `runner` | `ubuntu-24.04-arm` | Runner for the build job. |
| `platform` | `linux/arm64` | Docker target platform. |
| `dockerfile-path` | `./Dockerfile` | Dockerfile to build. The build context is the repository root. |
| `private-repositories` | `""` | Private repositories the build needs. The token is passed as the `github_token` build secret. |
| `role-name` | `""` | IAM role to assume through OIDC on non-`main` branches. Empty keeps access keys. |
| `availability-zone` | `""` | Region prefix of the OIDC registry path, such as `use2`. |
| `namespace` | `""` | Namespace segment of the OIDC registry path, such as `products`. |

| Output | Description |
| --- | --- |
| `image-tag` | The image tag: the commit SHA. |

A `.npmrc` for the owner's GitHub Packages scope is always mounted as the `npmrc`
build secret, so a Dockerfile can install private npm packages with
`RUN --mount=type=secret,id=npmrc`.

The branch and `role-name` decide where the image goes:

| Branch | `role-name` | AWS auth | Account secret | ECR repository |
| --- | --- | --- | --- | --- |
| `main` | any | Access keys | `AWS_ACCOUNT_ID` | `prod/<service>` |
| other | set | OIDC role | `AWS_ECR_ACCOUNT_ID` | `<az>/<branch>/<namespace>/<service>` |
| other | empty | Access keys | `AWS_ACCOUNT_ID` | `<branch>/<service>` |

### `deploy.yaml`

Writes the new image into `helm/charts/<service>/values.yaml` in the GitOps repository.

| Branch | Environment | GitOps change |
| --- | --- | --- |
| `main` | prod | Pull request against `main`, labeled `prod` and `automated` |
| `qa` | qa | Direct commit to `qa` |
| any other | dev | Direct commit to `dev` |

| Input | Default | Description |
| --- | --- | --- |
| `service-name` | required | Chart folder name in the GitOps repository. |
| `gitops-repo` | `borneo` | GitOps repository that holds the Helm charts. |
| `org` | caller's owner | Owner of the GitOps repository. |
| `availability-zone` | `""` | Same value as in `build.yaml`, to point at the OIDC registry path. |
| `namespace` | `""` | Same value as in `build.yaml`. |

When several services deploy at once, each one rebases onto the latest GitOps branch
and retries its push up to five times with random back-off.

### `notify.yaml`

Downloads the JSON reports from `security.yaml` and `build.yaml` and writes a table
to the run summary:

| Scan | Critical | High | Medium | Artifact |
| --- | ---: | ---: | ---: | :---: |
| OWASP Dependency-Check ✅ | 0 | 0 | 0 | Download |
| Trivy filesystem | 0 | 2 | 5 | Download |
| Trivy Docker image ⚠️ | — | — | — | - |

A ✅ means no findings. A ⚠️ means the scan was skipped or its report is missing.

## Secrets

Service pipelines pass their secrets with `secrets: inherit`.

| Secret | Used by | Description |
| --- | --- | --- |
| `AWS_REGION` | build, deploy | ECR region. |
| `AWS_ACCOUNT_ID` | build, deploy | Account of the access-key registry. |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | build | Keys for the access-key registry. |
| `AWS_ECR_ACCOUNT_ID` | build, deploy | Account of the OIDC registry. Only with `role-name`. |
| `APP_CLIENT_ID`, `APP_PRIVATE_KEY` | quality, build, deploy | GitHub App for private repositories and the GitOps repository. |
| `SONAR_TOKEN` | quality | SonarQube token. |
| `GITLEAKS_LICENSE` | security | Gitleaks license. Needed for organization accounts only. |

## CI and releases

- **`lint.yaml`** runs [actionlint](https://github.com/rhysd/actionlint), with shellcheck
  over every `run:` block, and markdownlint on each push and pull request to `main`.
- **`release.yaml`** runs [semantic-release](https://semantic-release.gitbook.io/) when a
  workflow changes on `main`. [Conventional Commits](https://www.conventionalcommits.org/)
  set the version: `fix:` is a patch, `feat:` a minor and `feat!:` or a `BREAKING CHANGE:`
  footer a major. Each release gets a git tag, a GitHub release and a `CHANGELOG.md` entry.

Run the same checks locally:

```bash
actionlint
npx markdownlint-cli2 "**/*.md"
```

## Design decisions

- **Scan the image before it is pushed.** The image that Trivy scans is saved as an
  artifact, and the push job pushes that same file. Nothing unscanned reaches the registry,
  and the build runner never needs AWS credentials.
- **Native Arm builds.** Building on an Arm runner avoids QEMU emulation, which is several
  times slower, and matches Graviton nodes.
- **Gradual move to OIDC.** A service opts in to keyless auth by setting `role-name`.
  Production stays on the existing registry until it migrates, so the move happens one
  service and one environment at a time.
- **Scanners report, people decide.** Scans use `continue-on-error` so one noisy scanner
  does not block a hotfix. The findings stay visible in the summary on every run.
- **Prod changes are reviewed.** Dev and QA move fast with direct commits; prod goes
  through a pull request in the GitOps repository, so the cluster state has an approval.

## License

[MIT](LICENSE)
