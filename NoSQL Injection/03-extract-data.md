# Lab: Exploiting NoSQL Injection to Extract Data

**Category:** NoSQL Injection
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-data

## Overview

Building on the operator-injection technique, this lab shows how NoSQL
injection can be used not just to bypass a single check, but to
**blindly extract sensitive data character by character** — similar in
spirit to blind SQL injection. Using MongoDB's `$regex` operator (or
similar pattern-matching operators) against a field you can't directly
read, an attacker can ask the database a series of true/false questions
("does this field start with 'a'? with 'b'?") and reconstruct its value
one character at a time from the differing responses.

## Vulnerability Point Identified

- **Endpoint:** `POST /login` (same injection point as the authentication
  bypass lab)

## Analysis

1. Confirm the operator-injection authentication bypass from the previous
   lab still works, establishing that arbitrary MongoDB query operators
   are accepted for the `password` field.

2. Instead of `$ne`, inject a `$regex` operator to blindly test the
   value of the target field (e.g. the stored password hash) character
   by character. Start by testing the first character:
   ```json
   {"username": "administrator", "password": {"$regex": "^a.*"}}
   ```
   A successful login (or a distinguishable "true" response) means the
   first character is `a`; a failed/false response means it isn't, and
   you try the next candidate character.)

3. Automate this process using Burp Intruder: set the regex pattern as a
   payload position, iterate through the full character set (letters,
   digits, common symbols) for each position, and use the response
   length/status as the signal for a correct guess, e.g.:
   ```json
   {"username": "administrator", "password": {"$regex": "^a§x§"}}
   ```
   where `§x§` is the Intruder payload position for the current
   character being tested, with the already-confirmed prefix (`a` in
   this example) fixed.

![alt text](screenshots/3.1.png)

4. Repeat this process, extending the confirmed prefix one character at a
   time, until the full value (e.g. the password or password hash) is
   reconstructed.

5. Once the complete value is recovered, use it as needed — e.g.
   submitting the extracted administrator password to log in directly,
   or submitting the recovered value via the lab's **"Submit solution"**
   button if that's how the lab is structured.

![alt text](screenshots/3.2.png)

## Result

The lab is solved once the targeted sensitive value is fully extracted
via the blind `$regex`-based NoSQL injection technique. PortSwigger marks
the lab as **Solved**.

![alt text](screenshots/3.3.png)

## Key Concepts

- **Blind NoSQL injection mirrors blind SQL injection data extraction:**
  Where you can't directly see query results but can observe a
  true/false signal (login success/failure, response length, timing),
  you can still reconstruct arbitrary data character by character using
  pattern-matching operators.
- **`$regex` (and similar operators) turn query fields into oracles:**
  Any operator that lets an attacker test a condition against a field's
  *value* — rather than just its presence — can be leveraged this way,
  as long as there's some observable difference between a matching and
  non-matching query.
