# Lab: Web Cache Poisoning via Ambiguous Requests

**Category:** HTTP Host Header Attacks
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-web-cache-poisoning-via-ambiguous-requests

## Overview

This lab combines Host header manipulation with web cache poisoning: the
front-end cache and the back-end application server **disagree about
which `Host` header value is authoritative** when a request supplies more
than one (or a duplicated/malformed one). This ambiguity can be exploited
to make the cache store a response generated using an attacker-controlled
host — poisoning the cache for every subsequent visitor.

## Vulnerability Point Identified

- **Endpoint:** `GET /` (the cached home page)
- **Ambiguous input:** sending two `Host` headers in a single request,
  e.g.:
  ```
  Host: YOUR-LAB-ID.web-security-academy.net
  Host: attacker-domain
  ```

## Analysis

1. Confirm the home page reflects the `Host` header into the response
   somewhere (e.g. in a resource URL or canonical link tag), and confirm
   the response is cached (via a cache-status indicator header on
   repeated requests).

![alt text](screenshots/3.1.png)

2. In Burp Repeater, send a request with two `Host` headers — the
   legitimate one first, then an attacker-controlled one pointing at the
   exploit server

![alt text](screenshots/3.2.png)

3. Send the request and inspect the response. If the back-end used the
   second `Host` value to build a reflected resource URL, the response
   now contains a reference to your exploit server domain, while the
   cache likely stored this response under a normal-looking cache key
   (based on the first `Host`).

4. Host a malicious script (or confirm the exploit server returns
   something detectable) at the referenced path on your exploit server,
   so that any visitor loading the poisoned, cached page will fetch and
   execute attacker-controlled content from it.

![alt text](screenshots/3.3.png)

5. Send a plain, ordinary follow-up request (single, legitimate `Host`
   header only) to confirm the cache now serves the poisoned response to
   anyone

![alt text](screenshots/3.4.png)

## Result

The lab is solved once the cache is confirmed to serve content poisoned
via the ambiguous duplicate-Host request to an ordinary subsequent
visitor. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/3.5.png)

## Key Concepts

- **Request ambiguity is the real root cause:** Any time two components
  in a chain (cache and application, or front-end and back-end) can
  interpret the same raw request differently, an attacker can exploit the
  gap between what each component "believes" the request means.
- **Duplicate headers are a classic ambiguity trigger:** The HTTP spec is
  often vague or permissive about duplicate headers, and different
  implementations resolve the ambiguity inconsistently (first value wins,
  last value wins, values are concatenated, etc.) — this inconsistency is
  exactly what request-smuggling and cache-poisoning attacks exploit.
- **Severity:** Because the poisoned response is cached and served to
  every subsequent visitor, a single successful attack can affect large
  numbers of users without any further attacker interaction.
