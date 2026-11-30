Lab: SSRF With Filter Bypass via Open Redirection Vulnerability

**Category:** Server-Side Request Forgery (SSRF)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection

Overview

This lab's stock checker only allows `stockApi` values whose host matches
an allow-list (the legitimate stock server). However, the site also hosts
an unrelated "next product" style feature that performs an **open
redirect**. Because the SSRF filter only validates the host of the
*initial* request and the underlying HTTP client follows redirects, the
open redirect can be chained to reach the internal admin panel and delete
`carlos`.

Vulnerability Point Identified

- **Endpoint 1 (SSRF):** `POST /product/stock`, parameter `stockApi` —
  validated against an allow-list of the expected stock host.
- **Endpoint 2 (Open Redirect):** a link/feature such as
  `GET /product/nextProduct?path=...` (or similar "back"/redirect
  parameter) that redirects the browser/server to an arbitrary
  attacker-supplied URL without validation.

Analysis

1. Trigger **Check stock**, intercept the request, send to Repeater, and
   confirm the allow-list filter blocks direct internal URLs

3. Craft a `stockApi` value pointing at the site's own open-redirect
   endpoint, with the redirect target set to the internal admin host

4. Send the request. The server fetches the allow-listed URL, receives a
   redirect response, follows it automatically, and ends up requesting the
   internal admin panel — returning its HTML in the stock-check response.

  ![alt text](screenshots/4.1.png)

5. Note the delete action, e.g. `/admin/delete?username=carlos`, and update
   the `path` parameter of the redirect chain to point there instead
   
6. Send the request — the chained redirect causes the internal delete
   endpoint to be called, removing `carlos`.

  ![alt text](screenshots/4.2.png)

Result

The lab is solved once `carlos` is deleted via the open-redirect-chained
SSRF. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/4.3.png)

Key Concepts

- **Allow-lists validate only the first hop:** If the HTTP client follows
  redirects, validating just the initial URL is insufficient — the final
  destination can be completely different.
- **Open redirects are not "just" a phishing risk:** They can be chained
  with SSRF to defeat host-based allow-listing entirely.
- **Chained vulnerabilities:** Two individually low/medium severity issues
  (open redirect + SSRF filter) combine into a high-impact exploit.
- **Remediation:** Disable automatic redirect-following for outbound
  server-side requests, or re-validate the destination host after every
  redirect hop against the allow-list; fix/remove the open redirect
  separately.
