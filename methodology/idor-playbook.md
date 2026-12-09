# IDOR / Broken Access Control Playbook

This is the core. IDOR (Insecure Direct Object Reference), aka **BOLA** (Broken Object Level Authorization), is when the server trusts a client-supplied identifier to decide *which* object to act on, but fails to check whether *this* user is allowed that object. It's logic, not volume. You win by thinking, not by blasting.

> **Mindset:** Every identifier the client sends is a question the server should answer "is this *yours*?" — and often doesn't.

---

## 0. Before anything
Run `scope/PRE-TEST-CHECKLIST.md`. Register **Account A** and **Account B** if the program allows it. B is your "victim" — its data is the only non-you data you're allowed to reach.

---

## 1. Pick targets with rich IDOR surface
Prioritize apps that are object-heavy and multi-user:
- **Multi-tenant SaaS** (orgs/workspaces/teams) — tenant isolation bugs are gold.
- Anything with **user/order/invoice/document/file/message/ticket IDs** in URLs or API calls.
- **Export / download / report** endpoints ("download my invoice", `?file=`, `/export/1234`).
- **REST + GraphQL APIs**, especially mobile-app backends (looser auth, verbose responses).
- **Account/profile/settings** endpoints and **admin-ish** panels reachable by low-priv users.

Low surface (deprioritize): static marketing sites, single-user tools, pure read-only public data.

---

## 2. Recon for object references
(Full checklist in `recon-checklist.md`.) You're hunting for **anything that identifies an object**:

| Form | Example | Notes |
|------|---------|-------|
| Sequential numeric | `/api/invoice/1042` | Easiest — increment/decrement |
| UUID / GUID | `/doc/3f2a...` | Not guessable, but often **leaked** elsewhere (lists, emails, other responses) |
| Hashids / short codes | `/s/aB9xQ` | Reversible patterns, short keyspace |
| Base64-wrapped | `id=MTA0Mg==` → `1042` | Decode, tamper, re-encode |
| Filename / path | `?file=report_1042.pdf` | Path traversal cousin |
| Composite | `/org/55/user/1042` | Swap **either** part — tenant *and* object |
| JSON body field | `{"account_id": 1042}` | Don't forget POST/PUT bodies |
| GraphQL node id | `node(id:"VXNlcjoxMDQy")` | Often base64 `Type:id` |
| Header-carried | `X-Account-Id: 55` | Swap the header |

**Key move:** when IDs are UUIDs you can't guess, you're looking for a **leak** — somewhere the app hands you *another* user's/tenant's ID (a members list, a shared link, an autocomplete, a notification, an error message). Then you replay it where it shouldn't be honored.

---

## 3. The two-account method (the engine)
This is how most accepted IDORs are found:

1. Log in as **Account A** in your Burp-proxied browser. Exercise a feature fully (view a doc, download an invoice, edit a profile, list team members).
2. Every A request now sits in Burp's **HTTP history**. Find the one carrying an object identifier.
3. **Replay it as B.** Two ways:
   - *Swap the session:* take A's request, replace A's auth (cookie / `Authorization` bearer / CSRF) with **B's**, keep A's object ID. Does B get A's object?
   - *Swap the ID:* stay as A, change the object ID to one belonging to **B**. Does A get B's object?
4. **Automate the comparison** with Burp extensions:
   - **Autorize** — set it to B's session; it auto-replays every A request as B and flags responses that look identical (= access control missing). Fastest way to triage a whole app.
   - **AuthMatrix** — build a role×request matrix (A, B, unauth, admin) and assert who *should* get what, then run it.
5. Read the result:
   - Same data back, `200`, full object → **IDOR confirmed.**
   - `403/404/401` or empty/filtered → control is working here, move on.
   - Partial data / different error → interesting edge; dig.

Repeat for **unauthenticated** too (strip all auth) — sometimes objects are reachable with no session at all.

---

## 4. Where IDOR hides (don't stop at the obvious GET)
- **Writes, not just reads:** `PUT/PATCH/POST/DELETE` on another user's object (edit someone's profile, delete their item, change their email → account takeover territory, higher severity).
- **State-changing actions:** cancel/approve/transfer/invite endpoints keyed by ID.
- **Bulk / batch endpoints:** `ids=[1,2,3]` — mix in B's IDs.
- **Mass assignment:** add fields the UI never sends (`"role":"admin"`, `"owner_id":<B>`, `"is_verified":true`) to a legit request.
- **Nested / sub-resources:** `/project/1/comment/99` — swap the parent, the child, or both.
- **Indirect leaks:** export files, email links, webhook/callback config, invitation tokens, "share" links with weak scoping.
- **API version drift:** an old `/v1` endpoint may lack the authz checks `/v2` added. Try both.
- **Different content type / method:** endpoint checks authz on `GET` but not `POST`, or on HTML but not the JSON API.

---

## 5. Prove impact (this is what gets it accepted)
A raw "I changed 1042 to 1043 and got a 200" is weak. Turn it into a story triage can't reject:
- **Whose data?** Confirm it's cross-account/cross-tenant using **your own** A/B accounts (never a real user's).
- **What data?** Name the sensitive fields exposed (PII, financial, auth tokens, private content).
- **Read or write?** Write/modify/delete is more severe than read. Can you change another user's email/password → ATO?
- **Scale?** Sequential IDs → enumerable → "any user's X" (demonstrate with *your* two accounts; **do not** enumerate real users).
- **Business impact?** Tie it to money, privacy, or integrity in one sentence.

See `severity-guide.md` to pin P3 vs P4.

---

## 6. Capture as you go
For every candidate, open a `findings/` file from `TEMPLATE-finding.md` and paste:
- The exact request (A's and the tampered one), redacting your real tokens.
- The responses (enough to show the leaked data).
- Which account owned the object.

Then paste the pair to me — I'll confirm whether it's a real authz failure, what else to try, and draft the report.

---

## 7. Discipline (keeps you earning, not banned)
- Stay in scope; honor rate limits; no scanners if the program bans them.
- **Non-destructive:** prove a write with a reversible, minimal change to **your own** B account's object — never trash real data.
- The moment you see **real** user PII you didn't expect, stop, screenshot minimally, and report. Don't collect it.
- One solid, well-proven report beats ten sloppy dupes.

---

## Quick reference — the hunt in 6 moves
1. Find an identifier in an authenticated request.
2. Register/keep a second account (B).
3. Replay A's request as B (Autorize), or swap the ID to B's.
4. If the data comes back → confirmed.
5. Escalate: try writes, nested IDs, mass assignment, unauth.
6. Prove impact with A/B data, write it up, log it.
