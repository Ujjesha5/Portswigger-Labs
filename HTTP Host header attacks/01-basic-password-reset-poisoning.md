# Lab: Basic Password Reset Poisoning

**Category:** HTTP Host Header Attacks
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-basic-password-reset-poisoning

## Overview

This is the foundational Host header password reset poisoning attack,
without any intervening middleware or secondary header to work around:
the application builds the password reset link emailed to a user
directly from the request's `Host` header. The goal is to trigger a
password reset for `carlos`, poison the `Host` header so the reset link
points to an attacker-controlled domain, capture the reset token, and use
it to take over `carlos`'s account.

## Vulnerability Point Identified

- **Endpoint:** `POST /forgot-password`

## Analysis / Steps to Reproduce

1. Submit a password reset request for the victim username `carlos` and
   intercept it in Burp Suite.

2. Send the request to Burp Repeater and modify the `Host` header to
   point at the lab's exploit server

![alt text](screenshots/1.1.png)

3. Send the request. The application processes the reset for `carlos`
   and emails a reset link built using the poisoned `Host` value

4. Check the exploit server's access log (the simulated victim "clicking"
   the link, or the email delivery mechanism the lab uses) to retrieve
   the valid reset token intended for `carlos`.

![alt text](screenshots/1.2.png)

5. Use the captured token against the **real** application to set a new
   password for `carlos`:

![alt text](screenshots/1.3.png)

6. Log in as `carlos` using the new password.

## Result

The lab is solved once you successfully log in as `carlos` after resetting
their password via the Host-header-poisoned reset link. PortSwigger marks
the lab as **Solved**.

![alt text](screenshots/1.4.png)

## Key Concepts

- **Never trust the `Host` header for security-sensitive URL
  generation:** Unlike most headers, `Host` is set by the client on every
  request and is trivially attacker-controlled — building absolute URLs
  (especially ones containing sensitive tokens) from it is inherently
  risky.
