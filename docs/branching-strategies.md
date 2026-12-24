# Branching Strategies for DevOps Teams

## 1. Trunk-Based Development (Recommended for CI/CD & GitOps)

- `main` is always deployable and protected.
- Short-lived feature branches (`feat/*`, `fix/*`, `chore/*`) live < 2 days.
- All merges require passing CI security scans (`GitLeaks`, `tfsec`, `Trivy`) and peer review.
- Release tags (`vX.Y.Z`) trigger production promotion.

## 2. GitFlow (Best for Scheduled Versioned Releases)

- `main`: production releases only.
- `develop`: integration branch for upcoming releases.
- `release/x.y`: stabilization and final QA.
- `hotfix/x.y.z`: urgent production fixes merged back to both `main` and `develop`.

## 3. Environment Promotion in GitOps

Prefer **tag/config promotion via folders or overlays** (`environments/dev`, `environments/staging`, `environments/prod`) over long-lived environment branches (`dev`/`qa`/`prod` branches cause merge drift).

## Comparison

| Strategy | Best For | Release Cadence | Merge Conflict Risk |
|---|---|---|---|
| Trunk-Based | Microservices, IaC, AKS/GitOps | Daily / Continuous | Low |
| GitFlow | Mobile apps, packaged software | Monthly / Quarterly | Medium–High |
| Release Branches | Multi-version enterprise support | Scheduled | Medium |
