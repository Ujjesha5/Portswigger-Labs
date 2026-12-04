# Lab: File Path Traversal, Simple Case

**Category:** File Path Traversal (Directory Traversal)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/file-path-traversal/lab-simple

## Overview

The site displays product images via a parameter that specifies a
filename, which the server uses to locate and return a file from a fixed
image directory. There is no sanitization at all on this parameter,
making it directly vulnerable to path traversal — the goal is to read the
contents of `/etc/passwd` from the server's filesystem.

## Vulnerability Point Identified

- **Endpoint:** `GET /image?filename=<value>`

## Analysis

1. Browse a product page and observe the image is loaded via a URL such

2. Send the request to Burp Repeater and modify the `filename` parameter
   to traverse up out of the images directory and into the root
   filesystem, targeting `/etc/passwd`:
   
   GET /image?filename=../../../etc/passwd

3. Send the request. The response body now contains the contents of
   `/etc/passwd` instead of an image, confirming the path traversal
   vulnerability.

![alt text](screenshots/1.1.png)

## Result

The lab is solved once the contents of `/etc/passwd` are successfully
retrieved via the traversal payload. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/1.2.png)

## Key Concepts

- **Path traversal (directory traversal):** Using relative path
  sequences (`../`) to escape an intended, restricted directory and
  access arbitrary files on the server's filesystem.
- **Why `/etc/passwd` is the classic target:** It's world-readable on
  virtually all Unix-like systems and makes for an easily verifiable,
  unambiguous proof of successful traversal.
