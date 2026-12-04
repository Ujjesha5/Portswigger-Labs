# Lab: Server-Side Template Injection with Information Disclosure via User-Supplied Objects

**Category:** Server-Side Template Injection (SSTI)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects

## Overview

This lab is vulnerable to server-side template injection due to the way an object is being passed into the template. This vulnerability can be exploited to access sensitive data.

To solve the lab, steal and submit the framework's secret key.

## Vulnerability Point Identified

- **Parameter:** a user-controllable value substituted into a template
  that also has access to a pre-existing Java object in its rendering
  context (e.g. the current user/session object).

## Analysis

1. Change one of the template expressions to something invalid, such as a fuzz string ${{<%[%'"}}%\, and save the template. The error message in the output hints that the Django framework is being used.

![alt text](screenshots/5.1.png)

2. n the template, remove your invalid syntax and enter the following statement to invoke the debug built-in:

    {% debug %}

Save the template. The output will contain a list of objects and properties to which you have access from within this template. Crucially, notice that you can access the settings object.

![alt text](screenshots/5.2.png)

3. Study the settings object in the Django documentation and notice that it contains a SECRET_KEY property, which has dangerous security implications if known to an attacker.
In the template, remove the {% debug %} statement and enter the expression {{settings.SECRET_KEY}}

![alt text](screenshots/5.3.png)

## Result

![alt text](screenshots/5.4.png)

## Key Concepts

- **Information disclosure as a stepping stone:** Even without full RCE,
  leaking environment variables, classloader paths, or internal
  configuration can reveal secrets (credentials, internal hostnames)
  that enable further attacks.
