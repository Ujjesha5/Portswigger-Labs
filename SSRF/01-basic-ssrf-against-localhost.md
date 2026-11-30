Lab: Basic SSRF Against the Local Server

**Category:** Server-Side Request Forgery (SSRF)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost

Overview

This lab has a "Check stock" feature on each product page. The stock checker
is implemented as a server-side call to an internal URL, and the URL is
partly controlled by the user. The goal of the lab is to use this feature to
perform a Server-Side Request Forgery (SSRF) attack that reaches an internal
admin interface on `localhost`, and delete the user `carlos`.

Vulnerability Point Identified

- **Endpoint:** `POST /product/stock`
- **Parameter:** `stockApi` (full URL of the internal stock API)

Analysis

1. Open the target lab instance and browse to any product page.
2. Click **Check stock** and intercept the resulting request in Burp Suite
3. Observe the request body contains a `stockApi` parameter, e.g.:
4. Send the request to Burp Repeater.
5. Edit the `stockApi` value so it points at `localhost` instead of the
   external stock host, keeping the rest of the path the same, e.g.:
   Payload: stockApi=http://localhost/product/stock/check?productId=1&storeId=1
6. Send the request. The response still returns stock data, confirming the
   server will fetch any URL you give it — this is the core SSRF primitive.
7. Probe for an internal admin interface by changing the path, e.g.:
   Payload: stockApi=http://localhost/admin
   The response reveals an admin panel with a **Delete user** action for
   `carlos`, including a direct delete URL 
8. Change the `stockApi` parameter to request the delete endpoint directly:
   Payload: stockApi=http://localhost/admin/delete?username=carlos
9. Send the request. The server-side request deletes the `carlos` user
   through the internal, otherwise-unreachable admin panel.

![alt text](screenshots/1.1.png)

The lab is solved once the `carlos` user is deleted via the internal admin
endpoint reached through the SSRF vector. PortSwigger marks the lab as

Key Concepts

- **SSRF (Server-Side Request Forgery):** Tricking a server into making HTTP
  requests to a destination of the attacker's choosing, including internal
  resources not directly reachable from the internet.
- **Trust boundary violation:** The application trusted a user-supplied URL
  as if it only ever pointed to the legitimate internal stock API.
- **Internal/admin surface exposure:** Internal services (`localhost`,
  admin panels) are often unauthenticated because they assume only trusted
  internal callers can reach them — SSRF breaks that assumption.
- **Remediation:** Use an allow-list of permitted hosts/schemes, disable
  following of attacker-controlled URLs entirely, or use a dedicated
  internal service with no user-controllable destination component.
