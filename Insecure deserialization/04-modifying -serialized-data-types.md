## Lab: Modifying Serialized Data Types

## Category: Insecure Deserialization
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-data-types

## Overview

The application's password-reset/comparison logic uses PHP's loose (==) comparison for checking a security-sensitive value. By editing the data type of a field within a serialized PHP object (e.g. changing a string to a boolean), an attacker can exploit PHP's type juggling so that the loose comparison always evaluates to true, bypassing the check entirely.

## Vulnerability Point Identified
Endpoint: the authenticated session cookie carrying a serialized PHP object with a field (e.g. representing a password-reset "secret" or access flag) that is compared using == server-side.

## Analysis
1. Trigger the relevant functionality (e.g. account/password-related action) and inspect the resulting serialized session cookie, identifying a string-typed field being compared against a server-generated secret value.

![alt text](screenshots/4.1.png)

2. Understand that PHP's == operator type-juggles: comparing a boolean true against almost any non-empty value (or 0 == "abc"- style quirks) can satisfy the check without knowing the real secret.
Modify the field's declared type in the serialized string from string to boolean, e.g. change:
s:32:"...somehash...";

to:

b:1;

(adjusting the object's declared property count as needed), re-encode to Base64, and set it as the cookie.

![alt text](screenshots/4.2.png)

3. Resubmit the request with the tampered cookie and confirm the server's loose comparison now succeeds, granting access to the protected functionality (e.g. logging in as another user without knowing their password).

![alt text](screenshots/4.3.png)

4. Use the bypass to access the target account (e.g. administrator) as directed by the lab.

![alt text](screenshots/4.4.png)

## Result

The lab is solved once the attacker gains access to the target account via the type-juggled comparison bypass. PortSwigger marks the lab as Solved.

![alt text](screenshots/4.5.png)

## Key Concepts
- Deserialization exposes internal data types, not just values: Unlike JSON, PHP's native serialization format explicitly encodes each field's type, giving an attacker direct control over whether a field is interpreted as a string, integer, boolean, array, etc.
- Loose comparison (==) in PHP is a known type-juggling hazard: Comparing values of different types can produce surprising "equal" results, and any security check relying on == against attacker-influenced data is a potential bypass.
- Strict comparison (===) and server-side type validation are essential defenses: Security-critical comparisons should enforce both value and type equality, and incoming deserialized data should be validated against an expected schema before use.