# Links & References

A curated list of resources, tools, reports, and communities used throughout this course.

---

## Tools

|Tool|Purpose|Link|
|---|---|---|
|CSRF Shark|Generate HTML POC files for CSRF|Search GitHub|
|KnockXSS|XSS payload testing and blind XSS|[knockxss.com](https://knockxss.com/)|
|Burp Suite|HTTP proxy and testing platform|[portswigger.net](https://portswigger.net/burp)|

---

## Payload References

|Resource|What it contains|
|---|---|
|[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)|Massive collection of payloads for every vulnerability class|
|[HackTricks](https://book.hacktricks.xyz/)|Detailed exploitation guides and checklists|
|[All About Bug Bounty (daffainfo)](https://github.com/daffainfo/AllAboutBugBounty)|Bug bounty tips organized by vulnerability type|
|[taksec GitHub](https://github.com/taksec)|Useful scripts and bug bounty tooling|

---

## HackerOne Reports (real-world examples)

|Report|Vulnerability|
|---|---|
|[#2293343](https://hackerone.com/reports/2293343)|Parameter Pollution|
|[#3000510](https://hackerone.com/reports/3000510)|Web Cache Vulnerability|

---

## API & Endpoint Discovery

- **swagger.json** / **openapi.json** — always check these paths on API targets, they expose all endpoints and parameters
- **Delimiters reference** — characters used to trick cache servers: `%22 %23 %3F .swf .css .js`

---

## Communities & Learning

- [HackerOne Hacktivity](https://hackerone.com/hacktivity) — public bug bounty reports
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free labs for every vulnerability class
- [HackTricks](https://book.hacktricks.xyz/) — practical pentesting reference