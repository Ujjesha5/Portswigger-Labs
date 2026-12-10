# Lab: Privilege Escalation via Server-Side Prototype Pollution

**Category:** Prototype Pollution (Server-Side)
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution

## Overview

This lab is built on Node.js/Express and unsafely merges
user-controllable JSON into a server-side object, allowing
`Object.prototype` itself to be polluted. Because an internal "is this
user an admin" check reads an `isAdmin` property that is normally never
set on regular user objects, polluting that property onto the prototype
causes *every* object — including the logged-in user's own session
object — to inherit `isAdmin: true`.

## Vulnerability Point Identified

- **Mechanism:** The `POST /my-account/change-address` endpoint merges
  the submitted JSON body into a server-side object without filtering
  dangerous keys such as `__proto__`.

## Analysis

1. Log in with the low-privilege credentials, go to the account page,
   and submit the address-change form. In Burp's **Proxy > HTTP
   history**, locate the `POST /my-account/change-address` request and
   note that it sends the form fields as JSON and the response echoes
   back a JSON object representing the user.

![alt text](screenshots/4.1.png)

2. Send the request to Repeater. Add a `__proto__` object containing an
   arbitrary test property to the JSON body:
   ```json
   "__proto__": { "foo": "bar" }
   ```
![alt text](screenshots/4.2.png)

3. Send the request and observe that the response now reflects the
   injected `foo` property — strong evidence that `Object.prototype`
   has been polluted and the property is being inherited through the
   prototype chain.
4. Review the rest of the response body for additional properties that
   hint at privileged functionality — in this lab, an `isAdmin: false`
   field on the user object.
5. Replace the test payload with a payload targeting that field:
   ```json
   "__proto__": { "isAdmin": true }
   ```
![alt text](screenshots/4.3.png)

6. Send the request, then reload the account page. The absence of an
   own `isAdmin` property on the user object (it's inherited from the
   now-polluted prototype) grants access to the admin panel.

7. Use the admin panel to delete the user `carlos`.

![alt text](screenshots/4.4.png)

## Result

The lab is solved once `carlos` is deleted after the `isAdmin` property
is inherited via server-side prototype pollution. PortSwigger marks the
lab as **Solved**.

![alt text](screenshots/4.5.png)

## Key Concepts

- **Server-side merges are more dangerous than client-side ones:** a
  polluted `Object.prototype` on the server affects every request
  handled by that process, not just the attacker's own session.
- **Reflected/echoed properties are a detection technique:** if an
  endpoint reflects back the object it just built, injecting an
  arbitrary `__proto__` property and checking whether it comes back is
  a reliable way to confirm server-side prototype pollution before
  looking for an exploitable gadget.
- **Authorization checks that rely on "is this property truthy"
  rather than "does this object explicitly have this own property"**
  are exactly the kind of gadget prototype pollution turns into a
  privilege-escalation primitive.