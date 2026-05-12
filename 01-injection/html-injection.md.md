# HTML Injection

## What is it?

HTML Injection occurs when user-supplied input is rendered as raw HTML by the browser without proper sanitization. Unlike XSS, it may not execute JavaScript, but it can be used to deface pages, create fake login forms, or serve as a stepping stone to XSS.

## When to look for it?

- Signup and registration forms where your input appears in a confirmation email or on the page
- Any field where your input is reflected back (username, display name, bio, comments)
- Email templates that render user-supplied values

## Steps

1. Find a signup page or any input that gets reflected back to you (e.g. in a confirmation email or on the page itself)
2. Inject the following payload in the field being tested:
    
    ```
    "><a href="https://evil.com">click me</a>
    ```
    
3. Submit and then check the resulting email or page
4. If the link "click me" appears as a clickable hyperlink, the injection was successful

## Tips & Notes

- The same input fields where HTML Injection works are also good candidates for SSTI payloads
- If you find HTML Injection in an email, report it — it can be used for phishing
- Always try this in fields that end up in automated emails (welcome emails, password reset, etc.)

## References

- [PayloadsAllTheThings - HTML Injection](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [HackTricks](https://book.hacktricks.xyz/)