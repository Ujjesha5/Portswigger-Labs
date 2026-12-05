# Lab: Authentication Bypass via Information Disclosure

**Category:** Information Disclosure
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass

## Overview

A front-end load balancer or reverse proxy sits in front of this
application and injects a special, implicitly-trusted header
(`X-Custom-IP-Authorization`) into every request it forwards to the
back-end, intended to identify traffic as coming from a trusted internal
source. Normally an external attacker has no way of knowing this header
exists or what value it carries — but the server supports the HTTP
`TRACE` method, which **echoes the entire received request back in the
response**, including headers added by the intermediate proxy after the
original request left the client. This leaks the exact header (and
trusted value) needed to bypass authentication entirely.

## Vulnerability Point Identified

- **Endpoint:** any endpoint supporting the `TRACE` HTTP method, used here
  against the admin panel's path.
- **Header disclosed:** `X-Custom-IP-Authorization` — added by the
  front-end for trusted-IP-based access control, then unintentionally
  echoed back via `TRACE`.

## Analysis

1. Send a `TRACE` request to the same path:

   TRACE /admin HTTP/1.1

![alt text](screenshots/4.1.png)

3. Inspect the response body — it echoes back the full request exactly
   as the back-end server received it, which includes a header the
   front-end/proxy silently added before forwarding, e.g.:
   
   X-Custom-IP-Authorization: 192.0.2.55
   
   This reveals both the header's name and the specific value the
   back-end treats as "trusted."

4. Craft a normal `GET /admin` request, this time manually adding the
   disclosed header and value yourself:
   
   GET /admin HTTP/1.1
   Host: YOUR-LAB-ID.web-security-academy.net
   X-Custom-IP-Authorization: 127.0.0.1

![alt text](screenshots/4.2.png)

5. Send the request. The back-end now treats you as a trusted internal
   caller and grants access to the admin panel without requiring any
   login at all.

6. Use the panel to delete the user `carlos`.

![alt text](screenshots/4.3.png)

## Result

The lab is solved once `carlos` is deleted after bypassing authentication
using the header disclosed via `TRACE`. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/4.4.png)

## Key Concepts

- **The HTTP `TRACE` method is a legacy debugging feature with real
  security risk:** Because it reflects the exact request the server
  received, it can leak headers added by intermediate proxies/load
  balancers that were never meant to be visible to the original client —
  including security-sensitive trust tokens.
- **IP/header-based implicit trust is fragile:** Any mechanism that
  grants access based on "this specific header must have been added by
  our trusted proxy" is only as secure as that header staying
  genuinely secret — if it ever leaks through any channel, the entire
  trust model collapses.
- **Information disclosure can directly enable authentication bypass:**
  This lab is a clear example of a "low severity" information leak
  (an echoed request) combining with a separate design assumption (an
  implicitly trusted header) to produce a critical, authentication-free
  compromise.
