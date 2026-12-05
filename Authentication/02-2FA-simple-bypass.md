# Lab: 2FA Simple Bypass

**Category:** Authentication (Multi-Factor)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass

## Overview

After a successful username/password login, this application redirects
the user to a second page requiring a 2FA verification code before
granting full access. However, the second-factor check is enforced only
at the **navigation/UI level** — the actual protected page itself never
re-verifies server-side that the 2FA step was completed. The goal is to
log in as `carlos` and reach their account page without ever submitting
a valid 2FA code.

## Vulnerability Point Identified

- **Endpoint:** `GET /my-account` (the protected post-login page)

## Analysis / Steps to Reproduce

1. Log in with `carlos`'s username and the known/provided password,
   intercepting the login request and response in Burp Suite.

2. Note that the server sets a session cookie and redirects to the 2FA
   verification page (`/login2`), **without** yet having confirmed the
   second factor.

3. Instead of submitting a 2FA code, simply navigate directly to the
   protected account page using the URL:
   
   GET /my-account
   
   using the session cookie obtained from the login step.

4. Observe the server returns the full, authenticated account page
   content for `carlos` — the 2FA step was never actually required to
   reach it.

## Result

The lab is solved once you access `carlos`'s account page without ever
completing the 2FA verification step. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/2.1.png)

## Key Concepts

- **Client-side flow enforcement is not server-side access control:**
  Redirecting the browser to a verification page only works as a
  security control if the *target* page itself also refuses to render
  unless that verification has actually been completed and recorded
  server-side.
- **Partial authentication state must be tracked server-side:** The
  session must explicitly record "password verified, 2FA not yet
  verified" and every protected endpoint must check for the fully
  verified state before granting access — not just the login endpoint
  that issues the redirect.
