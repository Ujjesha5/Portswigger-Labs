Lab: Manipulating WebSocket Messages to Exploit Vulnerabilities

**Category:** WebSockets
**Difficulty:** Apprentice
**Lab link:** https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities

Overview

This lab has a live chat feature built on WebSockets. Messages submitted by
a user are broadcast to other connected users (including a simulated
support agent/victim) and rendered in the chat window. The chat message
content is not sanitized before being rendered in the recipient's browser,
making it vulnerable to stored/DOM-based Cross-Site Scripting (XSS)
delivered over the WebSocket channel instead of a normal HTTP parameter.
The goal is to send a crafted WebSocket message that triggers
`alert(document.cookie)` (or similar) in the victim's browser.

Vulnerability Point Identified

- **Channel:** WebSocket connection used by the live chat (`wss://...`)
- **Message format:** plain text or simple XML-like payload containing the

Analysis

1. Open the live chat on the target site and send a normal test message
   while Burp Suite's Proxy is running with WebSocket traffic capture
   enabled (Burp's **WebSockets history** tab).

2. Inspect the message format sent over the WebSocket

![alt text](screenshots/1.1.png)

3. Right-click the captured message in the WebSockets history and choose
   **"Send to Repeater"** 
4. Edit the message body to include an XSS payload instead of ordinary
   text:
   
   <message><img src=1 onerror=alert(document.cookie)></message>
   
 
5. Send the modified frame over the existing WebSocket connection.
6. The payload is broadcast to other connected clients (simulated victim).
   When the victim's browser renders the message, the injected `<img>` tag
   fires `onerror`, executing `alert(document.cookie)` in their session.

  ![alt text](screenshots/1.2.png)

Result

The lab auto-detects the XSS payload executing in the simulated victim's
browser and marks the lab as **Solved**.

![alt text](screenshots/1.3.png)

Key Concepts

- **WebSockets are just another input channel:** Classic web
  vulnerabilities (XSS, SQLi, etc.) can be delivered through WebSocket
  messages exactly as through HTTP parameters — traditional proxy/testing
  tools need WebSocket-aware support to intercept and replay these frames.
- **Output encoding matters regardless of transport:** The vulnerability
  is really "unsanitized output rendered in the DOM"; the delivery
  mechanism (WebSocket vs. HTTP) is incidental.
- **Tooling:** Burp Suite's WebSockets history and WebSocket-aware
  Repeater let you intercept, modify, and resend individual frames on a
  live connection.
- **Remediation:** HTML-encode/sanitize all user-supplied content before
  rendering it, regardless of which channel delivered it, and apply a
  strict Content-Security-Policy as defense in depth.
