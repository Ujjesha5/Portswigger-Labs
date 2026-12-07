## Lab: Web Cache Poisoning via an Unkeyed Query String

## Category: Web Cache Poisoning
## Difficulty: Practitioner
Lab link: https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query

## Overview

The cache is configured to key responses only on part of the query string (commonly excluding tracking parameters such as utm_content), while the backend application reflects the full, unsanitized query string value into the response. Because the excluded parameter is unkeyed, an attacker can inject a payload through it and poison the cache for the canonical URL.

## Vulnerability Point Identified
Endpoint: GET /?utm_content=... (or similar tracking parameter), whose value is reflected into the page HTML without the parameter affecting the cache key.

## Analysis
1. Add an arbitrary parameter that breaks out of the reflected string and injects an XSS payload:

GET /?evil='/><script>alert(1)</script>

![alt text](screenshots/4.1.png)

2. To simulate the victim, remove the query string from your request and send it again (while using the same cache buster). Check that you still receive the cached response containing your payload.
Remove the cache-buster Origin header and add your payload back to the query string. Replay the request until you have poisoned the cache for normal users. Confirm this attack has been successful by loading the home page in the browser and observing the popup.

![alt text](screenshots/4.2.png)

## Result

The lab is solved once the victim's browser executes the injected script served from the poisoned cache entry for the canonical URL. PortSwigger marks the lab as Solved.

![alt text](screenshots/4.3.png)

## Key Concepts
Tracking parameters are commonly excluded from cache keys: Marketing/analytics parameters like utm_content are often stripped from the cache key for better hit rates, but if the backend still processes and reflects them, this becomes an exploitable gap.
Reflected XSS becomes stored, cache-wide XSS: A normally low-impact reflected XSS is amplified into an attack affecting every visitor to the canonical URL once the response is cached.
Cache configuration and application behaviour must be assessed together: Neither the cache's key configuration nor the application's reflection behaviour is dangerous in isolation; the vulnerability exists in the mismatch between the two.