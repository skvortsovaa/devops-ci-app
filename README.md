# DevOps CI App

A small Flask application used to demonstrate a complete CI/CD pipeline, container verification and deployment automation in a lab environment.

**Stack:** Python 3.12 · Flask · pytest · Pylint · Docker · GitHub Actions · GHCR · Ansible

## Pipeline

```mermaid
flowchart LR
    A[Pylint] --> B[pytest] --> C[Docker build] --> D[Smoke test]
    D -->|Push to main| E[GHCR]
    E --> F[Ansible deployment]
```

- Pull requests run verification without publishing.
- Main-branch pushes publish SHA-tagged and latest images to GHCR.
- The deployment job targets a configured self-hosted runner and lab VM.
- The Docker image runs as a non-root user and serves Flask via Gunicorn.

## Run locally

```bash
docker build -t devops-ci-app .
docker run --rm -p 5000:5000 devops-ci-app
```

In another terminal:

```bash
curl http://localhost:5000/health
```

Expected response: `{"status":"ok"}`.

## Local checks

```bash
python -m pip install -r app/requirements.txt -r requirements-dev.txt
python -m pylint app --score=no
python -m pytest -q
```

See the [CI workflow](.github/workflows/ci.yml) and [Ansible configuration](ansible/). Deployment is environment-specific and is not required for local use.

## Исходное описание (RU)

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

Публикация образа выполняется только из `main`. В Pull Request выполняются проверки без push.

- health endpoint: `/health`;
- образ: `ghcr.io/skvortsovaa/devops-ci-app`;
- основной workflow: `.github/workflows/ci.yml`.
