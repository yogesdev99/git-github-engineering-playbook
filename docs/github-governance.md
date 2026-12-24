# GitHub Enterprise Governance Checklist

## Branch Protection / Rulesets (`main`)
- Require pull request before merging (at least 1–2 approvals).
- Require review from **Code Owners** (`.github/CODEOWNERS`).
- Require status checks to pass (`validate`, `tfsec`, `trivy`, `conventional-commits`).
- Require conversation resolution before merging.
- Disallow force pushes and branch deletion.
- Enforce signed commits (GPG/SSH) for production repositories.

## Repository Security Settings
- Enable **Secret Scanning** & **Push Protection**.
- Enable **Dependabot alerts** and automated security updates.
- Enable **CodeQL** code scanning on application repositories.
- Use **GitHub Environments** (`dev`, `staging`, `prod`) with required reviewers and deployment branch restrictions.

## Naming & Tagging Conventions
- Branches: `feat/<ticket>-<desc>`, `fix/<ticket>-<desc>`, `chore/<desc>`, `hotfix/<desc>`.
- Commits: [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `ci:`, `refactor:`).
- Releases: Semantic Versioning (`vMAJOR.MINOR.PATCH`).
