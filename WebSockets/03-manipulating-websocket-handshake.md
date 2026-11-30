Lab: Manipulating the WebSocket Handshake to Exploit Vulnerabilities

**Category:** WebSockets
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities

Overview

This lab's live chat is protected against brute-forcing: after
several failed login attempts from the same client, the server blocks
further attempts. However, the server identifies "the same client" using
the `X-Forwarded-For` header sent during the WebSocket handshake rather
than the actual TCP connection source — a header fully controlled by the
client. 

Vulnerability Point Identified

- **Endpoint:** WebSocket handshake `GET /chat` (or the login flow that
  rides over it), using header `X-Forwarded-For`

Analysis

1. Click "Live chat" and send a chat message. In Burp Proxy, go to the WebSockets history tab, and observe that the chat message has been sent via a WebSocket message.
Right-click on the message and select "Send to Repeater".

2. Edit and resend the message containing a basic XSS payload:

<img src=1 onerror='alert(1)'>

Observe that the attack has been blocked, and that your WebSocket connection has been terminated.

![alt text](screenshots/3.1.png)

![alt text](screenshots/3.2.png)

3. Click "Reconnect", and observe that the connection attempt fails because your IP address has been banned.

4. Add the following header to the handshake request to spoof your IP address:

X-Forwarded-For: 1.1.1.1

![alt text](screenshots/3.3.png)

5. Send a WebSocket message containing an obfuscated XSS payload, such as:

<img src=1 oNeRrOr=alert`1`>

![alt text](screenshots/3.4.png)

Result

![alt text](screenshots/3.5.png)

Key Concepts

- **Handshake headers are attacker-controlled:** Any header sent at
  WebSocket handshake time (just like a normal HTTP request) can be
  freely set by the client, including `X-Forwarded-For`.
- **Never key security controls on spoofable headers:** Rate limiting,
  IP bans, and geo/IP-based access control must rely on the actual
  connection source (as seen by the server/load balancer), not
  client-supplied proxy headers, unless those headers are stripped and
  re-set by a trusted reverse proxy.
- **Brute-force protections need a robust identity signal:** Combining
  per-account lockout with CAPTCHAs or rate limiting on the true source
  IP is far more robust than per-claimed-IP tracking.
- **Burp Intruder for multi-position attacks:** Pitchfork mode lets you
  drive two correlated payload sets (fake IP + password guess)
  simultaneously.
