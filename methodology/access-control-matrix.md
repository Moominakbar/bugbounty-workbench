# Access-Control Test Matrix

Make authorization expectations explicit, then test each cell. This is what Burp's **AuthMatrix** automates — but the thinking is the same by hand.

## Actors
- **A** — your primary account (owns object set A).
- **B** — your second account (owns object set B, your "victim").
- **Unauth** — no session at all.
- **A-lowrole / A-highrole** — if the app has roles (member vs admin, viewer vs editor), test privilege boundaries too.
- (Multi-tenant) **A@Org1** vs **B@Org2** — tenant isolation.

## The matrix
For each sensitive request, fill in **expected** vs **actual**:

| Request (object owned by A) | Unauth | B (peer) | B (other tenant) | A-lowrole |
|-----------------------------|--------|----------|------------------|-----------|
| GET A's object | deny | deny | deny | depends |
| PUT/PATCH A's object | deny | deny | deny | deny |
| DELETE A's object | deny | deny | deny | deny |
| action (transfer/approve) on A's object | deny | deny | deny | deny |

- **Expected** = what the policy *should* be ("deny" for cross-user).
- **Actual** = what you observed. Any cell where actual ≠ expected (got data / action succeeded) is a finding.

## How to run it
1. Capture A's request for each row.
2. Replay with B's auth (peer + cross-tenant), then unauth, then low-role.
3. Mark the actual result (allow/deny/partial).
4. Every unexpected **allow** → open a finding.

## Vertical vs horizontal
- **Horizontal:** B reaches A's same-level object (peer IDOR).
- **Vertical:** low-role user performs a high-role/admin action (privilege escalation).
- **Tenant:** Org2 user reaches Org1's object (isolation break — often highest value).

## Tip
Keep one matrix per program in its findings folder. It doubles as proof in your report ("here's the authz model and here's the cell that failed").
