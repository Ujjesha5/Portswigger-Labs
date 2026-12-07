## Lab: Excessive Trust in Client-Side Controls

## Category: Business Logic Vulnerabilities
## Difficulty: Apprentice
Lab link: https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls

## Overview

The shopping-cart checkout flow relies on a price value that is submitted from the client (e.g. a hidden form field or parameter) when adding an item to the cart or proceeding to checkout, rather than looking up the authoritative price server-side. Because the server trusts this client-supplied value, an attacker can alter it before submission to purchase an expensive item for an arbitrary, much lower price.

## Vulnerability Point Identified
Endpoint: POST /cart (add-to-cart request), which accepts a price parameter from the client alongside the productId and quantity.

## Analysis
1. Add the target high-value product to the cart and intercept the POST /cart request in Burp Suite, observing a price parameter included in the request body.
POST /cart HTTP/1.1
...
productId=1&redir=PRODUCT&quantity=1&price=1337

2. Confirm the server does not re-validate this price against its own catalog by modifying the value and forwarding the request.
Change the price parameter to a minimal value (e.g. price=1) and forward the request.

![alt text](screenshots/1.1.png)

3. Proceed to checkout and confirm the cart reflects the manipulated, drastically reduced price for the item.

![alt text](screenshots/1.2.png)

Complete the purchase at the tampered price, satisfying the lab's objective of buying the item for less than its listed cost.

## Result

The lab is solved once the target product is successfully purchased at the attacker-controlled, reduced price. PortSwigger marks the lab as Solved.

![alt text](screenshots/1.3.png)

## Key Concepts
- Client-side data is never trustworthy: Any value submitted by the browser — hidden fields, cookies, or request parameters — can be freely modified by the user before it reaches the server and must be re-validated server-side.
- Prices and other authoritative values must be looked up, not accepted: Sensitive values like price, discount, or role should be derived from a trusted server-side source (e.g. a database lookup by product ID) rather than carried end-to-end from the client.
- Business logic flaws often require no "exploit" at all: Unlike memory corruption or injection bugs, this class of vulnerability is exploited simply by changing a legitimate parameter to a value the developers didn't anticipate.