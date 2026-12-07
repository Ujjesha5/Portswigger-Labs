## Lab: Modifying Serialized Objects

## Category: Insecure Deserialization
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects

## Overview

The application stores a serialized PHP object representing the user's session/account (including an admin flag) in a cookie. Because the cookie's value is not integrity-protected, an attacker who understands PHP's serialization format can simply edit the admin flag in the serialized string and resubmit it, having the server deserialize an object that grants administrative access.

## Vulnerability Point Identified
Endpoint: any authenticated request that sends the session cookie containing the Base64-encoded, serialized PHP object (e.g. Cookie: session=...).

## Analysis
1. Log in as a low-privileged user and inspect the session cookie; decode it from Base64 to reveal a PHP serialized object such as:
O:4:"User":2:{s:8:"username";s:7:"wiener";s:5:"admin";b:0;}

![alt text](screenshots/1.1.png)

2. Identify the admin field and its boolean value (b:0; for false).
Edit the field to b:1;, re-encode the modified object to Base64, and replace the session cookie with the tampered value.

3. Reload the application (e.g. the account page) with the modified cookie and confirm the server now treats the session as an administrator (e.g. an admin panel link/page appears).

![alt text](screenshots/1.2.png)

4. Navigate to the admin panel and delete the target user (e.g. carlos) as instructed by the lab.

![alt text](screenshots/1.3.png)

## Result

The lab is solved once the admin-only action (deleting the specified user) is successfully performed using the forged admin session. PortSwigger marks the lab as Solved.

![alt text](screenshots/1.4.png)

## Key Concepts
- Serialized objects sent to the client are inherently untrusted: Any serialized state stored client-side (in a cookie, hidden field, etc.) can be inspected and tampered with unless it is cryptographically signed/encrypted and verified server-side.
- PHP's serialization format is human-readable and easy to tamper with: Unlike opaque tokens, PHP's O:/s:/b: notation can be edited by hand once its structure is understood, with no special tooling required.
- Authorization decisions must never rely on client-controlled state: Privilege flags such as admin should be derived and verified