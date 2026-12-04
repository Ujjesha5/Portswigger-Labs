# Lab: Server-Side Template Injection Using Documentation

**Category:** Server-Side Template Injection (SSTI)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-using-documentation

## Overview

This lab uses a less mainstream templating engine. Generic SSTI-to-RCE
payloads (like the Tornado `{% import os %}` trick) don't directly apply,
so the intended approach is to: confirm the injection, fingerprint the
exact engine (often via an error message or stack trace that names it),
then consult that **engine's own official documentation** to find a
legitimate, documented feature that can be abused for remote code
execution — in this lab's case, deleting
`/home/carlos/morale.txt`.

## Vulnerability Point Identified

- **Parameter:** the user-controllable input reflected in the page.

## Analysis / Steps to Reproduce

1. Confirm SSTI exists using the standard detection payloads (e.g.

2. Trigger a verbose error by submitting a syntactically invalid or
   type-mismatched expression (e.g. `{{7*'7'}}` or a deliberately
   malformed tag) and inspect the resulting stack trace/error page for
   package or class names that reveal the specific engine in use 

![alt text](screenshots/3.1.png)

3. Search the identified engine's **official documentation and public
   security advisories/GitHub issues** for a documented way to achieve
   code execution from within a template.

4. Submit the adapted payload as the input value.

![alt text](screenshots/3.2.png)

## Result

The lab is solved once `/home/carlos/morale.txt` has been deleted via the
documentation-derived RCE technique. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/3.3.png)

## Key Concepts

- **Not every engine has a well-known "classic" SSTI payload:** Less
  common engines require original research — reading official docs,
  changelogs, and public advisories — rather than copy-pasting a known
  cheat-sheet payload.
- **Error messages are a fingerprinting goldmine:** Stack traces,
  exception class names, and file paths leaked in verbose errors
  frequently reveal the exact library/version in use, which is often the
  fastest path to a working exploit.
