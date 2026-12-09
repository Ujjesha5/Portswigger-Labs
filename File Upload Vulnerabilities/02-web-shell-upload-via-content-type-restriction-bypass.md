# Lab: Web Shell Upload via Content-Type Restriction Bypass

**Category:** File Upload Vulnerabilities
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass

## Overview

This lab's avatar upload feature attempts to restrict uploads to image
files by checking the **`Content-Type`** value declared in the
multipart form data for the uploaded file part. This value, however, is
simply a client-supplied label describing the file — it has no bearing
on the file's actual extension or content, and is trivially changed.

## Vulnerability Point Identified

- **Endpoint:** `POST /my-account/avatar`

## Analysis

1. Attempt to upload a PHP web shell (`shell.php`) directly and confirm
   it's rejected, e.g. with an error like "invalid file type."

![alt text](screenshots/2.1.png)

2. Retry the upload while intercepting the request in Burp Suite, and
   inspect the multipart body — note the file part's declared
   `Content-Type`

3. Send the request to Burp Repeater and change the `Content-Type` value
   for the file part to an allowed image MIME type, while leaving the
   filename and actual PHP content unchanged:
   ```
   Content-Disposition: form-data; name="avatar"; filename="shell.php"
   Content-Type: image/jpeg

   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```
![alt text](screenshots/2.2.png)

4. Send the request. The server's `Content-Type`-based check now passes,
   and the file is saved as `shell.php` — still executable as PHP since
   its actual extension was never altered or re-validated.

5. Request the uploaded shell directly to execute it

![alt text](screenshots/2.3.png)

6. Submit the recovered secret via the lab's solution box.

## Result

The lab is solved once the secret from `/home/carlos/secret` is recovered
via the Content-Type-bypassing upload. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/2.4.png)

## Key Concepts

- **`Content-Type` is a client-supplied label, not a security boundary:**
  The uploading client decides what value to send here — it describes
  nothing about the file's actual extension or binary content and should
  never be the sole basis for a file-type security decision.
- **Validate what actually matters for execution risk:** The extension
  (which determines whether the server's script handler will execute the
  file) and the file's real content/structure (e.g. verifying actual
  image file signatures/magic bytes) are what need validating — not an
  easily-spoofed request header.

