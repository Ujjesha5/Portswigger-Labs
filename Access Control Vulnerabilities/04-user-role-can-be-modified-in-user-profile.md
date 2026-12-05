# Lab: User Role Can Be Modified in User Profile

**Category:** Access Control
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile

## Overview

The account/profile update feature allows users to change their own
details (such as email address), and the underlying request also happens
to include a `roleid` (or similarly named) field — intended to be
read-only and set only by the server, but not actually enforced as such.
Submitting a modified value for this field directly escalates the
account's privileges.

## Vulnerability Point Identified

- **Endpoint:** `POST /my-account/change-email` (or similar profile
  update endpoint)
- **Parameter:** `roleid` (or equivalent) included in the request body
  alongside legitimate editable fields.

## Analysis

1. Log in with the low-privilege credentials provided and navigate to the
   account/profile page.

2. Submit a normal profile update (e.g. changing the email address) and
   intercept the request in Burp Suite.

![alt text](screenshots/4.1.png)

3. Inspect the request body and note it includes a `roleid` parameter
   alongside the expected fields, e.g.:

4. Send the request to Burp Repeater and change `roleid` to the value
   associated with administrator privileges 

![alt text](screenshots/4.2.png)

5. Send the request, then reload the site/account page — the account now
   has administrator privileges, with a new admin panel link/section
   visible.

![alt text](screenshots/4.3.png)

6. Use the admin panel to delete the user `carlos`.

## Result

The lab is solved once `carlos` is deleted after self-escalating to
administrator via the unprotected `roleid` field. PortSwigger marks the
lab as **Solved**.

![alt text](screenshots/4.4.png)

## Key Concepts

- **Mass assignment / over-posting:** Accepting and applying every field
  present in a request body — rather than explicitly allow-listing which
  fields a given endpoint is permitted to change — lets an attacker set
  values the UI never intended to expose as editable.
- **Self-service endpoints need field-level authorization, not just
  endpoint-level authorization:** Being logged in as *a* user is enough
  to reach `/my-account/change-email`, but that doesn't mean every field
  in that request should be writable by that user.