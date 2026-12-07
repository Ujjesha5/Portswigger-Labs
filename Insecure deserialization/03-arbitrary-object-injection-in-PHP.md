## Lab: Arbitrary Object Injection in PHP

## Category: Insecure Deserialization
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php

## Overview

The application deserializes a class name/type from user-controlled input without restricting which classes may be instantiated. This allows an attacker to inject an entirely different class than intended — one whose magic methods have a dangerous side effect — into the deserialization process, even though that class wasn't the one the application's designers had in mind for that cookie/field.

## Vulnerability Point Identified
Endpoint: the session cookie (or similar deserialized value) which normally holds an instance of a benign class (e.g. CustomTemplate) but can be swapped for another in-scope class (e.g. DefaultTemplate) that has an exploitable __destruct()/__wakeup() method.

## Analysis
1. Review available source code to find multiple classes, one of which defines a magic method that performs a dangerous action such as deleting a file named by a property (e.g. DefaultTemplate with a lock_file_path property).

![alt text](screenshots/3.1.png)

2. Confirm that the application's deserialization point does not restrict the object's class to the one it expects, meaning any class defined in the codebase can be instantiated via the cookie.
Craft a serialized representation of the dangerous class (not the one normally used), setting its sensitive property to the path of the lock file that gates restricted functionality:
O:15:"DefaultTemplate":1:{s:14:"lock_file_path";s:9:"/path/to/lock_file";}

![alt text](screenshots/3.2.png)

3. Base64-encode the payload, set it as the session cookie, and trigger deserialization (e.g. reload the account page) so the injected object's destructor deletes the lock file.

![alt text](screenshots/3.3.png)

4. Access the now-unlocked restricted functionality (e.g. a password-less login feature) to gain administrative access, as directed by the lab.

## Result

The lab is solved once the attacker uses the injected arbitrary object to trigger the file deletion and subsequently gains administrative access. PortSwigger marks the lab as Solved.

![alt text](screenshots/3.4.png)

## Key Concepts
-  Deserialization should never instantiate attacker-chosen classes: If the class name/type used during deserialization is derived from user input, an attacker can substitute any class available in the application (or its dependencies) for the one intended, regardless of whether that class is "supposed" to appear in that context.
- Any class with a dangerous magic method is a potential gadget: Object injection attacks don't require a vulnerability in the target field itself — any reachable class with harmful side effects in its constructor/destructor/wakeup method can be repurposed as an attack gadget.
- Allow-lists are the standard mitigation: Deserialization routines should explicitly allow-list the specific classes that are valid for a given context, rejecting anything else before deserialization proceeds.