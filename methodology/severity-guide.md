# Severity Guide — landing P3/P4 (and knowing when it's more)

Programs usually map severity from **CVSS 3.1**. You don't need to be exact — you need to justify the band. Bugcrowd uses the **VRT**; HackerOne shows a CVSS calculator. Both roughly align to P1–P5.

## The bands (rough)
| Priority | CVSS | Meaning | Typical IDOR example |
|----------|------|---------|----------------------|
| **P1** | 9.0–10 | Critical | IDOR → full account takeover, mass PII, admin over all tenants |
| **P2** | 7.0–8.9 | High | Modify/delete other users' data; cross-tenant write; sensitive PII at scale |
| **P3** | 4.0–6.9 | Medium | **Read** another user's non-trivial private data; limited write; needs some precondition |
| **P4** | 0.1–3.9 | Low | Read low-sensitivity data; IDOR on minor objects; info leak with limited impact |

## What pushes an IDOR UP
- **Write > read.** Modify/delete another user's object → P2/P3, not P4.
- **Sensitivity:** financial, auth tokens, government/health PII, private messages.
- **Scale:** sequential/enumerable IDs → "any user" → higher (demonstrate with A/B only).
- **Cross-tenant:** breaking org isolation is usually rated above peer IDOR.
- **Chaining:** IDOR that leaks a reset token / email change → **ATO** → P1/P2.

## What pulls it DOWN (and risks "informative"/dupe)
- Object belongs to the **same** user (not actually cross-account) → not a vuln.
- Data is already public / shared-by-design.
- Requires an unrealistic precondition (victim does X at exact moment).
- Self-only leak, no cross-user proof.

## CVSS vector cheat-sheet for a classic read IDOR
`AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` → ~6.5 (P3) if the data is genuinely sensitive;
drop Confidentiality to `C:L` → ~4.3 (P4) for low-sensitivity data.
Add `I:H` (you can modify) → climbs into P2.

## Before you submit, answer these in the report
1. Whose object is it, and how do you *prove* it's not yours? (A/B accounts)
2. What exactly leaked/changed? (name the fields)
3. How bad for the business in one sentence?
4. Is it enumerable / at scale? (shown with your own IDs)

Paste me the finding and I'll propose a CVSS vector + priority and the one-line impact statement.
