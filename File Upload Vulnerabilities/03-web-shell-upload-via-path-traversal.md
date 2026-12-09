# Lab: Web Shell Upload via Path Traversal

**Category:** File Upload Vulnerabilities
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-path-traversal

## Overview

This lab validates the uploaded file's extension correctly (blocking
`.php` uploads into the avatars directory), but the **filename itself**
— taken from the `Content-Disposition` header's `filename` attribute in
the multipart upload — is vulnerable to path traversal. The avatars
directory doesn't permit script execution, but another directory
elsewhere on the server does. By traversing out of the (safe) avatars
directory and into that (executable) directory, a `.php` upload can
still be made to execute.

## Vulnerability Point Identified

- **Endpoint:** `POST /my-account/avatar`
- **Parameter:** the `filename` value inside the multipart
  `Content-Disposition` header.

## Analysis

1. Confirm a direct `.php` upload to the normal avatars path is blocked
   or, if allowed to upload, doesn't execute as PHP when requested from
   its expected location (indicating that directory doesn't execute
   scripts, or there's a filter preventing the extension in that
   context).

![alt text](screenshots/3.1.png)

2. Identify (via the lab's hints, prior reconnaissance, or by testing)
   another directory on the server where PHP files **are** executed —
   commonly a location one or more levels up from the avatars directory.

3. Intercept the avatar upload request in Burp Suite and modify the
   `filename` value in the `Content-Disposition` header to traverse out
   of the avatars directory and into the executable one, while keeping
   the actual PHP payload as the file content:
   ```
   Content-Disposition: form-data; name="avatar"; filename="../exploit.php"
   Content-Type: image/jpeg

   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```
![alt text](screenshots/3.2.png)

4. Send the request. If the traversal succeeds, the file is saved
   outside the avatars directory, in a location where it will actually
   be executed as PHP when requested.

5. Request the uploaded shell at its new, traversed-to location:
   ```
   GET /exploit.php
   ```

6. Submit the recovered secret via the lab's solution box.

 ![alt text](screenshots/3.3.png)

## Result

The lab is solved once the secret from `/home/carlos/secret` is recovered
via the path-traversal-assisted upload. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/3.4.png)

## Key Concepts

- **Path traversal in a filename field is just as dangerous as in a URL
  parameter:** Any user-controlled value used to construct a filesystem
  path — whether from a query string or a multipart upload header — needs
  the same rigorous sanitization.
- **"Safe" storage locations aren't safe if the path can be
  redirected:** Restricting uploads to a non-executable directory only
  works as a defense if the save path is actually enforced server-side
  and can't be overridden by attacker-supplied path segments.
