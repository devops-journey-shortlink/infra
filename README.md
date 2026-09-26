# infra

Deployment artifacts for the Short Link project — everything a **machine** runs.

## Repo boundary

| Repo | Holds | Rule of thumb |
|---|---|---|
| `docs` | `architecture.md`, `sprint-01.md`, requirement briefs | Things a **person reads** |
| `infra` | Compose file, Kubernetes manifests, Helm values, (later) Terraform | Things a **machine runs** |
| `link-api` | Java Spring Boot service + its `Dockerfile` | Application code |
| `link-web` | nginx static frontend + its `Dockerfile` | Application code |

Governing documents live in Notion: **DOP-001**, **IRD-001** (`link-api`), **IRD-002** (`link-web`),
**IRD-003** (infrastructure). Read the relevant one before changing anything here.

## Layout

```
infra/
  docker-compose.yml     local dev — the whole stack on one machine
  .env.example           every key the stack reads; real values go in .env (untracked)
  k8s/                   Kubernetes manifests, one file per object
  helm/values/           override files for third-party charts
```

## Local development

This repo expects the four project repos to be siblings on disk:

```
devops-journey-shortlink/
  docs/  infra/  link-api/  link-web/
```

`docker-compose.yml` builds from `../link-api` and `../link-web`, so that layout is required.

```bash
cp .env.example .env     # then fill in real values — .env is never committed
docker compose up
```

## Image tags

Only a short git SHA may be deployed (IRD-003 §5) — never `latest`. The two service repos have
separate histories, so `LINK_API_TAG` and `LINK_WEB_TAG` are different values. Obtain each with
`git rev-parse --short HEAD` inside that service's repository.
