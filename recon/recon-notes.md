# Recon Notes — running helpers safely

**Rule:** every command here runs **only** against assets confirmed in-scope in `scope/programs.md`, after `PRE-TEST-CHECKLIST.md` passes. Honor rate limits. No scanning if the program bans it.

## Environment (Windows 11)
- Easiest path for CLI recon: **WSL** (`wsl --install`, then Ubuntu) — gets you a real Linux toolbox.
- Or native Windows builds of individual tools. Burp itself runs native on Windows.

## Core tools (install in WSL)
```bash
# Go-based tools (install Go first, or use apt/snap where available)
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/ffuf/ffuf/v2@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/tomnomnom/waybackurls@latest
```

## Typical safe recon flow (in-scope only)
```bash
# 1. Enumerate subdomains of an IN-SCOPE apex (check scope allows subdomains!)
subfinder -d example.com -silent > subs.txt

# 2. Which are live?
cat subs.txt | httpx -silent -title -status-code -tech-detect > live.txt

# 3. Historical URLs → find endpoints with identifiers
echo example.com | gau --subs | sort -u > urls.txt
cat urls.txt | grep -Ei '(\?|&)(id|user|account|doc|file|invoice|order)=' > idor-candidates.txt

# 4. Crawl an authorized app for endpoints/params (gentle rate)
katana -u https://app.example.com -jc -d 3 -rl 10 -o crawl.txt
```

## Content discovery (careful — this is "automated", check program rules)
```bash
# Low-and-slow, in-scope host only
ffuf -u https://app.example.com/FUZZ -w wordlist.txt -rate 20 -t 10
```
If the program restricts automated scanning, skip ffuf and map by hand through Burp.

## Hand off to the hunt
Collect `idor-candidates.txt` + Burp's authenticated endpoint list, paste them to me, and I'll cluster by identifier type and rank them for `recon-checklist.md`.

> Scripts you write go in this folder; pass target files as arguments. Keep untrusted downloaded wordlists/tools in their own folder, separate from scripts.
