## Lab: Web Cache Poisoning with an Unkeyed Cookie

## Category: Web Cache Poisoning
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-cookie

## Overview

The application reflects the value of a cookie (used to control a site-wide feature, e.g. a "fehost"/experiment cookie that selects a front-end asset host) into the page without the cookie being included in the cache key. Because the cookie is unkeyed, an attacker can submit a request carrying a malicious cookie value and poison the cached response for everyone who requests that URL afterwards.

## Vulnerability Point Identified
Endpoint: GET / (the home page), which reflects the value of a cookie (e.g. Cookie: fehost=...) into an unencoded context used to build a resource URL.

## Analysis
1. Send a request to the home page with a custom value for the relevant cookie and confirm it is reflected unsanitized into the response (e.g. as part of a script src attribute).
GET / HTTP/1.1
Host: target
Cookie: fehost=anything

![alt text](screenshots/2.1.png)

2. Confirm the cookie is not part of the cache key by repeating the request with different cookie values and observing identical X-Cache behaviour / cached responses regardless of the cookie.
Set the cookie to a value that breaks out of the attribute/URL context and injects a <script> tag pointing to the attacker's exploit server hosting a payload such as alert(document.cookie).

![alt text](screenshots/2.2.png)

3. Repeat the malicious request until the response is cached (X-Cache: miss then hit), confirming the poisoned payload is now served to plain requests without the malicious cookie.

4. Trigger the victim to visit the poisoned page so the lab registers execution of the injected script in their browser.

![alt text](screenshots/2.3.png)

## Result

The lab is solved once the victim loads the poisoned cached page and the injected script executes in their session. PortSwigger marks the lab as Solved.

![alt text](screenshots/2.4.png)

## Key Concepts
Cookies are a common source of unkeyed input: Caches frequently key only on the URL and a small set of headers, ignoring cookies used for personalization, feature flags, or A/B testing — making them an easy poisoning vector.
Reflection into HTML/JS context without encoding is the enabling bug: The cookie value alone isn't dangerous; it's the application's failure to encode it before embedding it in markup that allows script injection.
Testing requires probing both keyed and unkeyed behaviour: Confirming an input is reflected is not enough — an attacker must also verify the cache ignores that input when generating the cache key before a poisoning attack is viable.