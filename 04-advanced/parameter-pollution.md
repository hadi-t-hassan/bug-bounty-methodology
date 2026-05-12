# Parameter Pollution

## What is it?

HTTP Parameter Pollution (HPP) occurs when an attacker sends multiple values for the same parameter in a single request. Depending on the backend framework, the server may use the first, the last, or both values — which can bypass validation, override logic, or cause unexpected behavior.

## When to look for it?

- Any request with parameters in the URL query string or request body
- Requests where a parameter controls a permission, ID, or action
- Report or comment submission endpoints

## Steps

1. Find a request with parameters in the body or URL
2. Duplicate one of the parameters and assign it a different value:
    
    ```
    reportid=x&reportid=y&newcomment=test
    ```
    
3. Send the request and observe which value the server uses
4. If the second value overrides the first (or if both are processed), this may allow you to bypass restrictions or inject into another user's context

## Example

Original request body:

```
reportid=1234&newcomment=hello
```

Polluted request body:

```
reportid=1234&reportid=9999&newcomment=hello
```

If the server processes `reportid=9999`, you may have added a comment to a report you don't own.

## Tips & Notes

- Different frameworks handle duplicate parameters differently:
    - PHP, Apache: use the last value
    - ASP.NET: concatenate values with a comma
    - Flask/Django: use the first value
- HPP can be combined with IDOR — use it to inject a second ID that the server acts on
- Also test in HTTP headers and JSON body arrays

## References

- [HackerOne Report #2293343](https://hackerone.com/reports/2293343)
- [PayloadsAllTheThings — HPP](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/HTTP%20Parameter%20Pollution)