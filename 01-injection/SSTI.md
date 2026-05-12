# SSTI — Server Side Template Injection

## What is it?

SSTI occurs when user input is embedded directly into a server-side template (Jinja2, Twig, Freemarker, etc.) and evaluated. This can lead to remote code execution (RCE) on the server.

## When to look for it?

- Any place where you test HTML Injection — if the app uses a template engine, SSTI may also be possible
- Fields that reflect your input back on the page (name, username, bio, subject lines)
- HTTP headers like `User-Agent` or `Referer` if they appear in error pages or logs rendered back to the user

## Steps

1. Start by testing the same fields where you would test HTML Injection
2. Inject a basic math expression to detect if the template engine evaluates your input:
    
    ```
    {{7*7}}
    ```
    
    If the response shows `49` instead of `{{7*7}}`, the field is vulnerable
3. Identify the template engine being used based on the response behavior (refer to HackTricks SSTI detection chart)
4. Use the appropriate payload for that engine from PayloadsAllTheThings
5. Also try injecting the payload inside the `User-Agent` header — some apps log it and render it through a template

## Payloads

Basic detection:

```
{{7*7}}
${7*7}
<%= 7*7 %>
#{7*7}
```

## Tips & Notes

- Always try crafting your own payload after identifying the engine — WAFs often block known ones
- SSTI in the `User-Agent` header is commonly overlooked and underreported
- Use HackTricks SSTI page as your primary reference — it has engine-specific payloads and detection trees

## References

- [HackTricks — SSTI](https://book.hacktricks.xyz/pentesting-web/ssti-server-side-template-injection)
- [PayloadsAllTheThings — SSTI](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Server%20Side%20Template%20Injection)