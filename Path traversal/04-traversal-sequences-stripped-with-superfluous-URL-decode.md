# Lab: File Path Traversal, Traversal Sequences Stripped with Superfluous URL-Decode

**Category:** File Path Traversal (Directory Traversal)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode

## Overview

This lab's filter checks the `filename` parameter for literal `../`
sequences *before* using it — but the application then performs an
**additional, superfluous URL-decode** on the value after the check has
already passed, right before using it to open a file. By double
URL-encoding the traversal payload, the first (implicit, framework-level)
decode reveals a value that still doesn't look like a traversal sequence
to the filter, but the second, superfluous decode step reconstitutes the
real `../` sequence just before the file is opened.

## Vulnerability Point Identified

- **Endpoint:** `GET /image?filename=<value>`

## Analysis

1. Confirm the plain and single-URL-encoded traversal payloads are both
   blocked:
   
   GET /image?filename=../../../etc/passwd
   GET /image?filename=..%2f..%2f..%2fetc/passwd

2. Double URL-encode the traversal sequence — encode the `%` characters
   of the already-encoded payload a second time (`%` becomes `%25`), so
   `..%2f` becomes `..%252f`:
   
   GET /image?filename=..%252f..%252f..%252fetc/passwd

3. Send the request. The framework's automatic decode turns
   `..%252f` into `..%2f` — which still doesn't match a literal `../`, so
   the filter lets it through. The application's own superfluous second
   decode step then turns `..%2f` into `../`, and the file is opened using
   the now-fully-resolved traversal path.

![alt text](screenshots/4.1.png)

## Result

The lab is solved once `/etc/passwd` is retrieved via the double
URL-encoded traversal payload. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/4.2.png)

## Key Concepts

- **Decoding order and count matter:** A single decode pass is often
  implicit/automatic (performed by the web server or framework parsing
  the URL); any additional, manual decode performed later by application
  code creates an opportunity for a filter to check the "wrong" (not yet
  fully decoded) version of the input.
- **Double encoding as a generic filter-evasion technique:** This
  pattern — encode twice, let the filter see an intermediate, still-
  encoded value, then let a later superfluous decode reveal the real
  payload — applies to many other injection contexts beyond path
  traversal (e.g. SQLi, XSS filters) wherever multiple decode steps
  exist.
- **Validate at point of use, not earlier in the pipeline:** Checking
  input before it's been fully normalized/decoded is a common root cause
  across this entire bug class.