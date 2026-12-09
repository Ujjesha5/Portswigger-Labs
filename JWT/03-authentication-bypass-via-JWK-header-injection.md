# Lab: JWT Authentication Bypass via JWK Header Injection

**Category:** JSON Web Tokens (JWT)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jwk-header-injection

## Overview

JWTs signed with an asymmetric algorithm (like RS256) are normally
verified using a public key the server already trusts and has configured
in advance. The `jwk` (JSON Web Key) header parameter, however, allows a
token to **embed its own public key directly** — intended for scenarios
where the verifier doesn't have a pre-shared key. This server's
verification logic accepts and uses whatever key is embedded in the
token's own `jwk` header, rather than only trusting its own pre-configured
key(s) — letting an attacker generate their own key pair, sign a forged
token with their private key, and have the server "verify" it
successfully using the matching public key the attacker supplied
alongside it.

## Vulnerability Point Identified

- **Mechanism:** The `jwk` header parameter of the JWT, used by a
  permissive verification implementation to source the public key for
  signature checking.

## Analysis

1. Log in and capture the session cookie JWT, decoding it in Burp's JWT
   Inspector to confirm it uses an asymmetric algorithm (e.g. `RS256`).

2. In Burp's JWT editor panel, use the built-in **"JWS"** attack options
   to generate a new RSA key pair and automatically embed the
   corresponding public key as a `jwk` header parameter within the token
   (Burp's JWT Editor extension provides this as a guided option,
   handling the key generation and embedding for you).

3. Modify the payload's `sub` claim to `administrator`.

![alt text](screenshots/3.1.png)

4. Have Burp sign the modified token using the **newly generated private
   key** (the one whose matching public key is now embedded in the
   token's `jwk` header), producing a token with a technically valid
   signature — verifiable only against a key the attacker themselves
   created and provided.

5. Send a request to a protected endpoint (e.g. `/admin`) using this
   forged token as the session cookie.

6. The server reads the `jwk` header, uses the embedded (attacker-
   supplied) public key to verify the signature, finds it valid (because
   it matches the attacker's own key pair), and grants access as
   `administrator`.

![alt text](screenshots/3.2.png)

7. Use the admin panel to delete the user `carlos`.

![alt text](screenshots/3.3.png)

## Result

The lab is solved once `carlos` is deleted after forging an admin
identity via the injected `jwk` header. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/3.4.png)

## Key Concepts

- **A verifier must never trust a key supplied by the thing it's
  verifying:** The entire point of asymmetric signature verification is
  that the verifier already independently trusts a specific public key —
  if the token can simply supply its own key and have that be trusted,
  the verification step provides no security whatsoever.
- **`jwk`/`jku` header injection is a well-documented JWT attack class:**
  Both the embedded-key (`jwk`) and the key-URL (`jku`, used in a related
  attack) variants share the same root flaw — the server resolves the
  verification key from attacker-influenced data within the token
  itself.
