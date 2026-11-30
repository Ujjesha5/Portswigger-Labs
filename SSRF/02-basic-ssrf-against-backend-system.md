Lab: Basic SSRF Against Another Back-End System

**Category:** Server-Side Request Forgery (SSRF)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system

Overview

Like the localhost lab, this application has a "Check stock" feature that
makes a server-side request to a URL supplied by the client. This time the
goal is to pivot to a *different internal host* on the same private network
(rather than `localhost`) and reach an unauthenticated internal admin
interface to delete the user `carlos`.

Vulnerability Point Identified

- **Endpoint:** `POST /product/stock`
- **Parameter:** `stockApi`

Analysis

1. Visit a product page and trigger **Check stock**, capturing the request
   in Burp Suite and sending it to Repeater.
2. Confirm the `stockApi` parameter controls the destination URL, e.g.:
   stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=1&storeId=1
3. Because the back-end admin system sits on the same internal subnet as the
   stock server, scan for it by iterating likely private IP addresses on a
   common internal port
4. Run the attack and sort by response length/status to spot the host that
   returns an admin panel (HTTP 200 with distinct body) instead of a
   connection error or stock-check response.

5. Send that request to Repeater and confirm it returns an internal admin
   panel
   with a visible **Delete user** control for `carlos` and a delete path
   such as `/admin/delete?username=carlos`.

6. Change the `stockApi` value to call the delete endpoint directly:
   
   stockApi=http://192.168.0.X:8080/admin/delete?username=carlos
   
7. Send the request — the internal back-end system deletes `carlos`.

Result

The lab is solved once `carlos` is deleted via the discovered internal
admin host

Key Concepts

- **Internal network pivoting via SSRF:** A vulnerable server can be used
  as a proxy to reach *other* internal hosts, not just itself.
- **Automated host discovery:** Burp Intruder can brute-force private IP
  ranges through the SSRF vector to map internal infrastructure from the
  outside.
- **Implicit trust inside a perimeter:** Many internal services skip
  authentication because they assume only internal, trusted callers can
  reach them — a single SSRF bug anywhere undermines that assumption for
  the whole internal network.
- **Remediation:** Network segmentation, allow-listing destinations,
  enforcing authentication on internal services regardless of source, and
  disabling raw/arbitrary server-side HTTP calls driven by user input.
