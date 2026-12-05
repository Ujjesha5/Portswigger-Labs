# Lab: Unprotected Admin Functionality with Unpredictable URL

**Category:** Access Control
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url

## Overview

This lab's admin panel is at a randomized, non-guessable URL rather than
a predictable path like `/admin` — but it still has **no real access
control**. The randomized path is the only thing standing between an
anonymous visitor and full admin functionality, and that path is leaked
elsewhere on the site. The goal is to find it and delete `carlos`.

## Vulnerability Point Identified

- **Endpoint:** `GET /admin-<random-string>` (exact value varies per lab
  instance)

## Analysis

1. Review the lab home page's source using Burp Suite or your web browser's developer tools.
Observe that it contains some JavaScript that discloses the URL of the admin panel.
Load the admin panel and delete carlos

![alt text](screenshots/2.1.png)

![alt text](screenshots/2.2.png)

## Result

The lab is solved once `carlos` is deleted via the admin panel discovered
through `robots.txt`. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/2.3.png)

## Key Concepts

- **Unpredictable URLs are not a substitute for authentication:** Even a
  genuinely hard-to-guess path provides no protection once it leaks
  through any other channel (robots.txt, JavaScript source, HTTP
  Referer leakage, link-sharing, etc.).
