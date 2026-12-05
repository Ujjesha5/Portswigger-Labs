# Lab: Source Code Disclosure via Backup Files

**Category:** Information Disclosure
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files

## Overview

A backup copy of an application source file (left behind by an editor or
a manual backup process, e.g. with a `~` or `.bak` suffix) is directly
accessible via the web server. Because backup files with these
extensions typically aren't routed through the application's normal
server-side processing, requesting them returns the raw source code
rather than its executed output — exposing implementation details,
including a hardcoded secret. The goal is to recover that secret.

## Vulnerability Point Identified

- **Endpoint:** the backup copy of a server-side source file, e.g.
  `/backup/ProductTemplate.java.bak` or `index.php~`, depending on the
  lab's exact stack and naming.

## Analysis

1. Identify a page/script name used by the application (visible in URLs,
   linked resources, or directory listings if available).

2. Try common backup-file naming conventions for that filename, e.g.:
   
   GET /ProductTemplate.java.bak
   GET /index.php~
   GET /config.php.orig
   GET /backup/
   
![alt text](screenshots/3.1.png)

3. Once a backup file is found and returns `200 OK` with raw source code
   (rather than a 404), inspect its contents for hardcoded sensitive
   values.

![alt text](screenshots/3.2.png)

4. Locate the hardcoded secret (e.g. a database password or an internal
   credential) within the disclosed source.

![alt text](screenshots/3.3.png)

5. Submit the recovered secret via the lab's **"Submit solution"**
   button (or use it as directed, e.g. to log in).

## Result

The lab is solved once the hardcoded secret disclosed via the backup file
is correctly recovered and submitted. PortSwigger marks the lab as
**Solved**.

![alt text](screenshots/3.4.png)

## Key Concepts

- **Backup files bypass the application's intended execution path:**
  A `.bak`/`~`/`.old` copy of a server-side script isn't recognized by
  the web server as something to execute (e.g. via a PHP/JSP handler) —
  it's served as a static file, meaning its raw source (comments,
  hardcoded values, logic) is exposed in full.
- **Editor and deployment artifacts are a real-world risk:** Many text
  editors and deployment scripts create backup files automatically; if a
  web root isn't carefully audited, these can end up publicly
  accessible without anyone realizing it.
- **Source code disclosure often reveals more than just one secret:**
  Beyond a single hardcoded credential, exposed source can reveal
  internal logic, other endpoints, validation rules, or further
  vulnerabilities to chain together.
