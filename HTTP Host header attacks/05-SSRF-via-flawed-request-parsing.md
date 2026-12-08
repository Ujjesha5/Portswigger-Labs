# Lab: SSRF via Flawed Request Parsing

**Category:** HTTP Host Header Attacks
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing

## Overview

This lab is vulnerable to routing-based SSRF due to its flawed parsing of the request's intended host. You can exploit this to access an insecure intranet admin panel located at an internal IP address.

To solve the lab, access the internal admin panel located in the 192.168.0.0/24 range, then delete the user carlos.

## Vulnerability Point Identified

- **Request-line manipulation:** Sending a request using the
  **absolute-form** request target (normally reserved for requests sent
  through an explicit HTTP proxy) instead of the usual relative path,
  e.g.:
  ```
  GET https://attacker-collaborator-domain/ HTTP/1.1
  Host: YOUR-LAB-ID.web-security-academy.net
  ```

## Analysis

1.Observe that you can also access the home page by supplying an absolute URL in the request line as follows:

    GET https://YOUR-LAB-ID.web-security-academy.net/

2. Use Burp Collaborator to confirm that you can make the website's middleware issue requests to an arbitrary server in this way. For example, the following request will trigger an HTTP request to your Collaborator server:

    GET https://YOUR-LAB-ID.web-security-academy.net/
    Host: BURP-COLLABORATOR-SUBDOMAIN

3. Go to Intruder and deselect Update Host header to match target.
Use the Host header to scan the IP range 192.168.0.0/24 to identify the IP address of the admin interface. Send this request to Burp Repeater.

![alt text](screenshots/5.1.png)

4. In Burp Repeater, append /admin to the absolute URL in the request line and send the request. Observe that you now have access to the admin panel, including a form for deleting users.
Change the absolute URL in your request to point to /admin/delete. Copy the CSRF token from the displayed response and add it as a query parameter to your request. Also add a username parameter containing carlos

![alt text](screenshots/5.2.png)

5. Copy the session cookie from the Set-Cookie header in the displayed response and add it to your request.
Right-click on your request and select "Change request method". Burp will convert it to a POST request.
Send the request to delete carlos and solve the lab.

![alt text](screenshots/5.3.png)

## Result

![alt text](screenshots/5.4.png)

## Key Concepts

- **Request-line host vs. `Host` header are two different signals:**
  Most applications only ever look at the `Host` header, but any
  component that also parses an absolute-form request-target (a
  legitimate feature for proxy-style requests) introduces a second place
  a "destination host" can be specified — and a second place that must
  be validated consistently.
- **SSRF doesn't always come from an obvious user-input parameter:**
  Unlike the earlier "Check stock" SSRF labs, this vulnerability lives
  entirely in how the HTTP request itself is structured — no visible
  form field or API parameter is involved at all.
