# Lab: Exploiting NoSQL Operator Injection to Bypass Authentication

**Category:** NoSQL Injection
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication

## Overview

The login endpoint accepts credentials as a JSON body and passes them
into a MongoDB query to find a matching user document. Because the
request body is JSON, an attacker isn't limited to plain string values —
they can submit a MongoDB **query operator object** instead of a literal
password string. If the server doesn't strictly validate the expected
data type of each field, this lets an attacker replace the password
check with a condition that's always true, bypassing authentication
entirely.

## Vulnerability Point Identified

- **Endpoint:** `POST /login`
- **Parameter:** the `password` field of the JSON request body.

## Analysis

1. Intercept a normal login attempt in Burp Suite and inspect the JSON
   request body:
   ```json
   {"username": "wiener", "password": "peter"}
   ```

2. Send the request to Burp Repeater and replace the `password` value
   with a MongoDB operator object instead of a plain string, targeting
   the `administrator` account:
   ```json
   {"username": "administrator", "password": {"$ne": ""}}
   ```

3. Send the request. If the server passes this object directly into the
   query without validating that `password` is a plain string, the query
   effectively becomes "find a user named `administrator` whose password
   is not an empty string" — which is true for any account with a
   non-empty password, regardless of its actual value.

4. Confirm you're now authenticated as `administrator` by checking the
   session cookie and/or loading the account page.

![alt text](screenshots/2.1.png)

## Result

The lab is solved once you successfully authenticate as `administrator`
without ever knowing their actual password, via the `$ne` operator
injection. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/2.2.png)

## Key Concepts

- **NoSQL operator injection:** Because many NoSQL query languages
  (MongoDB's in particular) represent query logic as JSON/BSON objects
  rather than a separate query-language string, an attacker who can
  control the *structure* of a value (not just its content) can inject
  entirely different query semantics — this has no direct equivalent in
  classic string-based SQL injection.
- **`$ne`, `$gt`, `$regex`, and similar operators are the core
  primitives:** Any field a server queries using user-controlled JSON
  input is a potential target for this technique if the server doesn't
  enforce that the field is a plain scalar value.
