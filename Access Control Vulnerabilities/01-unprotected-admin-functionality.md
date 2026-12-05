# Lab: Unprotected Admin Functionality

**Category:** Access Control
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

## Overview

This lab's admin panel exists at a predictable URL and has **no access
control at all** — there's no login check, role check, or session
validation guarding it. The goal is simply to locate it and use it to
delete the user `carlos`.

## Vulnerability Point Identified

- **Endpoint:** `GET /admin`

## Analysis 

1. Browse to robots.txt to find the admin URL

![alt text](screenshots/1.1.png)

2. browse to given URL

3. The panel loads immediately, fully unauthenticated, showing user
   management controls including a **Delete** action.

![alt text](screenshots/1.2.png)

4. Use the panel's delete control to remove the user `carlos`.

## Result

The lab is solved once `carlos` is deleted via the unprotected admin
panel. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/1.3.png)

## Key Concepts

- **Security by obscurity is not access control:** Simply not linking to
  a sensitive page from the UI provides no real protection if the URL
  itself isn't also access-controlled server-side.
- **Missing function-level access control:** A classic OWASP Top 10
  category — authorization checks must be enforced on every sensitive
  endpoint, not inferred from the UI not exposing a link to it.
