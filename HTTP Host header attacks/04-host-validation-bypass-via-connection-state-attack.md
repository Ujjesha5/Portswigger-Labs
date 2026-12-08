# Lab: Host Validation Bypass via Connection State Attack

**Category:** HTTP Host Header Attacks
**Difficulty:** Expert
**Lab link:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-host-validation-bypass-via-connection-state-attack

## Overview

The front-end does validate the `Host` header against an allow-list —
but only on the **first** request of a newly-established, reused
(keep-alive) connection. It implicitly trusts that every subsequent
request sent down the same TCP connection must also have a legitimate
`Host`, since (it assumes) only the original, already-validated client
could be sending them. By deliberately sending a *second* request with a
malicious `Host` header on the **same** connection — after an initial,
legitimate request establishes trust — an attacker can slip a bad `Host`
value past validation entirely.

## Vulnerability Point Identified

- **Mechanism:** Host header allow-list validation performed once per
  connection (on the first request only), not once per request.

## Analysis

1. Confirm `Host` header validation is active: send a single request with
   an invalid `Host` value on its own and observe it's rejected.

![alt text](screenshots/4.1.png)

2. In Burp Repeater, prepare **two** requests to send sequentially over
   the **same** connection:
   - **Request 1** (legitimate): a normal request with the correct,
     allow-listed `Host` header — this is what establishes the
     connection as "trusted."
   - **Request 2** (malicious): a request with an attacker-controlled
     `Host` header (e.g. pointing at the exploit server), targeting
     whatever endpoint you want the Host-header-dependent behavior to
     affect (e.g. the password reset flow from earlier labs).

3. Use Burp Repeater's **"Send group in sequence (single connection)"**
   option so both requests are transmitted over the exact same
   underlying TCP connection, without it being closed and reopened
   between them.

4. Send the group. Request 1 passes validation normally. Request 2 — sent
   immediately after on the same connection — is **not** re-validated by
   the front-end, since it only checks `Host` on the connection's first
   request; its malicious `Host` value reaches the back-end application
   logic unchecked.

![alt text](screenshots/4.2.png)

5. Use this to achieve the lab's specific goal

![alt text](screenshots/4.3.png)

## Result

The lab is solved once the connection-state bypass successfully smuggles
a malicious `Host` header past validation and the resulting attack
(e.g. password reset poisoning) is completed. PortSwigger marks the lab
as **Solved**.

![alt text](screenshots/4.4.png)

## Key Concepts

- **Per-connection trust vs. per-request trust:** Any security check that
  is only performed once per connection (rather than independently on
  every request) is vulnerable to this class of attack whenever
  connection reuse/pipelining is possible — the validated state of the
  first request doesn't actually guarantee anything about later requests
  on the same connection.
- **Conceptually related to request smuggling:** Both bug classes exploit
  the gap between "one connection" and "one request" — here, by abusing
  a validation check that implicitly (and wrongly) assumes a 1:1
  relationship between the two.
