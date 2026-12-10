# Lab: Client-Side Prototype Pollution via Flawed Sanitization

**Category:** Prototype Pollution (Client-Side)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-via-flawed-sanitization

## Overview

This lab is vulnerable to DOM XSS via client-side prototype pollution.
The developers added a filter intended to strip dangerous keys
(`__proto__`, `constructor`, `prototype`) before merging user input into
an object — but the filter only runs once rather than recursively, so a
nested/doubled payload survives it.

## Vulnerability Point Identified

- **Mechanism:** A sanitization filter that removes `__proto__` (and
  similar keys) non-recursively, meaning a crafted key that *contains*
  the filtered substring will have it stripped out once, leaving a
  valid `__proto__` behind.

## Analysis

1. Try the standard pollution vectors first — all of these fail to
   modify `Object.prototype`:
   - `/?__proto__[foo]=bar`
   - `/?__proto__.foo=bar`
   - `/?constructor.prototype.foo=bar`
2. Inspect the **Sources** tab for the client-side merge/sanitization
   logic. It filters out the literal string `__proto__` from keys
   before merging — but only does a single pass, not a recursive one.
3. Craft a key that still contains a valid `__proto__` after one pass
   of the filter is applied, e.g.:
   `__pro__proto__to__`
   Removing `__proto__` once from the middle of this string yields
   `__proto__` again. Using this in the query string:
   `/?__pro__proto__to__[foo]=bar`
   successfully pollutes `Object.prototype`.

![alt text](screenshots/3.1.png)

4. With a working source, identify the gadget — again the
   `transport_url` property used to build a `<script src>` — and
   pollute it through the same bypassed filter:
   `/?__pro__proto__to__[transport_url]=data:,alert(1)`

![alt text](screenshots/3.2.png)

5. Confirm `alert(1)` fires.

![alt text](screenshots/3.3.png)

## Result

The lab is solved once `alert(1)` executes via the gadget reached by
bypassing the non-recursive sanitization filter. PortSwigger marks the
lab as **Solved**.

![alt text](screenshots/3.4.png)

## Key Concepts

- **Single-pass string filtering is not sanitization:** removing a
  banned substring once doesn't guarantee the result no longer contains
  it — a classic "filter evasion by nesting" bypass that also shows up
  in path traversal and XSS filters.
- **Defense needs to match the actual risk:** blocklisting specific key
  names is inherently fragile; the more robust fix is to construct
  objects with `Object.create(null)` so they have no prototype to
  pollute in the first place.