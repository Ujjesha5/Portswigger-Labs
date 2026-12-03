# Lab: Blind OS Command Injection with Time Delays

**Category:** OS Command Injection
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays

## Overview

This lab has a "submit feedback" form that, in the background, triggers a
server-side action (such as sending an email notification) via a shell
command built from the submitted form fields. Unlike the simple case lab,
the command's output is **not** reflected anywhere in the response — the
application always shows the same generic "thanks for your feedback"
confirmation regardless of what happens server-side. This makes the
injection **blind**: you must infer successful command execution purely
from an observable side effect, in this case a measurable time delay.

## Vulnerability Point Identified

- **Endpoint:** `POST /feedback/submit`
- **Parameter:** `email` (or another feedback field used in the
  server-side notification command)

## Analysis

1. Open the feedback form, fill it out normally, and intercept the
   submission request in Burp Suite.

2. Send the request to Repeater. Note the baseline response time for a
   normal submission.

3. Modify the `email` parameter to inject a time-delay-causing command,
   chained with a shell separator

4. Send the request and measure the response time. If the command
   actually executes server-side, the response is noticeably delayed by
   roughly the duration of the injected command 

![alt text](screenshots/2.1.png)

![alt text](screenshots/2.2.png)

## Result

Observing the server-side delay that corresponds exactly to the injected
command's duration confirms blind OS command injection. PortSwigger's lab
checker detects the delay automatically and marks the lab as **Solved**.

![alt text](screenshots/2.3.png)

## Key Concepts

- **Blind injection and time-based inference:** When no direct output or
  behavioral difference is visible in the response, timing side-channels
  (here, `ping -c N` or `sleep N`) let an attacker confirm code execution
  purely by measuring how long the server takes to respond.
