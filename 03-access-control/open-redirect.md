# Open Redirect & Host Header Injection

## What is it?

**Open Redirect** occurs when an application accepts a user-controlled URL and redirects the browser to it without validation. Attackers use this to redirect victims to phishing or malicious sites under a trusted domain.

**Host Header Injection** occurs when the server uses the `Host` header value in its logic (e.g. password reset links, redirects) without validation, allowing an attacker to inject an arbitrary host.

## When to look for it?

- Logout pages with a `redirect` parameter
- Login flows with a `next`, `return_to`, or `redirect_after` parameter
- Any GET parameter that looks like it contains a URL or path
- Password reset email generation (Host Header Injection)

---

## Scenario 1 — Open Redirect via URL parameter

Test by modifying a redirect parameter in the URL directly:

```
https://twitter.com/logout?redirect_after_logout=https://evil.com
```

If you are redirected to `evil.com` after the action → **Open Redirect confirmed**

---

## Scenario 2 — Open Redirect via response code

1. Click links or buttons on the target site and watch for 3xx redirects in Burp
2. If you see a `302`, `303`, or `304` response, check if the redirect destination is controllable
3. Focus on **GET requests** — POST-based redirects are harder to exploit for open redirect
4. If an API call contains a `site` or `url` parameter, try changing it to an external domain
5. Always test with **fresh, valid cookies** — expired sessions often return `200` instead of `302`, masking the vulnerability

## Tips & Notes

- Open redirect alone is typically low severity, but it is a powerful tool for phishing chains and OAuth token theft
- Use `//evil.com` or `///evil.com` to bypass naive `https://` prefix filters
- Some apps block exact matches but allow bypasses like:
    
    ```
    https://evil.com%2F@legit.comhttps://legit.com.evil.com
    ```
    

## References

- [PayloadsAllTheThings — Open Redirect](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Open%20Redirect)
- [HackTricks — Open Redirect](https://book.hacktricks.xyz/pentesting-web/open-redirect)