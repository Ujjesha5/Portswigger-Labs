# Lab: Information Disclosure on Debug Page

**Category:** Information Disclosure
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page

## Overview

The application exposes a debugging endpoint that was presumably left
enabled from development and never removed in production. This page
reveals internal application configuration — including a secret key used
elsewhere in the application — to any visitor who finds it. The goal is
to locate the debug page and recover the leaked secret.

## Vulnerability Point Identified

- **Endpoint:** a hidden debug/diagnostic path (e.g. `/cgi-bin/...`,
  `/debug`, a framework-specific diagnostics route).

## Analysis

1. Review the site's pages and any linked static resources (JavaScript
   files, HTML comments) for hints of hidden paths

2. Request the discovered (or guessed, based on common debug-endpoint
   naming conventions for the framework in use) debug path directly,

![alt text](screenshots/2.1.png)

3. Inspect the debug page's output for sensitive configuration values —
   in this lab, a secret key used by the application (e.g. for signing
   cookies or tokens).

![alt text](screenshots/2.2.png)

4. Copy the disclosed secret key value.

5. Submit it via the lab's **"Submit solution"** button.

## Result

The lab is solved once the secret key disclosed on the debug page is
correctly submitted. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/2.3.png)

## Key Concepts

- **Debug/diagnostic endpoints should never ship to production:** Tools
  like `phpinfo()`, framework actuator/diagnostics routes, or custom
  debug dashboards are invaluable during development but routinely leak
  secrets, environment details, and internal architecture if left
  reachable in production.
- **Secrets leaked this way can enable further attacks:** A disclosed
  signing/secret key can often be used to forge valid session tokens,
  cookies, or other signed data, turning an "information disclosure" bug
  into full authentication bypass.
- **Discovery techniques matter:** Checking `robots.txt`, HTML comments,
  linked JavaScript, and common framework-specific debug paths are all
  standard reconnaissance steps for finding forgotten debug endpoints.
