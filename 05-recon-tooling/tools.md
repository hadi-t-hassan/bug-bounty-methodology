# Recon & Tooling

## What is recon?

Reconnaissance is the first phase of bug bounty hunting. The goal is to map the attack surface — finding subdomains, live hosts, technologies, hidden endpoints, and parameters — before looking for specific vulnerabilities.

## Recon workflow

### 1. Subfinder — subdomain enumeration

Discovers subdomains for a list of target domains.

```bash
subfinder -dL domains.txt -o output.txt
```

- `-dL domains.txt` — read target domains from a file
- `-o output.txt` — save discovered subdomains to a file

---

### 2. httpx — probe live hosts

Takes the subdomain list and checks which ones are live, grabbing status codes, titles, and tech stack.

```bash
httpx -l output.txt -o httpx_results.txt
```

Full command with screenshots and extra detail:

```bash
httpx -l urls.txt \
  -ss \
  -system-chrome \
  -sc \
  -title \
  -td \
  -st 20s \
  -o results.txt \
  -srd /root/screenshots
```

|Flag|What it does|
|---|---|
|`-ss`|Take screenshots of each live host|
|`-system-chrome`|Use the system Chrome for screenshots|
|`-sc`|Show HTTP status code|
|`-title`|Show page title|
|`-td`|Show detected technologies|
|`-st 20s`|Timeout per request|
|`-srd`|Directory to save screenshots|

---

### 3. Wappalyzer

Browser extension that detects technologies used by a website (frameworks, CMS, CDN, analytics). Use it while manually browsing the target to understand the stack before picking payloads.

---

### 4. List of URLs Open Extension

Browser extension that opens a list of URLs in bulk — useful for quickly visiting all live hosts from your httpx results.

---

### 5. Nuclei — automated vulnerability scanning

Template-based scanner that runs thousands of checks against your target list automatically.

```bash
nuclei -l httpx_results.txt -o nuclei_results.txt
```

Use community templates for CVEs, misconfigurations, and exposed panels.

---

### 6. Hidden parameters and endpoints

After finding live hosts, look for hidden GET/POST parameters and undocumented endpoints using tools like:

- **Arjun** — parameter discovery
- **ffuf** — fast fuzzer for endpoints and parameters
- Check for **swagger.json** or **openapi.json** at common paths — these expose the full API spec

---

### 7. Gobuster — directory and file brute-forcing

Brute-forces paths on a web server to find hidden directories, files, and endpoints.

```bash
gobuster dir -u https://target.com -w /usr/share/wordlists/dirb/common.txt
```

## Google Dorking

Use search engines to find exposed assets and indexed pages of a target.

```
site:www.duolingo.com inurl:classroom/
site:padam.io
site:start.*.padam.io
```

|Dork|Purpose|
|---|---|
|`site:target.com`|Find all indexed pages for a domain|
|`inurl:admin`|Find admin panels|
|`inurl:api`|Find API endpoints|
|`filetype:json site:target.com`|Find exposed JSON files|

## References

- [Subfinder](https://github.com/projectdiscovery/subfinder)
- [httpx](https://github.com/projectdiscovery/httpx)
- [Nuclei](https://github.com/projectdiscovery/nuclei)
- [Gobuster](https://github.com/OJ/gobuster)
- [Arjun](https://github.com/s0md3v/Arjun)