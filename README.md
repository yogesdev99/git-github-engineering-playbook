# 🐙 Git & GitHub Engineering Playbook

Enterprise-ready **Git workflows**, **branching strategies**, **GitHub governance rules**, **PR/Issue templates**, and **automated commit/label checks** built for DevOps and platform engineering teams.

## 📂 Repository Structure

```text
git-github-engineering-playbook/
├── docs/
│   ├── branching-strategies.md      # Trunk-Based vs GitFlow vs Release Branches
│   ├── git-cheatsheet.md            # Production Git commands & recovery recipes
│   ├── github-governance.md         # Rulesets, branch protection & environments
│   └── pr-and-code-review-guide.md  # High-signal review checklist
├── .github/
│   ├── CODEOWNERS
│   ├── pull_request_template.md
│   ├── labeler.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   └── feature_request.yml
│   └── workflows/
│       ├── conventional-commits.yml # PR title validation (feat/fix/chore/docs)
│       └── pr-labeler.yml           # Auto-label PRs by changed paths
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

## 🔄 Recommended Trunk-Based Workflow

```mermaid
gitGraph
    commit id: "init"
    branch feat/aks-hpa
    checkout feat/aks-hpa
    commit id: "feat: add HPA values"
    commit id: "test: validate helm chart"
    checkout main
    merge feat/aks-hpa id: "PR #12 (Checks + Review)"
    commit id: "tag: v1.1.0"
```

## 👨‍💻 Author

**Yogesh Kumar** — Senior Cloud DevOps Engineer  
[GitHub](https://github.com/yogesdev99) · [LinkedIn](https://www.linkedin.com/in/yogesh-kumar)
