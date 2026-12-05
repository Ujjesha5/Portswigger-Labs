# Lab: Insecure Direct Object References (IDOR)

**Category:** Access Control
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references

## Overview

The site lets users view their own order/chat history via a document
download/view feature that references records by a sequential or
otherwise directly-guessable identifier. The server doesn't check that
the requesting user actually owns the referenced record. The goal is to
access another user's data — specifically to recover the password of
user `carlos` from one of their documents.

## Vulnerability Point Identified

- **Endpoint:** e.g. `GET /download-transcript?transcript=<id>.txt` or
  similar document-access feature.

## Analysis / Steps to Reproduce

1. Use the site normally (e.g. engage with a live chat support feature)
   and request/download your own transcript or document, noting the URL
   pattern, e.g.:
   
   GET /download-transcript?transcript=1.txt

2. Send the request to Burp Repeater and try adjacent or earlier
   identifier values to find documents belonging to other users:
   
   GET /download-transcript?transcript=2.txt
   GET /download-transcript?transcript=3.txt


3. Inspect the returned documents for one that references `carlos` by
   name or clearly belongs to their account/support conversation —
   support chat transcripts in particular often contain sensitive
   exchanges, including a user accidentally pasting their own password.

![alt text](screenshots/6.1.png)

4. Use the recovered password to log in as `carlos`.

## Result

The lab is solved once you successfully log in as `carlos` using
credentials disclosed via an insecure direct object reference.
PortSwigger marks the lab as **Solved**.

![alt text](screenshots/6.2.png)

## Key Concepts

- **IDOR (Insecure Direct Object Reference):** Occurs whenever an
  application exposes a direct reference to an internal object (a file,
  database row, document ID) and fails to verify the requester is
  actually authorized to access that specific object.
- **Sequential/predictable identifiers make enumeration trivial:** Where
  IDs are simple incrementing integers (or otherwise guessable), an
  attacker can enumerate the entire ID space with minimal effort.
- **Sensitive data can leak indirectly:** Even "low value" documents like
  support chat transcripts can inadvertently contain credentials or other
  sensitive data users pasted into them, amplifying the impact of an IDOR
  bug beyond what the document type alone might suggest.