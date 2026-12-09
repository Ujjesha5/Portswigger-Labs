# Lab: Web Shell Upload via Obfuscated File Extension

**Category:** File Upload Vulnerabilities
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-obfuscated-file-extension

## Overview

This lab's upload validation requires the filename to **end with** an
allowed image extension (e.g. `.jpg`) — similar in spirit to the earlier
file path traversal "null byte" lab, but applied here to file uploads.
The underlying file-save logic uses a filesystem API that historically
truncates strings at an embedded null byte, letting an attacker satisfy
the extension check with the full string while the file actually gets
saved (and later executed) using only the portion before the null byte.

## Vulnerability Point Identified

- **Endpoint:** `POST /my-account/avatar`
- **Parameter:** the `filename` value inside the multipart
  `Content-Disposition` header.

## Analysis

1. Confirm a direct `.php` upload is blocked by the extension check.

![alt text](screenshots/5.1.png)

2. Intercept an upload attempt in Burp Suite and modify the `filename`
   value to embed a URL-encoded null byte between the real `.php`
   extension and a fake, allowed `.jpg` extension:
   ```
   Content-Disposition: form-data; name="avatar"; filename="shell.php%00.jpg"
   Content-Type: image/jpeg

   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```

![alt text](screenshots/5.2.png)

3. Send the request. The validation logic sees the filename ending in
   `.jpg` and allows it through, but the file-saving code truncates at
   the null byte, saving the file as `shell.php` on disk.

4. Request the uploaded file using its real, truncated name:
   ```
   GET /files/avatars/shell.php
   ```
![alt text](screenshots/5.3.png)

5. Submit the recovered secret via the lab's solution box.

## Result

The lab is solved once the secret from `/home/carlos/secret` is recovered
via the null-byte-obfuscated extension bypass. PortSwigger marks the lab
as **Solved**.

![alt text](screenshots/5.4.png)

## Key Concepts

- **Null byte injection recurs across multiple vulnerability classes:**
  The same underlying technique used in the file path traversal "null
  byte bypass" lab applies equally here — any time a high-level string
  check (validation) and a low-level filesystem operation (the actual
  save/open call) can disagree about where a string "ends," this bypass
  pattern becomes possible.
- **Suffix/extension checks alone are an unreliable defense:** As seen
  repeatedly across this series (absolute paths, prefix checks, null
  bytes, extension aliases), checking only one superficial property of a
  filename string is rarely sufficient on its own.
- **Legacy runtime behavior matters:** This specific bypass depends on
  the underlying language/runtime's string-handling quirks — while many
  modern environments have patched null-byte truncation, it remains an
  important technique to test for, especially against older or less
  commonly audited codebases.
