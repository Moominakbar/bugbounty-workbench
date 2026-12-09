# Generic P3/P4 Report Template

For non-IDOR findings (info disclosure, weak access control, CSRF, open redirect, etc.).

---

**Title:** `<vuln type>` in `<component>` — `<one-line effect>`

## Summary
Plain-English description of the issue and what an attacker can do.

## Severity
- **Claimed:** P__ / CVSS `<vector>` (`<score>`)
- Justification: <why this band>

## Steps to Reproduce
1. 
2. 
3. 
```
<requests / payloads, real tokens redacted>
```
```
<responses / evidence>
```

## Impact
<What an attacker gains and why it matters to the business.>

## Affected
- URL(s) / endpoint(s) / parameter(s):

## Remediation
<Concrete fix.>

## Notes
- Tested within scope and rate limits on `<date>`; no real user data accessed.
