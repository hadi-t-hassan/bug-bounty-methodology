# IDOR & Improper Access Control

## What is it?

IDOR (Insecure Direct Object Reference) happens when an application uses user-controllable input (like an ID in a URL or request body) to access objects directly without verifying that the current user is authorized to access them.

## When to look for it?

- Any request containing an ID, UUID, number, or reference to another object
- Endpoints that return or modify data belonging to a specific user
- Admin or privileged actions where the only access check is the ID value itself

## Steps

1. Intercept requests and look for IDs in the URL, query string, request body, or headers
2. Change the ID value to another user's ID and observe the response
    - If you receive data that belongs to another user → **IDOR found**
3. Try changing the HTTP method:
    
    ```
    GET → POSTPOST → PUTDELETE → GET
    ```
    
    A different method may bypass access controls while hitting the same endpoint
4. Whenever you see an ID in any request, change it — make this a habit

## Using Burp Match and Replace

For automated ID replacement across all requests:

1. Go to **Proxy → Options → Match and Replace**
2. Add a rule to replace your user ID with a target ID in all outgoing requests
3. Browse normally — Burp will swap the ID in every request automatically

## Tips & Notes

- UUIDs are not a security control — they can still be leaked or guessed
- Always test both read (GET) and write (POST/PUT/DELETE) operations
- Combine IDOR with other bugs: an IDOR on a delete endpoint is critical severity

## References

- [PayloadsAllTheThings — IDOR](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Insecure%20Direct%20Object%20References)
- [HackTricks — IDOR](https://book.hacktricks.xyz/pentesting-web/idor)