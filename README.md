# Devsecops-pipeline

A security-gated CI pipeline for a small Flask app — three independent checks, all of which must pass before a container image is scanned and considered clean.

## Pipeline

| Job | Tool | Checks |
|---|---|---|
| `sast` | [Bandit](https://github.com/PyCQA/bandit) | Static analysis of the Python source for common security issues |
| `dependency-scan` | [pip-audit](https://github.com/pypa/pip-audit) | Known CVEs in pinned dependencies (`app/requirements.txt`) |
| `container-scan` | [Trivy](https://github.com/aquasecurity/trivy) (via [github-actions-library](https://github.com/Sivasakthi-7/github-actions-library)'s `trivy-scan` composite action) | HIGH/CRITICAL vulnerabilities in the built image |

`sast` and `dependency-scan` run in parallel; `container-scan` only runs once both pass, so a vulnerable image is never built and scanned if the source already failed a gate.

## App

A minimal Flask service (`app/app.py`) with a `/health` endpoint — just enough real code and dependencies for the scanners to have something to check.

## Run locally

```bash
pip install -r app/requirements.txt bandit pip-audit
bandit -r app
pip-audit -r app/requirements.txt
docker build -t devsecops-demo .
```
