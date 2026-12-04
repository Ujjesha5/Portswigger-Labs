# Lab: File Path Traversal, Validation of File Extension with Null Byte Bypass

**Category:** File Path Traversal (Directory Traversal)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass

## Overview

This lab's filter requires the supplied filename to **end with** an
allowed extension (e.g. `.png`), on the theory that only legitimate image
files can ever be requested this way. The underlying file-opening call,
however, is implemented using a lower-level API that historically
**truncates strings at a null byte** (`\0`) — a quirk inherited from
C-style string handling in some language runtimes/libraries. This lets an
attacker satisfy the extension check (the full string still ends in
`.png`) while the actual file that gets opened is truncated at the null
byte, ignoring everything from that point on, including the fake
extension.

## Vulnerability Point Identified

- **Endpoint:** `GET /image?filename=<value>`

## Analysis

1. Confirm the plain traversal payload is blocked because it doesn't end
   in an allowed extension:
   
   GET /image?filename=../../../etc/passwd

2. Confirm a traversal payload that *does* end in the required extension
   is also blocked (because it genuinely points at a path with that
   extension, which doesn't exist / isn't the intended target):
   
   GET /image?filename=../../../etc/passwd.png

3. Insert a URL-encoded null byte (`%00`) between the real target path and
   the fake required extension:
   
   GET /image?filename=../../../etc/passwd%00.png

4. Send the request. The extension-validation check sees the full string
   ending in `.png` and passes it. The underlying file-opening API,
   however, truncates the path at the null byte — so it actually opens
   `../../../etc/passwd`, ignoring the trailing `.png` entirely. The
   response returns the contents of `/etc/passwd`.

![alt text](screenshots/6.1.png)

## Result

The lab is solved once `/etc/passwd` is retrieved via the null-byte
extension bypass. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/6.2.png)

## Key Concepts

- **Null byte injection:** A classic technique exploiting the mismatch
  between how a high-level string (used for validation) and a low-level,
  C-derived filesystem API (used for the actual file operation) interpret
  string termination — the validator sees the whole string, the
  filesystem call stops at the first `\0`.
- **Extension/suffix checks are a weak control on their own:** Just like
  prefix checks (seen in the "validation of start of path" lab), a suffix
  check alone says nothing about what the *effective*, resolved path
  actually is once platform-specific string-handling quirks are
  considered.
