# Race Condition

## What is it?

A race condition occurs when an application performs a check and then an action (check-then-act), and an attacker sends multiple requests simultaneously to exploit the gap between the check and the action. The server processes requests in parallel before it can enforce the business logic limit.

## When to look for it?

- Rate-limited actions: invitation limits, coupon codes, referral bonuses, free trial activations
- One-time-use tokens or vouchers
- Actions that depend on a count or balance check before executing

## Steps

1. Find an action that has a limit enforced (e.g. "you can send only 5 invitations")
2. Perform the action once normally and intercept the request in Burp Suite
3. Send the request to Burp **Repeater**
4. Duplicate the tab multiple times (`Ctrl + R`) to create parallel copies of the same request
5. Select all tabs and use **Send group in parallel** to fire them all simultaneously
6. Check the result — if more than the allowed number of actions were executed → **Race Condition confirmed**

## Example

> Platform rule: maximum 5 invitations per account

Steps:

- Intercept the "Send Invitation" request
- Duplicate it 10 times in Repeater
- Send all 10 in parallel
- If 6+ invitations are sent successfully → Race Condition

## Tips & Notes

- The Burp Suite **Turbo Intruder** extension is more powerful for race conditions than Repeater — it gives you fine-grained control over request timing
- Race conditions are also common in payment flows — always test discount codes and wallet top-ups
- Some servers are protected by database-level locks — if parallel requests all fail except one, the server is likely protected

## References

- [PortSwigger — Race Conditions](https://portswigger.net/web-security/race-conditions)
- [HackTricks — Race Condition](https://book.hacktricks.xyz/pentesting-web/race-condition)