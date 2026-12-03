# Lab: OS Command Injection, Simple Case

**Category:** OS Command Injection
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/os-command-injection/lab-simple

## Overview

This lab has a "Check stock" feature on product pages, similar in
appearance to the SSRF labs' stock checker, but here the vulnerability is
different: the submitted parameters are passed, unsanitized, into a
server-side **shell command** used to look up stock levels. The command's
output is returned directly in the response, making this a straightforward
(non-blind) OS command injection. The goal is to execute the `whoami`
command and submit its output to solve the lab.

## Vulnerability Point Identified

- **Endpoint:** `POST /product/stock`
- **Parameter:** `storeId` (or similar store/location identifier)

## Analysis

1. Visit a product page, click **Check stock**, and intercept the request
   in Burp Suite.

2. Observe the request body contains parameters such as:
   
   productId=1&storeId=1
   
3. Send the request to Burp Repeater and modify the `storeId` value to
   append a shell command using a command-separator metacharacter, e.g.:
   
   storeId=1|whoami
  
![alt text](screenshots/1.1.png)

4. The stock-check output now
   includes the result of the injected `whoami` command appended after
   (or instead of) the normal stock information, revealing the service
   account the application runs as (e.g. `peter`, `carlos`, `www-data`).


## Result

The lab is solved once the correct `whoami` output is submitted via the
lab's solution box. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/1.2.png)

## Key Concepts

- **OS command injection:** Occurs when user input is passed to a
  function that executes system shell commands without adequate
  sanitization, letting an attacker break out of the intended command and
  run arbitrary commands with the application's privileges.
- **Shell metacharacters as the injection primitive:** `;`, `|`, `||`,
  `&&`, backticks, and `$()` all have special meaning to a shell and can
  be used to chain, redirect, or substitute additional commands.
- **Severity:** Unlike many web vulnerabilities, command injection
  typically grants direct code execution on the host — often the single
  most severe class of web application vulnerability.
