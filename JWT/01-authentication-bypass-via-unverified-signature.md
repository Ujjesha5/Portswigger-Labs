# Lab: JWT Authentication Bypass via Unverified Signature

**Category:** JSON Web Tokens (JWT)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature

## Overview

This application uses a JWT stored in a session cookie to represent the
authenticated user. The server decodes and reads the claims from this
token — but never actually **verifies its signature** before trusting
those claims. This means any client can freely modify the token's
payload (e.g. changing which user it represents) and the server will
accept it without complaint, since it never checks whether the signature
is still valid for the new content.

## Vulnerability Point Identified

- **Mechanism:** A JWT stored in the session cookie, used to identify
  the current user ( via a `sub` claim).

## Analysis

1. Log in with the low-privilege credentials provided and inspect the
   resulting session cookie — it's a JWT, structured as three
   base64url-encoded segments separated by dots
   (`header.payload.signature`).

2. Use Burp's built-in JWT decoder (available in the Inspector panel when
   a JWT is detected in a request) or an external tool to decode the
   payload and view its claims, e.g.:

![alt text](screenshots/1.1.png)

3. Modify the `sub` claim to `administrator` directly within Burp's JWT
   editor panel (which handles re-encoding the modified payload back
   into base64url automatically), **leaving the existing signature
   segment completely unchanged**.

4. Send the request with this modified token (invalid signature, but
   unchecked) to a protected endpoint, e.g. `/admin`.

5. The server accepts the token and grants access as `administrator`,
   since it never validated the signature against the new payload.

![alt text](screenshots/1.2.png)

6. Use the admin panel to delete the user `carlos`.

![alt text](screenshots/1.3.png)

## Result

The lab is solved once `carlos` is deleted after forging an admin
identity via the unverified JWT signature. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/1.4.png)

## Key Concepts

- **A JWT's security guarantee depends entirely on signature
  verification being enforced:** The format itself (base64url-encoded
  JSON plus a signature) provides no security on its own — anyone can
  decode and re-encode the payload; only a correctly-verified signature
  prevents tampering.
