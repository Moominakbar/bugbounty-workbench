# Bug Bounty Workbench

A collaborative system for hunting **IDOR / broken access control** bugs on **public, in-scope** bug bounty programs. You drive the testing against authorized targets; this workbench keeps you organized, disciplined, and fast at turning findings into accepted reports.

**Current goal:** 10 valid **P3/P4** bugs in one month, IDOR-focused.

---

## The rules this workbench enforces

1. **Only in-scope, authorized targets.** Every target passes `scope/PRE-TEST-CHECKLIST.md` before you touch it.
2. **Human in the loop, always.** No fire-and-forget scanners against third-party sites. IDOR is logic — you reason about each endpoint.
3. **Non-destructive.** Read, don't wreck. The only "victim" data you access is your own second test account's.
4. **Respect rate limits and program rules.** Slow and deliberate beats banned.

If a step would break any of these, stop.

---

## The loop (repeat per program)

```
1. PICK      → choose an in-scope program, record it in scope/programs.md
2. GATE      → run scope/PRE-TEST-CHECKLIST.md (abort if anything fails)
3. ACCOUNTS  → register Account A and Account B (if program allows)
4. RECON     → map object references with methodology/recon-checklist.md
5. HUNT      → work methodology/idor-playbook.md against candidate endpoints
6. CAPTURE   → log every candidate in findings/ (use TEMPLATE-finding.md)
7. CONFIRM   → prove impact (whose data, how much, read vs write)
8. REPORT    → write it up with reports/report-template-idor.md
9. TRACK     → update findings/findings-tracker.md (counts toward the 10)
```

Steps 5–8 are where I help most: paste me captured request/response pairs and I'll flag authorization anomalies, help confirm impact, and draft the report.

---

## Folder map

| Path | What it's for |
|------|---------------|
| `scope/programs.md` | Your program tracker — scope, rules, payouts, notes |
| `scope/PRE-TEST-CHECKLIST.md` | The gate you run before testing anything |
| `methodology/idor-playbook.md` | **The core** — how to actually find IDOR |
| `methodology/recon-checklist.md` | Mapping an app's object references & endpoints |
| `methodology/access-control-matrix.md` | Multi-account / multi-role test matrix |
| `methodology/severity-guide.md` | P3/P4 ↔ CVSS, what triagers accept |
| `findings/findings-tracker.md` | Pipeline + the 10-bug goal counter |
| `findings/TEMPLATE-finding.md` | Per-finding working notes |
| `reports/report-template-idor.md` | Triager-friendly IDOR report |
| `reports/report-template-generic.md` | Other P3/P4 classes |
| `practice/labs.md` | PortSwigger labs to sharpen technique |
| `recon/recon-notes.md` | Running recon helpers safely |

---

## Tooling (Windows 11)

Primary stack:

- **Burp Suite Community** — intercepting proxy + Repeater. Your main tool. Add extensions **Autorize** and **AuthMatrix** (BApp Store) — they automate the "replay Account A's requests as Account B" check that is the beating heart of IDOR hunting.
- **A browser dedicated to testing** (e.g. a separate Firefox profile) with Burp's CA cert installed and proxy set to `127.0.0.1:8080`.
- **Optional: WSL (Ubuntu/Kali)** for CLI recon — `httpx`, `ffuf`, `subfinder`, `gau`, `waybackurls`. Run these **only** against in-scope assets.

We confirm what you already have and fill gaps as we go. Nothing installs without you running it.

---

## How I (Claude) plug in

- **Recon analysis:** paste endpoint lists / sitemaps → I cluster them by object-reference pattern and prioritize IDOR candidates.
- **Request analysis:** paste a request/response pair (redact your real tokens) → I tell you what identifier to swap and what a successful IDOR looks like here.
- **Impact reasoning:** I help you argue severity so triage accepts it.
- **Report drafting:** I turn your notes into a clean report.

I never hit targets for you — you run the requests, I reason about them.
