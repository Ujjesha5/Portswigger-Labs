# Lab: HTTP Request Smuggling, Obfuscating the TE Header

**Category:** HTTP Request Smuggling
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/request-smuggling/lab-obfuscating-te-header

## Overview

This lab sits behind an additional filtering layer (a WAF-like component
or a strict front-end) that specifically looks for and blocks the exact
string `Transfer-Encoding: chunked` to prevent request smuggling attacks.
However, the underlying server(s) that actually process the request are
more lenient about how they recognize that header — meaning a slightly
**obfuscated** form of the header can slip past the filter while still
being honored as `chunked` by whichever server needs to see it that way,
re-opening the classic CL/TE desync.


## Vulnerability Point Identified

- **Endpoint:** `POST /` (any POST-accepting endpoint)
- **Filter behavior:** Requests containing the literal, well-formed header
  `Transfer-Encoding: chunked` are blocked/flagged.

## Analysis

1. Confirm the filter blocks the unmodified header: send a standard CL.TE
   probe with a clean `Transfer-Encoding: chunked` header and observe it
   gets rejected/blocked outright (rather than merely producing a normal
   differential response).

![alt text](screenshots/12.1.png)

2. In Burp Repeater, disable automatic header normalization/
   `Content-Length` recalculation so you can send exactly the bytes you
   craft.

3. Try common header obfuscation techniques one at a time to find one the
   filter misses but the vulnerable server still honors as chunked. 

![alt text](screenshots/12.2.png)

4. Once you find a variant the filter lets through, use it in a full
   smuggling probe to confirm the underlying desync still works, e.g.
   (using the space-before-colon variant):


5. Send this request **twice** in a row over the same connection (the
   standard differential-response confirmation technique) and observe the
   second response come back as an unexpected 404 — confirming the
   desync works even though the filtering layer didn't block this
   request.

![alt text](screenshots/12.3.png)

![alt text](screenshots/12.4.png)

![alt text](screenshots/12.5.png)

![alt text](screenshots/12.6.png)

## Result

Successfully triggering the desync using an obfuscated `Transfer-Encoding`
header that bypasses the filter solves the lab. PortSwigger marks the lab
as **Solved** once this behavior is detected.

![alt text](screenshots/12.7.png)

## Key Concepts

- **Filters that pattern-match on exact header text are brittle:**
  Just like blacklist-based SSRF filters, a WAF/filter that looks for one
  specific literal string can be bypassed with any encoding/formatting
  variant that a downstream parser still accepts.
- **Parser disagreement, twice over:** This lab combines two layers of
  disagreement — (1) the filter vs. the server on what counts as "the
  `Transfer-Encoding` header," and (2) the front-end vs. back-end on
  which framing header wins (the original CL/TE ambiguity).
