# Recon Checklist — mapping an app's object references

Goal: build a list of **endpoints that take an identifier**, ranked by IDOR likelihood. Only against in-scope assets.

## 1. Map the attack surface
- [ ] Browse the whole app as Account A through Burp — hit every feature, every button, every tab.
- [ ] Note each **authenticated** endpoint in Burp HTTP history.
- [ ] Find the API: check `/api`, `/api/v1`, `/graphql`, `.json` variants, and the mobile/SPA backend (watch XHR/fetch in devtools).
- [ ] Pull historical URLs (in scope only): `gau`, `waybackurls`, `katana`, Burp sitemap. Look for old endpoints.
- [ ] Grab JS files → extract endpoints/paths/params (`linkfinder`-style, or just grep the JS for `/api/`, fetch(), axios calls).

## 2. Spot the identifiers
For each endpoint, record every identifier it carries:
- [ ] **Path params:** `/invoice/1042`, `/org/55/user/9`
- [ ] **Query params:** `?id=`, `?user=`, `?file=`, `?account=`, `?doc=`
- [ ] **Body fields (POST/PUT/PATCH):** `account_id`, `owner`, `target_user`, `project`
- [ ] **Headers:** `X-Account-Id`, `X-Tenant`, custom org headers
- [ ] **Cookies** that encode an identity/tenant
- [ ] **GraphQL:** `node(id:)`, object args, `__typename` + id fields

## 3. Classify each identifier
- [ ] Sequential numeric? → directly enumerable (test with your own A/B IDs only).
- [ ] UUID/GUID/random? → note **where else it appears** (lists, emails, shares) = the leak path.
- [ ] Encoded (base64/hex/hashid)? → decode, understand the structure.
- [ ] Composite (tenant+object)? → both parts are swap candidates.

## 4. Find ID leaks (critical for non-guessable IDs)
Places the app hands you *other* objects' IDs:
- [ ] Team/member lists, org directories, autocomplete/search results
- [ ] Shared links, invitations, notifications, activity feeds
- [ ] Error messages and verbose API responses (`"owner_id": ...`)
- [ ] Referrer-leaked or logged IDs
- [ ] Public profiles exposing internal IDs

## 5. Prioritize the hunt list
Rank candidates:
1. **Write/state-changing** endpoints with an ID (highest payoff).
2. Endpoints returning **PII / financial / private content**.
3. **Cross-tenant** composite IDs (org isolation).
4. Sequential-ID read endpoints (easy confirm).
5. Export/download/file endpoints.

## Output
A table you keep per program:

| Endpoint | Method | Identifier(s) | Type | Returns | Priority | Tested? |
|----------|--------|---------------|------|---------|----------|---------|
| `/api/v1/invoice/{id}` | GET | `id` | seq int | invoice PII+$ | High | ☐ |

Paste this table to me and I'll help you order the attack and predict which ones are weakest.
