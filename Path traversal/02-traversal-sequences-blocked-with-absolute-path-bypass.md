# Lab: File Path Traversal, Traversal Sequences Blocked with Absolute Path Bypass

**Category:** File Path Traversal (Directory Traversal)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass

## Overview

This lab applies a filter that blocks filenames containing `../`
traversal sequences, intending to prevent the simple attack from the
previous lab. However, the filter only checks for *relative* traversal
sequences — it doesn't account for the possibility of supplying a
**fully-qualified absolute path** instead, which some filesystem path-
joining behaviors will honor directly, bypassing the intended base
directory entirely.

## Vulnerability Point Identified

- **Endpoint:** `GET /image?filename=<value>`

## Analysis / Steps to Reproduce

1. Confirm the `../` filter is active: attempt the simple traversal
   payload from the basic lab and observe it's blocked/rejected.
   
   GET /image?filename=../../../etc/passwd


2. Instead of a relative traversal sequence, supply the **absolute path**
   to the target file directly, with no `../` at all:
   
   GET /image?filename=/etc/passwd

3. Send the request. Because the filter only looks for `../`, this
   absolute path value passes the check untouched — and because the
   underlying file-opening call treats a leading `/` path as absolute
   (ignoring the base directory it would otherwise prepend), the
   application reads and returns `/etc/passwd` directly.

![alt text](screenshots/2.1.png)

## Result

The lab is solved once the contents of `/etc/passwd` are retrieved using
the absolute-path bypass. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/2.2.png)

## Key Concepts

- **Filters that target one specific pattern miss adjacent techniques:**
  Blocking `../` doesn't address every way to specify a path outside the
  intended directory — an absolute path requires no traversal sequence
  whatsoever.
- **Path-joining semantics matter:** Many languages' path-joining
  functions (e.g. certain implementations of `os.path.join` in Python,
  or `java.io.File` constructors) will discard the "base" argument
  entirely if the "child" argument is an absolute path — a subtle but
  critical behavior attackers can exploit.