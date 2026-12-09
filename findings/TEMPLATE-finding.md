# Finding: <short title>

- **Program:** 
- **Date found:** 
- **Status:** candidate / confirmed / submitted / triaged / closed
- **Suspected severity:** P__  (CVSS vector: ________)

## Where
- **Endpoint:** `METHOD /path`
- **Identifier swapped:** `____` (type: seq int / uuid / ...)
- **Object owner:** Account B (victim), accessed as Account A

## Proof of concept
> Redact your real session tokens before pasting anywhere.

**Baseline (Account A, own object):**
```
<request>
---
<response snippet>
```

**Attack (A's session, B's object ID) — or (B's session, A's object):**
```
<tampered request>
---
<response snippet showing B's data>
```

## What leaked / changed
- Fields exposed: 
- Read or write: 
- Cross-account proven how: 

## Impact (one sentence)
> 

## Escalation tried
- [ ] Write (PUT/PATCH/DELETE)
- [ ] Nested / composite IDs
- [ ] Mass assignment
- [ ] Unauthenticated
- [ ] Enumerable at scale (with A/B only)

## Notes
