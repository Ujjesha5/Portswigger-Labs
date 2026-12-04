# Lab: Basic Server-Side Template Injection

**Category:** Server-Side Template Injection (SSTI)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic

## Overview

The site has a comment/feedback-style feature where submitted input is
embedded directly into a server-side template and rendered back in the
response — plain text, no apparent escaping issues. The goal is to
confirm the presence of Server-Side Template Injection, identify the
templating engine in use, and escalate from simple expression evaluation
to full command execution in order to delete the file
`/home/carlos/morale.txt` from the server.

## Vulnerability Point Identified

- **Parameter:** the user-controllable input field reflected in the
  rendered page (e.g. a "message"/comment value).

## Analysis

1. Locate the input that gets reflected in the response, and confirm it's
   reflected unmodified with a harmless string first.


2. Probe for template syntax recognition using the standard SSTI
   detection polyglot/sequence, trying common expression delimiters one
   at a time and checking whether any causes an arithmetic expression to
   be evaluated instead of just reflected:
   ```
   ${7*7}
   {{7*7}}
   #{7*7}
   *{7*7}
   ${{7*7}}
   ```
   Submitting `{{7*7}}` and getting back `49` instead of the literal text
   confirms both that SSTI exists and that the engine recognizes `{{ }}`
   delimiters (common to engines such as Jinja2, Twig, and Tornado).

![alt text](screenshots/1.1.png)

3. Narrow down the specific engine using differentiating payloads (per
   the standard SSTI decision-tree methodology) — e.g. `{{7*'7'}}`
   behaves differently across engines (some return `49`, some return
   `7777777`, some error) — and/or trigger a verbose error message that
   names the engine or its library directly.


4. Once the engine is identified (e.g. Tornado), construct a payload that
   escapes pure expression evaluation and reaches full code execution,
   using the engine's own documented syntax for importing modules /
  
<%= system("rm /home/carlos/morale.txt") %>

5. Submit the payload. The server renders the template, executing the
   injected code and deleting the target file as a side effect.

![alt text](screenshots/1.2.png)

## Result

The lab is solved once `/home/carlos/morale.txt` has been deleted from the
server via the SSTI-driven command execution. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/1.3.png)

## Key Concepts

- **SSTI vs. XSS:** Both arise from unsanitized input reaching a
  rendering step, but SSTI means the input is evaluated as *template
  code* server-side (potentially leading to full RCE), not just rendered
  as HTML client-side.
- **Detect → identify → escalate methodology:** (1) confirm an
  expression is evaluated at all, (2) use differentiating payloads/error
  messages to pin down the exact engine, (3) use that engine's specific
  syntax to reach code execution — this generalizes across engines.
