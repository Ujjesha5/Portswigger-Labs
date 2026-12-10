# Lab: Client-Side Prototype Pollution via Browser APIs

**Category:** Prototype Pollution (Client-Side)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis/lab-prototype-pollution-client-side-prototype-pollution-via-browser-apis

## Overview

This lab is vulnerable to DOM XSS via client-side prototype pollution.
The developers noticed the obvious gadget and attempted to patch it, but
the patch doesn't account for a gadget hidden inside a browser API
(rather than the application's own JavaScript), so it can still be
reached.

## Vulnerability Point Identified

- **Mechanism:** A client-side prototype pollution *source* reachable
  via the query string, combined with a *gadget* buried inside a native
  browser API call (e.g. `fetch()`), rather than in the site's own code.

## Analysis

1. Open the lab in the browser and use DevTools (Console tab) to probe
   for a pollution source by injecting an arbitrary property through
   the query string, e.g. `/?__proto__[foo]=bar`, then inspect
   `Object.prototype` in the console to confirm the property was added.

![alt text](screenshots/1.1.png)

2. With a confirmed source, look for a gadget. The obvious client-side
   gadgets have already been patched, so inspect the **Sources** tab
   for JavaScript that calls browser APIs (such as `fetch()`) with an
   options object whose properties (`method`, `headers`, `body`, etc.)
   are left undefined by the application and are therefore resolved via
   the prototype chain.
   
![alt text](screenshots/1.2.png)

3. Pollute a property consumed by that API — in this lab, the `value`
   property — using the query string, e.g. `/?__proto__[value]=foo`,
   and confirm in the **Elements** tab that it reaches a sink.
4. Escalate the gadget to arbitrary JavaScript execution by pointing it
   at a `data:` URL payload, e.g.
   `/?__proto__[value]=data:,alert(1)`.
5. Confirm the `alert(1)` fires.

![alt text](screenshots/1.3.png)

## Result

The lab is solved once `alert(1)` executes via the `data:` URL injected
through the `value` gadget. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/1.4.png)

## Key Concepts

- **Patched gadgets aren't the only gadgets:** when an obvious
  prototype-pollution-to-XSS gadget is fixed, native browser APIs
  (`fetch`, `localStorage`, analytics snippets, etc.) that read
  unset options off the prototype chain can still serve as gadgets.
- **Sources vs. gadgets:** client-side prototype pollution is only
  dangerous once a *source* (a place controlling what gets merged into
  `Object.prototype`) is paired with a *gadget* (code that later reads
  an otherwise-undefined property and uses it unsafely).