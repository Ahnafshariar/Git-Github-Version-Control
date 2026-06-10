# 🔀 Version Control with Git & GitHub

> Branching, commits, pull requests, and merging — the foundation every CI/CD pipeline is built on.

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Skill](https://img.shields.io/badge/Module-Version%20Control-36BCF7?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-2EA043?style=flat-square)

---

## 🎯 Objective

Demonstrate a complete Git and GitHub workflow: initialize a local repository, commit changes, create and switch branches, push to a remote, open a pull request, and merge back into `main` — the way a real engineering team manages change.

## 🧰 Tools

- Git
- A GitHub account
- A terminal / local development environment

---

## 🪜 Workflow, Step by Step

### 1. Initialize a local repository
```bash
mkdir CCNP-ENCOR && cd CCNP-ENCOR
git init
git add README.md
git commit -m "Initial commit: README.md"
```
> 💡 Git still names the first branch `master`. The modern standard is `main`:
> `git config --global init.defaultBranch main`

### 2. Connect to a remote and push
```bash
git remote add origin https://github.com/<user>/CCNP-ENCOR-Preparation.git
git push -u origin main
```

### 3. Branch — do work without touching `main`
```bash
git branch dev
git checkout dev
touch hello.txt
git add hello.txt
git commit -m "Add hello.txt on dev branch"
git push origin dev
```

### 4. Open a pull request
On GitHub, open a PR from `dev` → `main`, describe the change, and review the diff.

### 5. Merge and sync local `main`
```bash
git checkout main
git pull origin main
```

---

## 🧭 What the Flow Looks Like

```mermaid
flowchart LR
    A["git init<br/>+ commit"] --> B["git remote add<br/>+ push"]
    B --> C["branch: dev<br/>commit work"]
    C --> D["push dev<br/>open PR"]
    D --> E["review + merge<br/>into main"]
    E --> F["git pull<br/>sync local main"]
    style A fill:#1f2937,stroke:#36BCF7,color:#fff
    style F fill:#065f46,stroke:#10b981,color:#fff
```

---

## 📚 What I Learnt

- **`main` stays deployable.** All work happens on branches; `main` is never put at risk.
- **A pull request is a review gate, not bureaucracy** — it's change control for code.
- **GitHub doesn't accept account passwords for Git operations** — you authenticate with a **Personal Access Token (PAT)**. This is the #1 thing that stops people on their first push.
- **Always `git pull origin main` after a merge**, or your local branch silently falls behind and creates conflicts later.

---

## 🛡️ Security Strengths

- Full, distributed history — every clone is a complete, recoverable backup.
- Pull requests create an auditable trail of who changed what and why.
- Branch protection on `main` can enforce review before merge.

## ⚠️ Security Weaknesses & Cautions

- **Secrets committed once live in history forever** — deleting the file later does not remove it. Rotate immediately if it happens.
- Tokens and keys are easy to leak via `.env` files or screenshots — a `.gitignore` and pre-commit scanning are essential.
- Over-broad PAT scopes are a common over-permissioning mistake; use least privilege and expiry.

---

## ✅ Outcome

A working repository with a clean `main`, a feature branch merged via pull request, and a synced local copy — the exact workflow used on every professional engineering team.
