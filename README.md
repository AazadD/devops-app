# DevOps App: Node.js service with a CI/CD pipeline

A small Express service used to demonstrate a GitOps delivery pipeline: a push to a branch builds a Docker image and updates the matching environment.

## Related repositories

| Repository | Purpose |
|---|---|
| [devops-app](https://github.com/AazadD/devops-app) | Application code and CI/CD workflow (this repository) |
| [devops-infra](https://github.com/AazadD/devops-infra) | Terraform, Ansible and Helm chart |
| [gitops](https://github.com/AazadD/gitops) | Argo CD applications and monitoring |

## Architecture

```text
git push
   │
   ▼
GitHub Actions
 ├── select environment from branch
 ├── npm install, npm test
 ├── build Docker image and push to Docker Hub
 └── update image tag in the gitops repository
   │
   ▼
Argo CD ──► Kubernetes (staging or production)
```

## Branches and environments

| Branch | Environment | Image tag |
|---|---|---|
| `develop`, `staging` | staging | `staging-<commit sha>` |
| `main`, `prod` | production | `production-<commit sha>` |

## Endpoints

| Path | Response |
|---|---|
| `/` | Page showing the current environment |
| `/health` | Health status as JSON |
| `/metrics` | Sample metric in Prometheus text format |

## Run locally

```bash
npm install
npm start          # http://localhost:8080
```

With Docker:

```bash
docker build -t devops-app .
docker run -p 8080:8080 -e ENVIRONMENT=development devops-app
```

## Pipeline secrets

`REGISTRY_USERNAME`, `REGISTRY_PASSWORD` and `GITOPS_PAT`, stored in GitHub.

## Tools

Node.js, Express, Docker, Docker Hub, GitHub Actions, Argo CD, Kubernetes
