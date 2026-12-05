# Lab: Username Enumeration via Different Responses

**Category:** Authentication (Password-Based Login)
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses

## Overview

The login form returns subtly different responses depending on whether
the submitted **username** exists at all, independent of whether the
password was correct. This lets an attacker enumerate valid usernames
without ever needing a correct password, then brute-force the password
for any confirmed-valid username. The goal is to identify a valid
username and crack its password to log in.

## Vulnerability Point Identified

- **Endpoint:** `POST /login`

## Analysis

1. Submit a login attempt with an obviously invalid username and any
   password; note the exact error message/response returned, e.g.
   `"Invalid username"`.

2. Submit a login attempt with a **known-valid** username (e.g. the
   provided test account) and a wrong password; note the response differs,
   e.g. `"Incorrect password"`.


3. Send a login request to Burp Intruder, using the provided candidate
   username wordlist as the payload set for the `username` parameter
   (keeping the password field fixed to any value).

![alt text](screenshots/1.1.png)

4. Run the attack and filter/sort results by response length or the exact
   error message text to separate "Invalid username" responses from
   "Incorrect password" responses — the latter confirms a valid username.

![alt text](screenshots/1.2.png)

5. Having confirmed a valid username, run a second Intruder attack against
   the `password` parameter (keeping the now-known-valid username fixed),
   using the provided candidate password wordlist.

![alt text](screenshots/1.3.png)

6. Identify the successful password guess by filtering for a response
   that differs from the standard "Incorrect password" response (e.g. a
   redirect to the account page, or a distinct response length/status).

![alt text](screenshots/1.4.png)

7. Log in using the confirmed username and password.

## Result

The lab is solved once you successfully log in using the enumerated
username and cracked password. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/1.5.png)

## Key Concepts

- **Username enumeration:** Any observable difference between "username
  doesn't exist" and "username exists, password wrong" responses — error
  text, status code, response time, response length, or even subtle
  whitespace differences — can be used to enumerate valid accounts.
- **Enumeration enables targeted brute-forcing:** Once valid usernames
  are known, password brute-forcing becomes far more efficient and
  effective than guessing both username and password blindly.