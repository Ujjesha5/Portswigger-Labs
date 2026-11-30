Lab: SSRF With Blacklist-Based Input Filter

**Category:** Server-Side Request Forgery (SSRF)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter

Overview

This lab's stock-check feature again accepts a user-controlled `stockApi`
URL, but the developers added a filter that blocks obvious SSRF attempts —
rejecting strings like `localhost` and `127.0.0.1`. The goal is to bypass
this blacklist and reach the internal admin interface to delete `carlos`.

Vulnerability Point Identified

- **Endpoint:** `POST /product/stock`
- **Parameter:** `stockApi`

Analysis

1. Trigger **Check stock**, intercept the request, and send it to Repeater.

2. Try `127.0.0.1` — blocked.
![alt text](screenshots/3.1.png)

4. Bypass the filter using an alternate representation of the loopback
   address that still resolves to `127.0.0.1` but doesn't match the
   blacklist string, e.g.:
   
   stockApi=http://127.1/admin
   
   This short-form IPv4 address is still parsed as `127.0.0.1` by the
   underlying HTTP client but slips past a naive string-match filter.

![alt text](screenshots/3.2.png)

5. Confirm the admin panel is returned, revealing the delete action for
   `carlos`, e.g. path `/admin/delete?username=carlos`.

![alt text](screenshots/3.3.png)

6. Modify `stockApi` to call the delete endpoint via the same bypass host:
   
   stockApi=http://127.1/admin/delete?username=carlos
   
7. Send the request — `carlos` is deleted.
![alt text](screenshots/3.4.png)

Result

The lab is solved once `carlos` is deleted using the blacklist-bypassing
payload. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/3.5.png)

Key Concepts

- **Blacklist filters are brittle:** Any filter that matches on literal
  strings can be bypassed with alternative but equivalent encodings
  (short-form IPs, decimal/octal/hex IP notation, IPv6 loopback `::1`,
  DNS names that resolve to the blocked IP, etc.).
- **URL parser inconsistencies:** Many bypasses rely on the fact that the
  filter and the actual HTTP client parse/normalize URLs differently.
- **Defense in depth needed:** Relying purely on denying known-bad input
  is weaker than validating against a strict allow-list of expected hosts.
- **Remediation:** Use allow-lists instead of blacklists, validate the
  resolved IP address (post-DNS) against the allow-list immediately before
  the request is made, and disable redirects/alternate protocol handling.
