# Lab: File Path Traversal, Validation of Start of Path

**Category:** File Path Traversal (Directory Traversal)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path

## Overview

This lab's filter validates that the supplied filename **begins with**
the expected base directory string (e.g. it must start with
`/var/www/images/`) before using it to open a file — intending to ensure
users can only request files from within that directory. However, the
check only looks at the *start* of the string; it does nothing to
prevent traversal sequences appearing *after* that valid prefix.


## Vulnerability Point Identified

- **Endpoint:** `GET /image?filename=<value>`

## Analysis / Steps to Reproduce

1. Confirm a bare traversal payload (without the expected prefix) is
   blocked:
   
   GET /image?filename=../../../etc/passwd
   
2. Identify the expected base directory the filter checks for 
   `/var/www/images/`.

3. Construct a payload that **starts with** the exact expected prefix,
   then immediately follows it with traversal sequences to escape back
   out and reach the target file:
   
   GET /image?filename=/var/www/images/../../../etc/passwd
   
4. Send the request. The filter's `startsWith()`-style check passes
   (the string does begin with the required directory), but when the
   filesystem actually resolves the full path, the trailing `../`
   sequences walk back out of that directory and down into `/etc/passwd`.

![alt text](screenshots/5.1.png)

## Result

The lab is solved once `/etc/passwd` is retrieved via the prefix-plus-
traversal payload. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/5.2.png)

## Key Concepts

- **Prefix checks don't validate the whole path:** Confirming a string
  *starts with* an allowed value says nothing about what comes after it
  — `../` sequences appended later are still fully effective at the
  filesystem level.
- **Order of operations matters:** Validation needs to happen **after**
  the path has been fully resolved/canonicalized (so `..` segments have
  already been collapsed), not just as a check on the raw, unresolved
  input string.
- **This pattern generalizes to any "starts with an allowed value"
  check:** The same flaw appears in open-redirect allow-lists, CORS
  origin checks, and other validation logic that only inspects a
  prefix/substring rather than the fully normalized value.
