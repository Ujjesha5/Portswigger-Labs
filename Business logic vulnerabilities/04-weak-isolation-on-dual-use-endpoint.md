## Lab: Weak Isolation on Dual-Use Endpoint

## Category: Business Logic Vulnerabilities
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-weak-isolation-on-dual-use-endpoint

## Overview

A single endpoint is reused for two different purposes — one that requires the user's current password (e.g. "change password" during an authenticated session) and another used during an unauthenticated or low-trust flow (e.g. "set a new password" from within a password reset journey). The server fails to properly distinguish which flow the request belongs to, and in particular lets the "no current password required" variant be invoked with an arbitrary target username, enabling an attacker to reset another user's password without authenticating as them.

## Vulnerability Point Identified
Endpoint: the shared "change password" endpoint, which accepts an optional current-password parameter and a username parameter, and treats the request as the low-trust "my account is already verified, set my new password" flow whenever current-password is omitted — without checking that username matches the requester's own identity in that context.

## Analysis
1. Walk through the legitimate "my account" change-password flow while authenticated, and separately the password-reset-confirmation flow, observing that both ultimately post to the same endpoint, with the reset flow omitting the current-password field.
POST /my-account/change-password HTTP/1.1
...
username=wiener&new-password-1=newpass&new-password-2=newpass

![alt text](screenshots/4.1.png)

2. While authenticated as a low-privileged user, submit a request to this endpoint omitting current-password but setting username to the target victim (e.g. carlos), instead of your own username.

![alt text](screenshots/4.2.png)

3. Confirm the server accepts the request and resets the target user's password, since it only checks for the presence/absence of current-password to decide the flow, not whether username really belongs to the authenticated session.

4. Log out, then log back in as the victim using the newly set password to confirm the account takeover succeeded.
Access the victim's account (e.g. carlos's account page) as directed by the lab to confirm the takeover.

![alt text](screenshots/4.3.png)

## Result

The lab is solved once the attacker successfully logs into the victim's account using the password they set via the dual-use endpoint. PortSwigger marks the lab as Solved.

![alt text](screenshots/4.4.png)

## Key Concepts
- Reusing one endpoint for two trust levels is inherently risky: When the same code path serves both an authenticated, "prove you know the old password" flow and a lower-trust flow, any ambiguity in how the server tells them apart can be exploited to use the weaker path's privileges in the stronger path's context.
- Target identity must always be derived from the authenticated session, not from a request parameter: Allowing username to be freely set independent of the session identity turns a self-service feature into an arbitrary-account-takeover primitive.
- Implicit flow-detection logic is fragile: Deciding "which flow is this?" based on the mere presence or absence of a field is a weak substitute for explicit, server-enforced state tracking of what stage of a process the user is legitimately in.