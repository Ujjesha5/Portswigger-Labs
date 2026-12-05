# Lab: Password Reset Broken Logic

**Category:** Authentication (Other Mechanisms)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic

## Overview

The password reset flow emails the user a link containing a reset token,
which is then submitted alongside a `username` parameter when setting the
new password. The server validates that the token is genuinely valid (not
guessable, not reused) — but critically, it never checks that the
submitted token actually **belongs to** the submitted username. The goal
is to use your own, legitimately-issued reset token to reset the
password of `carlos` instead of your own account.

## Vulnerability Point Identified

- **Endpoint:** `POST /forgot-password` (request a reset) and the
  subsequent reset-submission endpoint, e.g.
  `POST /forgot-password?temp-forgot-password-token=<token>`
- **Parameters:** `username` and `temp-forgot-password-token` 

## Analysis

1. Trigger a password reset for your own account (e.g. `wiener`) via the
   "Forgot password" form.


2. Open the lab's built-in email client and retrieve the reset link sent
   to you, noting the token value in the URL, e.g.:

![alt text](screenshots/3.1.png)

3. Open that link and proceed to the "set new password" step; intercept
   the final submission request in Burp Suite. Note the body includes
   both the `username` and the `temp-forgot-password-token` as separate

4. Send the request to Burp Repeater and change the `username` parameter
   to `carlos`, keeping your own valid token unchanged:

![alt text](screenshots/3.2.png)

5. Send the request. Because the server validates only that the token
   itself is valid (and never checks it's bound to `carlos`), the
   password for `carlos`'s account is reset to your chosen value.

6. Log in as `carlos` using the new password you just set.

## Result

The lab is solved once you successfully log in as `carlos` after resetting
their password via the broken reset logic. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/3.3.png)

## Key Concepts

- **Tokens must be cryptographically bound to their subject:** A valid,
  unguessable reset token is meaningless as a security control if the
  server doesn't also verify it was issued specifically for the username
  it's being submitted alongside.
- **Splitting identity and credential across separate parameters is
  risky:** Combining the username and token into a single, signed,
  tamper-evident value (rather than two independently-submittable fields)
  would have prevented this exact mismatch.
- **This is a logic flaw, not a cryptographic weakness:** The token
  itself may be perfectly strong and unguessable — the bug is purely in
  the missing binding/ownership check during validation.
