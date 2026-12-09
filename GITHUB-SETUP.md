# Putting this workbench on GitHub (private)

Git and the GitHub CLI aren't installed on this machine yet, and no GitHub account is signed in here. Here's the one-time setup. **Create the GitHub account yourself** (I can't create accounts / enter passwords) — then I can create the private repo and push for you.

## 1. Install git + GitHub CLI (run these; winget is available)
```powershell
winget install --id Git.Git -e
winget install --id GitHub.cli -e
```
Close and reopen the terminal afterward so `git` and `gh` are on PATH.

## 2. You sign in to GitHub
- If you don't have an account, create one at https://github.com/signup (you do this part).
- Then authenticate the CLI:
```powershell
gh auth login
```
Choose GitHub.com → HTTPS → log in via browser. This signs *your* account into the CLI.

## 3. Tell me "signed in" — then I create the private repo + push
Once `gh auth status` shows your account, I'll run (from the workbench folder):
```powershell
git init
git add .
git commit -m "Initial bug bounty workbench"
gh repo create bugbounty-workbench --private --source . --remote origin --push
```
That makes a **private** repo `bugbounty-workbench` under your account and pushes everything.

## ⚠️ What must NEVER go to GitHub
Even on a private repo, keep live hunting data out of git. The `.gitignore` already blocks:
- Individual `findings/*.md` (your live PoCs, captured requests) — only the tracker + template are committed.
- Recon output, `.har`/`.burp` captures, logs.
- Any secrets, tokens, cookies, `.env`.

The repo should hold your **methodology and templates** — the reusable system — not program-specific vulnerability data or anyone's PII. If you ever want a finding backed up, redact tokens and victim data first.
