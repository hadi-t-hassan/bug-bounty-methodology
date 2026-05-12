# Web Cache Vulnerabilities

## What is it?

Web cache vulnerabilities occur when a caching layer (CDN, reverse proxy) stores and serves responses that should not be cached — sometimes including sensitive user data. An attacker can poison the cache to serve malicious content to other users, or retrieve cached responses containing another user's data.

## When to look for it?

- Responses containing cache-related headers: `Age`, `Expires`, `Cache-Control`, `cf-cache-status`, `X-Cache`
- Endpoints that return user-specific data but are publicly accessible
- Static-looking URLs that actually return dynamic content

## How to identify a cached response

Look for these headers in the response:

|Header|What it means|
|---|---|
|`Age: 3216951`|Response is being served from cache (age in seconds)|
|`Expires: <date>`|Cache expiry date is set|
|`cf-cache-status: HIT`|Cloudflare is serving from cache|
|`cf-cache-status: MISS`|First request — not yet cached|

## Steps

### Step 1 — Confirm caching behavior

1. Send the request once **with cookies** (authenticated)
2. Send it again **without cookies** (unauthenticated)
3. If the second response still contains your user data → the cache is serving authenticated responses to unauthenticated users

### Step 2 — Use delimiters to trick the cache key

Cache servers often ignore everything after a delimiter in the URL, while the backend processes the full path. This lets you create a unique cache key that forces a fresh cache entry.

Common delimiters: `%22`, `%23`, `%3F`, `.swf`, `.css`, `.js`

**Example:**

First request (cache miss):

```
GET /en/pricing/contact/price0 HTTP/2
→ cf-cache-status: DYNAMIC
```

Second request with delimiter:

```
GET /en/pricing/contact/price0%22foo.swf HTTP/2
→ cf-cache-status: HIT
```

Send this second request twice — if you receive another user's data in the response, the cache is serving sensitive content

### Step 3 — Try appending `.json`

Add `.json` to the end of an endpoint and check if the response changes or exposes additional data:

```
GET /api/user/profile.json
```

## Tips & Notes

- Cache poisoning is most impactful on shared caches (CDN level) where all users receive the poisoned response
- Document the `Age` header value — a high number confirms the response has been cached for a long time
- Always test cache behavior in both authenticated and unauthenticated states

## References

- [HackerOne Report #3000510](https://hackerone.com/reports/3000510)
- [PortSwigger — Web Cache Poisoning](https://portswigger.net/web-security/web-cache-poisoning)
- [PayloadsAllTheThings — Cache Poisoning](https://github.com/swisskyrepo/PayloadsAllTheThings)