# IDOR Report Template

A triager reads dozens of reports a day. Make yours fast to verify: clear title, exact steps, undeniable cross-account proof, honest impact.

---

**Title:** IDOR in `<endpoint>` allows <reading/modifying> another user's `<object>`

## Summary
A one-paragraph plain-English statement: an authenticated user can access/modify another user's `<object>` by changing the `<identifier>` in `<endpoint>`, because the server does not verify object ownership. Impact: `<what an attacker gains>`.

## Severity
- **Claimed:** P__ / CVSS `<vector>` (`<score>`)
- Justification: <read vs write, data sensitivity, cross-tenant, enumerable>

## Steps to Reproduce
Use two accounts you control:
- **Account A (attacker):** `<email>` — object id `<A-id>`
- **Account B (victim):** `<email>` — object id `<B-id>`

1. Log in as **Account A**.
2. Send the following request, replacing the identifier with **B's** object id:
   ```
   <full tampered request, real tokens redacted or using A's own session>
   ```
3. Observe the response returns **Account B's** data:
   ```
   <response snippet clearly showing B's private fields>
   ```
4. (If write) Confirm the change persisted / is visible in B's account:
   ```
   <evidence>
   ```

## Proof it's cross-account
Both accounts are mine. B's object id `<B-id>` was created under Account B (`<email>`) and contains `<B-specific marker>`, which Account A should not be able to reach.

## Impact
<One or two sentences: what data/action, whose, and why it matters to the business — privacy breach, financial exposure, integrity, or ATO chain.>

## Affected endpoint(s)
- `METHOD /path`

## Remediation
Enforce object-level authorization server-side: verify the authenticated principal owns (or is explicitly granted) the requested object before returning or modifying it. Don't rely on client-supplied identifiers or UI hiding. Consider unguessable, per-user-scoped references and deny-by-default checks.

## Notes
- No real user data was accessed; testing used only my own two accounts.
- Tested within program scope and rate limits on `<date>`.
