# Lab: Remote Code Execution via Web Shell Upload

**Category:** File Upload Vulnerabilities
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload

## Overview

The site has an avatar/profile-picture upload feature that performs **no
validation whatsoever** on the uploaded file's content, extension, or
MIME type. This is the simplest possible file upload vulnerability: you
can upload a server-side script directly and have the server execute it.
The goal is to upload a basic PHP web shell and use it to read the
contents of `/home/carlos/secret`.

## Vulnerability Point Identified

- **Endpoint:** `POST /my-account/avatar` (or similar upload endpoint)

## Analysis

1. Log in and navigate to the account page's avatar upload feature.

![alt text](screenshots/1.1.png)

2. Create a simple PHP web shell file locally, e.g. `shell.php`:
   ```php
   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```
![alt text](screenshots/1.2.png)

3. Upload `shell.php` through the avatar upload form, intercepting the
   request in Burp Suite to confirm no server-side validation rejects
   it.

![alt text](screenshots/1.3.png)

4. Note the URL where the uploaded avatar is served from (typically
   something like `/files/avatars/shell.php`), and request it directly
   in the browser or Burp Repeater

5. The server executes the PHP code, returning the contents of
   `/home/carlos/secret` in the response.

![alt text](screenshots/1.4.png)


6. Submit the recovered secret via the lab's **"Submit solution"**
   button.

## Result

The lab is solved once the correct secret value from
`/home/carlos/secret` is recovered and submitted. PortSwigger marks the
lab as **Solved**.

![alt text](screenshots/1.5.png)

## Key Concepts

- **Unrestricted file upload is directly equivalent to remote code
  execution** whenever the upload destination is both web-accessible and
  configured to execute server-side scripts for the uploaded file type.
