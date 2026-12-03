# Lab: Blind OS Command Injection with Output Redirection

**Category:** OS Command Injection
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection

## Overview

This lab is another blind command injection reachable through the
feedback form, but this time timing isn't a reliable (or intended) signal
— instead, the goal is to retrieve the actual output of an injected
command by **redirecting it to a file inside a publicly accessible web
directory**, then simply requesting that file over HTTP to read the
result. This technique turns a blind injection into something closer to
the simple, visible case by using the filesystem as an out-of-band
channel.


## Vulnerability Point Identified

- **Endpoint:** `POST /feedback/submit`
- **Parameter:** `email` (or another field used in the server-side
  command)

## Analysis

1. Identify a web-accessible static directory the application serves
   files from — for example, by inspecting image URLs used elsewhere on
   the site (e.g. `/image?filename=product1.jpg` mapping to a known
   filesystem path such as `/var/www/images/product1.jpg`).

2. Intercept a feedback submission and send it to Burp Repeater.

3. Inject a command into the vulnerable parameter that runs `whoami` and
   redirects its output into a new file inside the identified
   web-accessible directory, e.g.:
   
   email=x||whoami>/var/www/images/output.txt||
   
![alt text](screenshots/3.1.png)

4. Send the request. The HTTP response itself still shows only the
   generic "thanks for your feedback" message — no direct indication of
   success.

5. Request the redirected file directly via the browser or Burp, using
   whatever path the application uses to serve static files

6. The response body now contains the captured output of the injected
   command (the result of `whoami`), confirming successful blind command
   execution via the out-of-band file-based channel.

![alt text](screenshots/3.2.png)


## Result

The lab is solved once the command output retrieved via the redirected
file is submitted correctly. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/3.3.png)

## Key Concepts

- **Output redirection as an out-of-band exfiltration technique:** When a
  blind injection gives no in-band feedback at all (not even timing),
  redirecting command output (`> file`) into any location the attacker
  can later read (a web root, a shared mount, a log file) turns the blind
  case into a fully observable one.
- **Requires discovering a readable, predictable file path:** This
  technique depends on knowing (or guessing) a directory the web server
  actually serves statically — reconnaissance of existing file-serving
  endpoints on the site is key to finding one.
