# Lab: DOM XSS via an Alternative Prototype Pollution Vector

**Category:** Prototype Pollution (Client-Side)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-dom-xss-via-an-alternative-prototype-pollution-vector

## Overview

This lab is vulnerable to DOM XSS via client-side prototype pollution,
but the most common pollution vector (`__proto__[key]=value` in the
query string) doesn't work here. The application merges data into
objects in a way that requires a different syntax to reach
`Object.prototype`.

## Vulnerability Point Identified

- **Mechanism:** A client-side prototype pollution source reachable only
  through an alternative injection syntax, paired with the
  `transport_url` gadget used by a tracking/analytics script to build a
  URL that is later used as a script source.

## Analysis

1. Try the standard pollution vector first:
   `/?__proto__[foo]=bar`, then check `Object.prototype` in the
   DevTools Console. It is unmodified — the standard vector is blocked
   or not applicable for this merge implementation.
2. Try alternative syntaxes for reaching the prototype, such as:
   - `/?__proto__.foo=bar`
   - `/?constructor[prototype][foo]=bar`
   One of these (dot notation on `__proto__`) successfully adds `foo`
   to `Object.prototype`, confirming a working source.
3. Inspect the **Sources** tab for client-side JavaScript that reads an
   otherwise-undefined property and feeds it into a dangerous sink.
   In this lab, a script reads a `transport_url` property to build the
   `src` of a dynamically-created `<script>` element.

![alt text](screenshots/2.1.png)

4. Pollute that property via the discovered vector and point it at a
   `data:` URI payload, e.g.:
   `/?__proto__.transport_url=data:,alert(1)`
5. Confirm `alert(1)` fires once the script element is created with the
   polluted `src`.

![alt text](screenshots/2.2.png)

## Result

The lab is solved once `alert(1)` executes via the `transport_url`
gadget reached through the alternative pollution vector. PortSwigger
marks the lab as **Solved**.

![alt text](screenshots/2.3.png)

## Key Concepts

- **Not every pollution source uses the same syntax:** some
  merge/clone implementations only recurse into bracket notation,
  others only into dot notation, and some check for `__proto__` but
  miss `constructor.prototype`. If the obvious payload fails, it's
  worth systematically trying the alternatives before concluding the
  app isn't vulnerable.
- **The same `transport_url` gadget recurs across multiple labs,**
  illustrating how a single vulnerable analytics/tracking snippet can
  become a reusable XSS gadget wherever it's included.