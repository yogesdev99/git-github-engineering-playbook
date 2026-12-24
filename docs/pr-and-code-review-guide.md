# Pull Request & Code Review Guide

## Author Checklist
- Keep PRs focused (< 400 lines when possible).
- Explain **what** changed, **why**, and **how** it was tested.
- Link related issues and include `terraform plan` output or screenshots.
- Never commit `.env`, `.tfstate`, API keys, or private certificates.

## Reviewer Checklist
- **Correctness & Reliability:** Are failure modes, timeouts, and rollback paths handled?
- **Security:** Least-privilege RBAC, no hardcoded secrets, non-root containers, TLS 1.2+.
- **Maintainability:** Clear naming, modular design, no unnecessary duplication.
- **Observability:** Metrics, logs, and health probes present for runtime changes.
