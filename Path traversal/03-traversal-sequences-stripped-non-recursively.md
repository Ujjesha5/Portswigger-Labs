# Lab: File Path Traversal, Traversal Sequences Stripped Non-Recursively

**Category:** File Path Traversal (Directory Traversal)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively

## Overview

This lab's filter actively removes `../` sequences from the filename
parameter — but it does so with a single, non-recursive pass (e.g. one
`replace("../", "")` call rather than looping until no more matches are
found). This means a carefully constructed input containing *nested*
traversal sequences can leave behind a valid `../` after just one round
of stripping.

## Vulnerability Point Identified

- **Endpoint:** `GET /image?filename=<value>`

## Analysis

1. Confirm the straightforward traversal payload is blocked/stripped:
   
   GET /image?filename=../../../etc/passwd
   
2. Construct a nested bypass payload where each `../` is wrapped so that,
   after a single pass of `../` removal, a valid `../` sequence remains.
   A common working pattern is to double up the characters around each
   traversal segment:
   ```
   GET /image?filename=....//....//....//etc/passwd
   ```
   Walking through the logic: the filter scans for `../` and removes it.
   In `....//`, removing the substring `../` (characters 2-4 of `....//`,
   depending on exact matching) leaves `../` behind as a result of how
   the surrounding characters realign — the net effect being that each
   `....//` segment collapses into a working `../` after the single
   strip pass.

3. Send the request and confirm the response now contains the contents of
   `/etc/passwd`, proving the single-pass filter was bypassed.

![alt text](screenshots/3.1.png)


## Result

The lab is solved once `/etc/passwd` is retrieved via the nested traversal
sequence that survives the non-recursive filter. PortSwigger marks the lab
as **Solved**.

![alt text](screenshots/3.2.png)

## Key Concepts

- **Non-recursive string sanitization is inherently fragile:** Removing a
  forbidden substring just once, rather than looping until none remain,
  can be defeated by nesting the pattern so that removing the inner
  instance exposes a new, valid instance.
- **This bug class recurs across many sanitization contexts:** The same
  "nested pattern survives a single strip pass" technique applies to
  other blacklist-based filters beyond path traversal (e.g. certain XSS
  filters that strip `<script>` tags only once).
- **Testing methodology:** When a filter blocks the obvious payload,
  always consider whether it's recursively applied — a quick way to test
  is to submit a nested/doubled version of the blocked pattern and see if
  it survives.