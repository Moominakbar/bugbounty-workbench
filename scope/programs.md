# Program Tracker

One block per program. Fill it from the official policy page before testing. Keep it current.

---

## Template (copy this)

### <Program name>
- **Platform:** HackerOne / Bugcrowd / Intigriti / YesWeHack / self-hosted
- **Policy URL:** 
- **Status:** active / paused
- **Rewards:** P1 $____ · P2 $____ · P3 $____ · P4 $____ (or "swag/rep only")
- **In scope (assets I may test):**
  - 
- **Out of scope (never touch):**
  - 
- **Automated scanning:** allowed / limited / banned — note:
- **Rate limit:** 
- **Account creation:** allowed / not allowed — note:
- **Prohibited tests:** 
- **IDOR surface at a glance:** (multi-tenant? object IDs in URLs/API? exports? GraphQL?)
- **My test accounts:** A = ________  B = ________
- **Notes / observations:**

---

## Active programs

### Internet Brands Public
- **Platform:** Bugcrowd
- **Policy URL:** https://bugcrowd.com/engagements/internetbrands-public
- **Status:** active (In progress, ongoing since Mar 2024)
- **Rewards (VRT-based):** P1 $2000 · P2 $750 · P3 $100 · P4 not on chart (points/none). Avg payout last 3mo: $743.75.
- **Triage speed:** 75% of reports accepted/rejected within 3 days. 81 bugs rewarded to date.
- **Focus areas (what they want):** Access to the database · Rights escalations · Ability to manipulate data → **IDOR / BOLA / broken access control is explicitly in focus.**
- **In scope (key IDOR-relevant targets):**
  - Consumer accounts (easy dual-account): `member.webmd.com`, `accounts.webmd.com`, `login.medscape.com`, `profreg.medscape.com`, `www.webmd.com`, `pets.webmd.com`
  - B2B portals (harder to get 2 accounts, high-value): `portalv2.lh360.com` (Lighthouse360 patient comms), `www.demandforced3.com`, `ibconnect.internetbrands.com`
  - **PulsePoint advertiser dashboards (numeric IDs in URLs!):** `life.pulsepoint.com/Buyer/#/campaign`, `signal.pulsepoint.com/hcp365/#/dashboard/advertiser/6603/overview`, `exchange.pulsepoint.com/AdminPortal/...`, + others
  - **APIs:** `lifeapi.pulsepoint.com`, `openapi.pulsepoint.com`, `openapitest.pulsepoint.com`
  - Other: `www.carsdirect.com`, `www.mdedge.com`, `powerpak.com`, `www.globalacademycme.com`, `www.internetbrands.com`
- **Out of scope (DO NOT TEST):** everything in the program's out-of-scope **PDF (must read it first!)**, plus `www.powerpak.com/selectsurvey/`, `www.medjobnetwork.com`, `checkout.webmd.com`, and any IB property not expressly listed in scope.
- **Automated scanning:** ⚠️ confirm in full brief "Things to know" before any scanner. Autorize (request replay) is gentle; keep volume low.
- **Account creation:** Brief says targets are publicly accessible, no special access needed. Register your **own** test accounts on consumer apps for the two-account method (standard practice; not prohibited).
- **Prohibited / excluded types:** descriptive errors, non-200 pages, fingerprinting, clickjacking, anon-form CSRF, logout CSRF, autocomplete, cookie flags, weak captcha, login/forgot brute force, OPTIONS method, username/email enumeration, missing security headers, SSL issues, LFI, dependency confusion. (IDOR NOT excluded.)
- **Shared Code Base rule:** a fix that resolves the same issue across domains = only the FIRST submission is paid; rest are dupes. → Pick *distinct* apps/code paths.
- **IDOR surface at a glance:** High. Health/patient data (WebMD/Medscape/LH360) + advertiser dashboards with numeric IDs + public APIs.
- **My test accounts:** A = ________  B = ________
- **Notes / observations:**
  - Easiest start for the two-account method: **Medscape or WebMD member accounts** (consumer, free dual signup) → hunt IDOR in profile / saved content / CME / messaging endpoints.
  - Highest potential severity: patient-data IDOR on LH360 / Demandforce, or cross-advertiser data on PulsePoint (but B2B = account access may be a barrier).
  - TODO before testing: read full brief "Things to know" + download the out-of-scope PDF.
