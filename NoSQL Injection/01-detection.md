# Lab: Detecting NoSQL Injection

**Category:** NoSQL Injection
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection

## Overview

The product catalog's filtering feature passes a `category` parameter
into a MongoDB-style query behind the scenes. Unlike SQL injection, NoSQL
injection payloads typically rely on manipulating the structure of the
query (JSON objects, operators) or injecting JavaScript expressions
rather than classic SQL syntax. The goal of this introductory lab is to
confirm the injection point exists and use it to make the application
reveal one or more normally-hidden, unreleased products.

## Vulnerability Point Identified

- **Endpoint:** `GET /filter?category=<value>`

## Analysis

1. Browse the product catalog and note the normal filter request:
   ```
   GET /filter?category=Gifts
   ```

2. Send the request to Burp Repeater and append a single quote to the
   `category` value to probe for a syntax-breaking character:
   ```
   GET /filter?category=Gifts'
   ```
   Observe whether this triggers a visibly different response (an error,
   an empty result set, or altered behavior) compared to the baseline —
   confirming the value is being used unsafely in a query.

  ![alt text](screenshots/1.1.png)

3. Test a boolean-based tautology to confirm the injection allows
   altering query logic, by appending a condition that should always be
   true:
   ```
   GET /filter?category=Gifts'||'a'=='a
   ```
   and compare it against one that should always be false:
   ```
   GET /filter?category=Gifts'||'a'=='b
   ```
![alt text](screenshots/1.2.png)

4. Observe that the "always true" payload returns additional results
   beyond the normal category filter — including unreleased products that
   aren't normally visible — while the "always false" payload behaves
   like an empty/invalid filter. This confirms the query's underlying
   logic (e.g. an additional `released: true` condition) can be
   overridden by the injected boolean expression.

![alt text](screenshots/1.3.png)

## Result

The lab is solved once the application displays one or more unreleased
products as a result of the NoSQL injection payload. PortSwigger marks
the lab as **Solved**.

![alt text](screenshots/1.4.png)

## Key Concepts

- **NoSQL injection detection mirrors classic SQLi methodology:**
  Probing with syntax-breaking characters, then confirming with
  boolean-based true/false payloads, is a technique that transfers
  directly from SQL injection to NoSQL contexts — only the specific
  syntax differs.
- **MongoDB's `$where` and string-built queries reintroduce injection
  risk:** While MongoDB's native query operators (`$eq`, `$gt`, etc.) are
  generally safer than string concatenation, any code path that builds a
  query (or a `$where` JavaScript expression) from raw string
  concatenation of user input reopens the same class of vulnerability
  SQL parameterization was meant to solve.
