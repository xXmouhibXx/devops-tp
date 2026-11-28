# DevOps TP — CI/CD Pipelines for a Flask App

> One small Flask app, three CI/CD tools: the same build → test → deploy workflow implemented with **GitHub Actions**, **GitLab CI** and **Jenkins**, plus Docker packaging and a smoke test.

![Python](https://img.shields.io/badge/Python-Flask-blue) ![Docker](https://img.shields.io/badge/Docker-2496ED) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF) ![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939)

## Context

**Academic lab (DevOps course, ISIMM).** The application is intentionally minimal: the point of the project is the pipelines around it.

## Features

- **Flask app** (`hello-devops/app.py`) that serves `Hello, CI/CD!`, with a **pytest** test using Flask's test client
- **GitHub Actions**
  - `test.yml`: tests on a **Python 3.8 / 3.9 matrix** on every push and pull request, followed by a (simulated) Slack notification job
  - `ci.yml`: on pushes to `main`, a `test` job, then a (simulated) `deploy` job that depends on it (`needs: test`)
- **GitLab CI** (`.gitlab-ci.yml`): 3 stages, **lint** (flake8) → **test** (pytest) → **deploy** (manual trigger), with a pip cache
- **Jenkins** (`Jenkinsfile`): build the Docker image tagged with the build ID → push it to Docker Hub using Jenkins credentials → run a **smoke test**
- **Dockerfile**: `python:3.9` image with a `HEALTHCHECK`
- **`smoke_test.sh`**: starts the container, checks it responds with `curl`, then cleans up

## Tech stack

| Area | Tools |
|---|---|
| App | Python, Flask 2.0 |
| Testing & quality | pytest, flake8 |
| CI/CD | GitHub Actions, GitLab CI, Jenkins |
| Containers | Docker, Docker Hub |

## Architecture

```
git push
   │
   ├── GitHub Actions ── test (py3.8, py3.9) ── notify
   │                 └── test ── deploy
   ├── GitLab CI ────── lint ── test ── deploy (manual)
   └── Jenkins ──────── docker build ── docker push ── smoke test
                                  │
                          hello-devops image (Flask :5000)
```

## Run locally

```bash
git clone https://github.com/xXmouhibXx/devops-tp.git
cd devops-tp/hello-devops
pip install -r requirements.txt
pytest                 # run the tests
python app.py          # → http://127.0.0.1:5000
```

With Docker:

```bash
docker build -t hello-devops .
./smoke_test.sh hello-devops
```

> Note: `app.run()` listens on `127.0.0.1` by default. For the container to be reachable from outside, the app must listen on `0.0.0.0`, e.g. `app.run(host="0.0.0.0")`. This is the next improvement for the Docker and smoke-test stages.

## What I learned

- How the same pipeline concepts (stages, dependencies, caching, manual gates, secrets) map across GitHub Actions, GitLab CI and Jenkins
- Packaging an app with Docker and verifying it with health checks and smoke tests
- Managing registry credentials safely with CI secret stores instead of hard-coding them

## Author

**Mouhib Hermi**, Software Engineer (ISIMM 2026)
- LinkedIn: [mouhib-hermi](https://www.linkedin.com/in/mouhib-hermi-200b42274/)
- Portfolio: [hemouhib.netlify.app](https://hemouhib.netlify.app/)
