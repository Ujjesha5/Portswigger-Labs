## Lab: Authentication Bypass via Flawed State Machine

## Category: Business Logic Vulnerabilities
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine

## Overview

The application's login process is a multi-step state machine: submit username/password, then (if valid) proceed to a second step such as verifying a security question or role selection before being granted a fully authenticated session. The server fails to enforce that all steps are completed in order — it's possible to skip the final step by navigating directly to the page that is only supposed to be reachable after it, tricking the state machine into granting access without completing authentication.

## Vulnerability Point Identified
Endpoint: the final step of the login flow (e.g. GET /role-selector or a post-verification landing page) which fails to check that the earlier steps of the state machine were actually completed for the current session.

## Analysis
1. Walk through the normal login flow — submit valid credentials, then observe the application redirect to an intermediate step (e.g. role selection or a "confirm identity" page) before reaching the authenticated home page.

2. Note the URL of the final page reached in the normal flow, and, in a fresh/unauthenticated session, attempt to navigate directly to that URL without first completing the login or intermediate step.
GET /role-selector HTTP/1.1

3. Observe whether the server grants the state associated with that step (e.g. lets you select an "Administrator" role) despite never having authenticated.

4. Complete the skipped step (e.g. choose the administrator role) and confirm the server now treats the session as fully authenticated with elevated privileges, without ever having supplied valid credentials.
Access the administrative functionality unlocked by this bypass, as directed by the lab.

![alt text](screenshots/5.1.png)

## Result

The lab is solved once the attacker reaches the authenticated/ administrative area having skipped a required step of the login state machine. PortSwigger marks the lab as Solved.

![alt text](screenshots/5.2.png)

## Key Concepts
- Multi-step authentication must enforce step order server-side: Each step's handler should verify that all prior steps were genuinely completed for the current session (e.g. via a server-tracked state flag), not merely assume the user reached it by following the intended sequence of pages.
"Security through sequential UI flow" is not real security: Relying on the fact that a page is normally only linked to after a prior step, rather than enforcing that server-side, allows any user who knows or guesses the URL to skip straight to it.
- State machines are a common source of logic flaws: Any process with multiple server-tracked states (checkout, onboarding, multi-factor login, approval workflows) needs explicit transition validation; otherwise, steps can be skipped, repeated, or reached out of order.