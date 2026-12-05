# Lab: User Role Controlled by Request Parameter

**Category:** Access Control
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter

## Overview

After logging in, the application determines whether the current user is
an administrator using a value sent **by the client itself** — a cookie —
rather than something validated server-side against the actual account
record. The goal is to manipulate this value to gain admin access and
delete `carlos`.

## Vulnerability Point Identified

- **Mechanism:** A cookie such as `Admin=false` set after login.

## Analysis

1. Log in with the provided low-privilege credentials and intercept any
   subsequent request in Burp Suite.

![alt text](screenshots/3.1.png)

2. Note the cookie:
   ```
   Cookie: session=...; Admin=false
   ```

3. Send the request to Burp Repeater and change the cookie value:
   ```
   Cookie: session=...; Admin=true
   ```

![alt text](screenshots/3.2.png)

4. Send the request (or simply edit the cookie in the browser dev tools /
   a cookie-editing extension and reload) and navigate to `/admin`.

5. Use the panel's delete function to remove the user `carlos`.

![alt text](screenshots/3.3.png)

## Result

The lab is solved once `carlos` is deleted after escalating privileges via
the client-controlled `Admin` cookie. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/3.4.png)

## Key Concepts

- **Never trust client-supplied data for authorization decisions:**
  Cookies, hidden form fields, and request parameters are all fully
  under the client's control and can be modified freely — none of them
  are a valid substitute for a server-side permission check.
- **Role/permission state belongs server-side:** The authoritative
  record of a user's role should live in server-side session state or a
  database lookup tied to their authenticated identity, never in a value
  the client echoes back.
