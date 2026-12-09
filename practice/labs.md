# Practice Labs — sharpen IDOR / access-control technique

Free, legal, safe to hammer. Drill these until the two-account method is muscle memory, then take it to real programs. (These are intentionally-vulnerable training targets — unlimited testing, no scope worries.)

## PortSwigger Web Security Academy (free) — do these first
**Access control / IDOR track:**
- Unprotected admin functionality
- Unprotected admin functionality with unpredictable URL
- User role controlled by request parameter
- User role can be modified in user profile
- User ID controlled by request parameter (**classic IDOR**)
- User ID controlled by request parameter, with unpredictable user IDs (**the leak pattern**)
- User ID controlled by request parameter with data leakage in redirect
- User ID controlled by request parameter with password disclosure (**→ ATO chain**)
- Insecure direct object references (file-based IDOR)
- Multi-step process with no access control on one step
- Referer-based access control

Each lab teaches one real pattern you'll see in the wild. Do them in Burp so the tooling is second nature.

## After PortSwigger
- **Burp Suite** practice: get Autorize + AuthMatrix working against a lab so they're ready for live targets.
- **OWASP Juice Shop** (run locally) — has several IDOR/BOLA challenges.
- **PentesterLab** / **PortSwigger** API + GraphQL labs for API BOLA.

## Reference reading
- OWASP: Broken Access Control (A01) and API Security Top 10 **API1:2023 — BOLA**.
- HackerOne / Bugcrowd disclosed IDOR reports (read accepted ones — learn what proof triage wants).

## Warmup routine (before a live session)
1. Re-do one PortSwigger IDOR lab cold (~10 min).
2. Confirm Autorize is live and configured with a second session.
3. Open the target's `programs.md` + run `PRE-TEST-CHECKLIST.md`.
