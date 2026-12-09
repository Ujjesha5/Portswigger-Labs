# Lab: JWT Authentication Bypass via Flawed Signature Verification

**Category:** JSON Web Tokens (JWT)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification

## Overview

Unlike the previous lab, this server **does** attempt to verify JWT
signatures — but its verification logic has a critical flaw: it honors
the `alg` field declared in the token's own header to decide *how* to
verify it, including accepting the value `none`, which per the (poorly
designed) JWT specification means "this token is unsigned; don't verify
anything." An attacker can set this header value themselves and craft a
token the server will accept with no valid signature at all.

## Vulnerability Point Identified

- **Mechanism:** The `alg` field inside the JWT header.

## Analysis

1. Log in and capture the session cookie JWT in Burp Suite.

2. Decode the token's header and payload using Burp's JWT Inspector (or
   manually, base64url-decoding each segment):

3. Using Burp's JWT editor panel, select the built-in option to apply
   the **"none" algorithm attack** (Burp automates this), or manually
   craft the modified token:
   - Change the header to:
     ```json
     { "alg": "none", "typ": "JWT" }
     ```
   - Change the payload's `sub` claim to `administrator`.

![alt text](screenshots/2.1.png)

![alt text](screenshots/2.2.png)

4. Send the request to a protected endpoint (e.g. `/admin`) using this
   crafted token as the session cookie.

5. The server's verification logic sees `alg: none`, skips signature
   checking, and grants access as `administrator`.

![alt text](screenshots/2.3.png)

6. Use the admin panel to delete the user `carlos`.

![alt text](screenshots/2.4.png)

## Result

The lab is solved once `carlos` is deleted after forging an admin
identity via the `alg: none` bypass. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/2.5.png)

## Key Concepts

- **The `alg: none` vulnerability is a well-known, historically
  significant JWT implementation flaw:** It stems directly from the JWS
  specification itself supporting an "unsecured JWT" mode, which many
  early JWT libraries implemented without adequately restricting when a
  server-side verifier should ever accept it.
- **Never let the token dictate its own verification method:** The
  server — not the client-supplied token — must decide which algorithm
  (and which specific key) is acceptable for verification; trusting the
  `alg` header value from an untrusted token inverts this trust
  relationship entirely.
