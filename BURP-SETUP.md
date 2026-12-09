# Burp Suite Setup (Windows) — for the two-account IDOR method

You have Burp installed. This gets it intercepting traffic and adds the two extensions that automate IDOR hunting. ~15 minutes.

## 1. Launch + project
- Open **Burp Suite Community**.
- **Temporary project** → **Use Burp defaults** → **Start Burp**. (Community can't save projects — that's fine.)

## 2. Use Burp's built-in browser (easiest path)
Burp ships a pre-configured Chromium that's already proxied and trusts Burp's cert — no manual proxy/cert setup needed.
- Go to **Proxy → Intercept** → turn **Intercept off** (you want traffic logged, not stopped on every request).
- Click **Proxy → Open Browser**. Use **this** browser for all testing.
- Browse any HTTPS site, then check **Proxy → HTTP history** — you should see requests. If you do, you're done with proxy setup. Skip to step 4.

## 3. (Only if you prefer your own browser — e.g. a separate Firefox profile)
- Set the browser's proxy to **HTTP 127.0.0.1 : 8080**.
- Install Burp's CA cert: in the proxied browser visit **http://burpsuite** → download **CA Certificate** (`cacert.der`) → import it into the browser/OS trust store as a trusted **CA**.
- Use a dedicated profile so you're not proxying personal browsing. **FoxyProxy** makes toggling easy.

## 4. Two accounts, two sessions
The method needs Account A and Account B logged in **separately**:
- Log in as **A** in Burp's browser (its session lives in Burp).
- For **B**, grab B's session token/cookies (log in as B in a different browser/incognito, copy the `Cookie` / `Authorization` header). You'll feed B's session to Autorize.

## 5. Install the extensions (BApp Store)
- **Extensions → BApp Store**. Install:
  - **Autorize** — needs nothing extra; the core tool. Replays every request with B's session and flags missing authz.
  - **AuthMatrix** — needs **Jython**. Download `jython-standalone-*.jar`, then **Extensions → Settings → Python environment** → point to the jar. Then install AuthMatrix.
- (Optional but handy: **Logger++**, **Param Miner**, **JSON Web Tokens**.)

## 6. Configure Autorize (the money step)
- Open the **Autorize** tab.
- Click **Configure** → paste **Account B's** cookies/headers into the box (this is the "low-privilege / other user" session).
- Set **"Intercept requests from Repeater/Proxy"** as needed; enable **"Prevent 401/403 ..."** interception options per the tab's hints.
- Turn Autorize **ON**.
- Now browse the app as **Account A**. Autorize silently re-sends each of A's requests as **B** and colors each row:
  - **Red / "Bypassed!"** → B got A's data with no authz → **likely IDOR**.
  - **Green / "Enforced!"** → access control working.
  - **Orange** → check manually (ambiguous).
- Every red row is a candidate → open a `findings/` file and confirm manually in **Repeater**.

## 7. Repeater (manual confirm)
- Right-click any request → **Send to Repeater**.
- Swap the object ID (or the session) by hand, hit **Send**, read the response.
- This is where you *prove* the finding cleanly for the report.

## Discipline reminder
Only point Burp at **in-scope** Bugcrowd assets, after `scope/PRE-TEST-CHECKLIST.md` passes. Keep volume low. Bugcrowd's brief says whether automated tooling is allowed — Autorize is request-replay (gentle), but still respect the program's rules.
