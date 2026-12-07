## Lab: Using Application Functionality to Exploit Insecure Deserialization

## Category: Insecure Deserialization
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-application-functionality-to-exploit-insecure-deserialization

## Overview

The application deserializes a PHP object from the session cookie into a class whose magic method (e.g. __destruct() or __wakeup()) performs a sensitive file operation (deleting a specified file). By crafting a serialized object of that class with the file_path-style property pointed at a file the attacker wants removed, and chaining this with application functionality that unlocks protected behaviour once a lock file is deleted, an attacker can indirectly exploit deserialization without needing arbitrary code execution.

## Vulnerability Point Identified
Endpoint: any request causing the session cookie's serialized object to be deserialized (e.g. the account/home page), where the object's class defines a destructor that deletes a file named by one of its properties.

## Analysis
1. Use available information disclosure (e.g. a debug page, stack trace, or source snippet) to identify the class used for deserialization and its property (e.g. CustomTemplate with a template_file_path or similar) whose __destruct() deletes the named file.

![alt text](screenshots/2.1.png)

2. Determine the path of a file whose removal benefits the attacker — in this lab, a lock file that otherwise prevents access to a restricted feature (e.g. a "login as any user without a password" function intended only for internal use before go-live).

3. Craft a serialized object of the vulnerable class with its file-path property set to the lock file's path, Base64-encode it, and submit it as the session cookie.
O:14:"CustomTemplate":1:{s:14:"template_file_path";s:9:"/path/to/lock_file";}

![alt text](screenshots/2.2.png)

4. Trigger deserialization (e.g. reload a page using the cookie) so the destructor fires and deletes the lock file, unlocking the restricted functionality.
Use the now-unlocked functionality (e.g. the password-less admin login feature) to gain administrative access, as directed by the lab.

## Result

The lab is solved once the attacker leverages the deserialization- triggered file deletion to access the previously locked administrative functionality. PortSwigger marks the lab as Solved.

![alt text](screenshots/2.3.png)

## Key Concepts
- Magic methods turn "harmless" deserialization into dangerous side effects: PHP's __wakeup()/__destruct() (and equivalents in other languages) run automatically on deserialization, so any dangerous operation inside them becomes attacker-triggerable simply by crafting the right object.
- Exploiting deserialization doesn't always require code execution: Abusing existing, legitimate application functionality (here, a feature gated by a lock file) in combination with a forged object can be just as effective as a direct remote-code-execution gadget chain.
- Leftover internal/debug functionality is a serious risk: Features meant to be used only during development or pre-launch (like a password-less admin login) must be fully removed or properly secured before going to production, since any residual gate protecting them may be bypassable.