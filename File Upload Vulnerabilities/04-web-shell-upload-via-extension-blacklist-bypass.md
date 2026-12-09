# Lab: Web Shell Upload via Extension Blacklist Bypass

**Category:** File Upload Vulnerabilities
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass

## Overview

This lab blocks uploads with the most obviously dangerous extension,
`.php`, as well as a handful of other common variants — but the
blacklist is incomplete. The underlying server (commonly Apache with a
permissive `AddHandler`/`AddType` configuration) will still execute PHP
code in files with several **less-common PHP extension aliases** that
the blacklist never anticipated.

## Vulnerability Point Identified

- **Endpoint:** `POST /my-account/avatar`

## Analysis

1. Attempt to upload `exploit.php` and confirm it's blocked.

![alt text](screenshots/4.1.png)

2. Systematically try alternative PHP-executable extensions one at a
   time, intercepting each upload in Burp Suite and adjusting the
   `filename` value, e.g.:
   ```
   shell.php3
   shell.php4
   shell.php5
   shell.pht
   shell.phtml
   ```

3. Identify which extension the blacklist fails to catch

![alt text](screenshots/4.2.png)

4. Request the uploaded file directly to confirm it executes as PHP
   despite its non-standard extension

![alt text](screenshots/4.3.png)

5. Submit the recovered secret via the lab's solution box.

## Result

The lab is solved once the secret from `/home/carlos/secret` is recovered
via the blacklist-bypassing extension. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/4.4.png)

## Key Concepts

- **Blacklists require exhaustive knowledge of every executable alias —
  an inherently losing proposition:** Web server/language ecosystems
  often support multiple historical or configuration-dependent extension
  aliases for the same executable file type, and a blacklist author must
  anticipate every single one across every possible server
  configuration.
- **Server configuration, not just the extension itself, determines what
  gets executed:** Whether `.phtml` or `.php3` actually runs as PHP
  depends entirely on the web server's handler mapping — which is often
  unknown to (or outside the control of) whoever wrote the upload
  validation logic.
