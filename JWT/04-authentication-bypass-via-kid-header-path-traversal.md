# Lab: JWT Authentication Bypass via kid Header Path Traversal

**Category:** JSON Web Tokens (JWT)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-kid-header-path-traversal

## Overview

The `kid` (Key ID) header parameter tells a JWT verifier which specific
key, among several it manages, should be used to check a token's
signature — commonly implemented by looking up a file on disk named
after the `kid` value. This server builds a filesystem path directly from
the attacker-controlled `kid` value with no sanitization, allowing path
traversal. By pointing `kid` at a predictable file whose contents are
known (or empty), an attacker can force the server to "verify" a
self-signed token using a key value they fully control.

## Vulnerability Point Identified

- **Mechanism:** The `kid` header parameter of the JWT, used server-side
  to construct a file path for the key-lookup, e.g. something
  conceptually like `/app/keys/<kid>.key`.

## Analysis / Steps to Reproduce

1. Log in and capture the session cookie JWT, decoding it in Burp's JWT
   Inspector to confirm it uses a symmetric algorithm (e.g. `HS256`) and
   has a `kid` header parameter referencing a key filename.

2. In Burp's JWT editor panel, modify the `kid` header value to a path
   traversal sequence pointing at a predictable, known-empty file, e.g.:
   ```json
   { "alg": "HS256", "kid": "../../../../../../../dev/null", "typ": "JWT" }
   ```
   (Adjust the number of `../` segments as needed to reach the
   filesystem root for this lab's environment.)

3. Modify the payload's `sub` claim to `administrator`.

 ![alt text](screenshots/4.1.png)

4. Sign the modified token using **HS256 with an empty string as the
   secret key** — since `/dev/null` is an empty file, the server will
   read zero bytes as "the key" when it resolves `kid` to that path,
   matching a token you sign yourself using an empty secret. Burp's JWT
   editor panel lets you specify a custom symmetric key (set it to an
   empty value) when re-signing.

5. Send a request to a protected endpoint (e.g. `/admin`) using this
   forged token as the session cookie.

6. The server resolves `kid` via path traversal to the empty file,
   reads an empty key, verifies your token's signature (which you also
   signed with an empty key) successfully, and grants access as
   `administrator`.

![alt text](screenshots/4.2.png)

7. Use the admin panel to delete the user `carlos`.

![alt text](screenshots/4.3.png)

## Result

The lab is solved once `carlos` is deleted after forging an admin
identity via the `kid` header path traversal. PortSwigger marks the lab
as **Solved**.

![alt text](screenshots/4.4.png)

## Key Concepts

- **`kid` is just as attacker-controllable as any other JWT header
  field, and just as dangerous if misused for file-path construction:**
  Any time an untrusted value is used to build a filesystem path, the
  classic path traversal risk applies — regardless of whether that value
  lives in a URL parameter or a JWT header.
- **Predictable, known-content files make this attack practical:**
  `/dev/null` (reliably empty on Unix-like systems) is a convenient
  traversal target because the attacker can be certain of its exact
  content (nothing) without needing any other information disclosure.
