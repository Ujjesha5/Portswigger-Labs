# Lab: Basic Server-Side Template Injection (Code Context)

**Category:** Server-Side Template Injection (SSTI)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic-code-context

## Overview

Unlike the "plain text" basic SSTI lab, here the user-controlled input
(the submitted display name) isn't dropped into ordinary surrounding
template text — it's embedded directly **inside an existing template
expression**, i.e. already between the engine's own delimiters (a "code
context"). This means you don't need to open a new expression yourself;
you need to **break out of** the existing one (e.g. by closing a string
literal) and splice in your own code, then close things back up cleanly
so the rest of the template still parses.


## Vulnerability Point Identified

- **Parameter:** the user-controllable name/display value.

## Analysis

1. Submit a harmless name value and confirm it's reflected inside what
   looks like a greeting message.

![alt text](screenshots/2.1.png)

2. Probe the context by submitting a value containing a stray quote
   character or operator (e.g. `'`, `"`, or `+`) and observe whether it
   causes a template syntax/rendering error — this confirms the input
   lands inside existing code (a string literal being concatenated),
   rather than plain surrounding text.

![alt text](screenshots/2.2.png)

![alt text](screenshots/2.3.png)

3. Based on the observed delimiter/error, construct a payload that closes
   the current string, appends your own expression, and (if needed)
   re-opens a dummy string so the rest of the original template still
   parses without error. For a Tornado-style context such as
   `{{ "Hello " + name }}`, a payload might look like

![alt text](screenshots/2.4.png)

4. Submit the payload as the name value.

![alt text](screenshots/2.5.png)

## Result

The lab is solved once `/home/carlos/morale.txt` has been deleted via the
code-context SSTI payload. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/2.6.png)

## Key Concepts

- **Context matters as much as the engine:** The same engine can be
  exploited very differently depending on whether user input lands in
  plain surrounding text (requiring you to *open* a new expression) or
  inside existing code (requiring you to *break out of* it first,
  similar to SQL injection's string-context vs. numeric-context
  distinction).
- **Syntax errors as a diagnostic tool:** Deliberately submitting
  characters with special meaning (quotes, operators, braces) and
  observing how the application errors out is often the fastest way to
  infer the surrounding code structure you need to escape.
