# Lab: Host Header Authentication Bypass

**Category:** HTTP Host Header Attacks
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass

## Overview

The application contains hidden, undocumented logic that implicitly
trusts requests which appear to originate from `localhost` — likely a
leftover internal debugging/admin-access shortcut — by checking whether
the request's `Host` header equals `localhost`. Since `Host` is fully
attacker-controlled, this "internal trust" check can be trivially
satisfied from the outside. The goal is to use this to reach the admin
panel and delete `carlos`.

## Vulnerability Point Identified

- **Endpoint:** `GET /admin`

## Analysis / Steps to Reproduce

1. Request the admin panel directly and confirm it's blocked:
 
![alt text](screenshots/2.1.png)

2. Send the request to Burp Repeater and change the `Host` header to
   `localhost`

3. Send the request. The server now treats the request as coming from a
   trusted internal source and grants access to the admin panel.

![alt text](screenshots/2.2.png)

4. Use the panel's delete function to remove the user `carlos`.

![alt text](screenshots/2.3.png)

## Result

The lab is solved once `carlos` is deleted after bypassing authentication
via the spoofed `Host: localhost` header. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/2.4.png)

## Key Concepts

- **IP/hostname-based implicit trust is fundamentally unreliable at the
  application layer:** A `Host` header value is just a string the client
  chooses to send — it carries no cryptographic or network-level
  guarantee about where the request actually originated from.
- **"Internal-only" shortcuts are a recurring source of bypasses:**
  Debug/admin backdoors intended only for internal use, gated purely on
  an easily-spoofed signal (a header, a hardcoded "trusted" value),
  reappear across many real-world vulnerabilities, not just Host header
  attacks.
