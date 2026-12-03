# Lab: Exploiting HTTP Request Smuggling to Capture Other Users' Requests

**Category:** HTTP Request Smuggling
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/request-smuggling/exploiting/lab-capture-other-users-requests

## Overview

The site has a blog with a comment feature: submitted comments are stored
and then publicly displayed on the post's page. This lab has a request
smuggling desync. The goal is to use it to make the back-end swallow
**another real user's entire HTTP request** (headers and all, including
their session cookie) as the *body* of a comment submission — so that
their raw request gets stored and publicly rendered as a "comment," where
you can read it and hijack their session.

## Vulnerability Point Identified

- **Smuggling vector:** `POST /` with a CL.TE (or TE.CL) desync.
- **Target endpoint:** `POST /post/comment` — accepts `csrf`, `postId`,
  `name`, `email`, `website`, `comment` parameters and stores/renders
  `comment` publicly.

## Analysis

1. Submit a normal comment first to capture a valid CSRF token and see the
   expected request format for `POST /post/comment`.

2. Confirm the CL.TE (or TE.CL) desync exists via the standard
   differential-response technique.

3. In Burp Repeater, disable automatic `Content-Length` recalculation and
   craft a smuggling request where the inner, smuggled request is a
   `POST /post/comment` whose declared `Content-Length` is intentionally
   oversized relative to the actual body you send — leaving the
   `comment=` parameter truncated mid-value so it will keep "absorbing"
   more bytes:

   ```
   POST / HTTP/1.1
   Host: YOUR-LAB-ID.web-security-academy.net
   Content-Length: 300
   Transfer-Encoding: chunked

   0

   POST /post/comment HTTP/1.1
   Host: YOUR-LAB-ID.web-security-academy.net
   Content-Type: application/x-www-form-urlencoded
   Content-Length: 400

   csrf=YOUR-VALID-CSRF-TOKEN&postId=1&name=x&email=x%40x.com&website=&comment=
   ```

   - The outer `POST /` is allowed and forwarded in full by the front-end.
   - The back-end ends the outer request at the `0` chunk and starts
     processing the leftover `POST /post/comment ...` — but since its
     declared `Content-Length: 400` is far larger than what's actually
     been sent for the `comment=` value so far, it keeps the connection
     open, waiting for more body data to complete that field.


4. Send this request and **wait for another user's request to arrive on
   the shared connection**. That
   victim's entire raw HTTP request — request line, headers, and
   `Cookie` — gets appended as the remaining content of the `comment`
   parameter.

5. Refresh the blog post page and look at the newly posted comment: it now
   contains the victim's raw request, including their session cookie
   value.

![alt text](screenshots/10.1.png)

6. Copy the victim's session cookie value from the captured comment and
   use it to replace your own session cookie (in Burp or the browser).
   Reload the application — you're now authenticated as the victim.

## Result

The lab is solved once you've captured a victim's session cookie through
the poisoned comment and used it to access their account (typically an
administrator). PortSwigger marks the lab as **Solved**.

![alt text](screenshots/10.2.png)

## Key Concepts

- **"Absorbing" a victim's request via an oversized Content-Length:**
  Declaring far more body than you send causes the back-end to treat the
  next arbitrary data on the connection as a continuation of your
  request's body — here, that data happens to be an entire victim
  request.
- **Any endpoint that stores and publicly displays user input is a
  liability under smuggling:** The comment feature wasn't designed to
  leak session tokens, but once smuggling lets you redirect someone
  else's raw request into it, that's exactly what happens.
- **Severity:** This technique can lead directly to full account takeover
  of any user (including administrators) who makes a request while the
  connection is poisoned — one of the highest-impact outcomes of request
  smuggling.
- **Remediation:** Fix the underlying CL/TE desync (reject ambiguous
  dual-header requests, normalize at the edge); separately, avoid
  designing features that persist and publicly render arbitrary raw
  request content.