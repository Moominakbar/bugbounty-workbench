# Pre-Test Checklist — run this BEFORE touching any target

**If any box can't be checked, do not test. Pick a different asset or program.**

## Authorization & scope
- [ ] The program is **public** (or I'm invited) and currently **active** (not paused).
- [ ] The exact host/domain/app I'm about to test is listed **in scope**.
- [ ] It is **not** on the out-of-scope list (subdomains, acquisitions, third-party SaaS, staging, etc.).
- [ ] I've read the program's **policy / brief** in full and recorded key points in `programs.md`.

## Allowed testing
- [ ] Automated scanning rules understood (many programs restrict or ban scanners — note the limit).
- [ ] Rate-limit / request-volume guidance noted. I'll stay well under it.
- [ ] Account creation is **allowed** (needed for the two-account IDOR method). If not, I only use my own single account + its own objects.
- [ ] Prohibited test types noted (DoS, social engineering, physical, spam, destructive writes, auto-exploitation, etc.) — I will not do any.
- [ ] PII handling rules understood — I access **only my own test accounts' data**, never real users' data, and stop + report immediately if I accidentally see real PII.

## Setup hygiene
- [ ] I'm using a **dedicated testing browser profile** proxied through Burp.
- [ ] I'll tag my traffic where allowed (e.g. a custom header / known username) so the program can identify my research.
- [ ] My test accounts use clearly non-malicious, identifiable names/emails.

## Safety line
- [ ] I will **read, not destroy**. No mass data pulls. No modifying other accounts' data beyond the minimum, reversible proof needed.
- [ ] If I find something high-severity (RCE, auth bypass, mass PII), I **stop testing**, document minimally, and report fast.

---

**Program:** ____________________  **Date:** ____________  
**Policy URL:** ____________________  
**Rate limit noted:** ____________  **Accounts allowed? (Y/N):** ____
