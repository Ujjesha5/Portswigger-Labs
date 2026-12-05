# Lab: User ID Controlled by Request Parameter

**Category:** Access Control
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter

## Overview

The account page loads user-specific data (such as an API key) by
passing a `userId`-style parameter in the request. The server doesn't
verify that the requested ID actually matches the currently authenticated
session — it just returns whatever account's data was asked for. The
goal is to view the administrator's account data (and, from there,
recover something that lets you fully compromise the admin account).

## Vulnerability Point Identified

- **Endpoint:** `GET /my-account?id=<username>` (or similar)

## Analysis

1. Log in with the low-privilege credentials provided and observe the
   account page URL/request includes your own username as a parameter:

   GET /my-account?id=wiener

![alt text](screenshots/5.1.png)

2. Send the request to Burp Repeater and change the `id` value to
   `carlosr` 

3. Send the request. The response now returns the API key.

![alt text](screenshots/5.2.png)

4. Copy the disclosed API key and submit it via the lab's **"Submit
   solution"** button to prove full compromise.

## Result

The lab is solved once the administrator's API key is successfully
disclosed and submitted. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/5.3.png)

## Key Concepts

- **Horizontal privilege escalation:** Accessing data or functionality
  belonging to another account **at the same privilege level** as your
  own, simply by substituting an identifier the server fails to validate
  against your session.
- **Never derive the data subject from client-supplied input:** The
  "whose data am I fetching?" question should be answered solely from
  server-side session state, never from a parameter the client can
  freely edit.
- **Impact can escalate quickly:** What starts as viewing another user's
  profile can often lead to leaked credentials, API keys, or tokens that
  enable full account takeover — as in this lab.
