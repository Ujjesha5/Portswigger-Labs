# Lab: Information Disclosure in Error Messages

**Category:** Information Disclosure
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages

## Overview

Submitting unexpected input to a product page's `productId` parameter
triggers a verbose, unhandled server error rather than a clean error
page. This verbose error reveals internal implementation details — in
this case, the exact version of a software framework/library in use. The
goal is to identify and submit that version string.

## Vulnerability Point Identified

- **Parameter:** `productId` (expects a numeric value)

## Analysis / Steps to Reproduce

1. Browse to a product page and note the normal request:
   
   GET /product?productId=1

2. Send the request to Burp Repeater and submit a non-numeric or
   otherwise malformed value for `productId`, e.g.:
  
   GET /product?productId=foo

![alt text](screenshots/1.1.png)

3. Send the request. The response returns an unhandled server error with
   a full stack trace, revealing internal details such as the exact
   framework/library name and version string.

4. Identify the exact version string shown in the stack trace.

5. Submit the version string via the lab's **"Submit solution"** button.

## Result

The lab is solved once the correct framework/library version disclosed in
the stack trace is submitted. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/1.2.png)

## Key Concepts

- **Verbose error messages are an information disclosure risk:** Stack
  traces, exception messages, and default error pages frequently reveal
  internal framework versions, file paths, database structure, or other
  implementation details that help an attacker plan further attacks
  (e.g. targeting known CVEs for the disclosed version).
- **Input validation prevents the underlying crash, not just the
  leak:** While disabling verbose errors hides the symptom, properly
  validating input types in the first place prevents the unhandled
  exception from occurring at all.
