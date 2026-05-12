# CSRF — Cross-Site Request Forgery

## What is it?

CSRF tricks an authenticated user's browser into sending a request to a target site without their knowledge. If the site doesn't validate that the request originated from its own pages, the attacker's action goes through using the victim's session.

## When to look for it?

- Any request that changes state: profile update, email change, password change, account settings
- Requests that lack a CSRF token, or where the token is not validated server-side
- Forms and API calls that accept `application/x-www-form-urlencoded` or `multipart/form-data`

---

## Scenario 1 — Classic POST request

1. Find any request that makes a meaningful change (profile name, email, etc.)
2. Intercept the request in Burp Suite
3. Minimize or remove unneeded headers to keep the POC clean
4. Paste the request into **CSRF Shark** to auto-generate an HTML POC file
5. Try changing the `Content-Type` to `application/x-www-form-urlencoded` — this changes how the body parameters are shaped and may bypass some protections
6. Download the generated HTML file, open it in a browser, and check if the profile change was applied

---

## Scenario 2 — CSRF leading to XSS

1. Look for any reflected value in the URL or on the page
2. Inject an XSS payload into that value:
    
    ```
    "><img src=x onerror=alert(1)>
    ```
    
3. Intercept the request and generate the HTML POC using CSRF Shark
4. Open the HTML file — if `alert(1)` fires, this is a **CSRF → XSS chain**, which is a higher-severity finding

---

## Scenario 3 — PATCH method override

> Use this when the sensitive request uses the `PATCH` method, not `POST`. Browsers used in CSRF attacks can only send `GET` and `POST` natively.

1. Intercept the `PATCH` request in Burp Suite
2. Change the method to `POST`
3. Add the following parameter to the request body:
    
    ```
    _method=patch
    ```
    
4. Paste the modified request into your HTML POC
5. Open the HTML file — if the profile change is applied, the method override bypass was successful

## Tips & Notes

- Always test with a fresh session to ensure the CSRF isn't blocked by an expired cookie
- Some apps validate the `Content-Type` header — try both `application/json` and `application/x-www-form-urlencoded`
- CSRF is most impactful when chained with other bugs (e.g. XSS, account takeover)

## Tools

- **CSRF Shark** — generates ready-to-use HTML POC files from Burp requests

## References

- [PayloadsAllTheThings — CSRF](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/CSRF%20Injection)
- [HackTricks — CSRF](https://book.hacktricks.xyz/pentesting-web/csrf-cross-site-request-forgery)