# Lab: MCP Server Authentication Fails Open

**Category:** MCP (Model Context Protocol) Server Vulnerabilities
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open

## Overview

This MCP server correctly rejects requests that include **no** bearer
token at all — but its handling of a token that's present yet invalid
(not a real, recognized API key) is flawed: instead of rejecting it, the
server falls back to treating the caller as a privileged/default
identity, exposing tools that should never be available to an
unauthenticated or improperly-authenticated client.

## Vulnerability Point Identified

- **Transport:** JSON-RPC 2.0 over HTTP POST to `/mcp`, authenticated via
  `Authorization: Bearer <token>`

## Analysis / Steps to Reproduce

1. Log in with the provided credentials and copy your valid API key from
   the account page.

2. Send an `initialize` request using your valid API key as a baseline,
   and note the instructions/behavior returned:
   ```
   POST /mcp HTTP/1.1
   Host: YOUR-LAB-ID.web-security-academy.net
   Content-Type: application/json
   Authorization: Bearer YOUR_API_KEY

   {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"Burp","version":"1.0.0"}}}
   ```

![alt text](screenshots/4.1.png)

3. List the tools available with this valid key, as a baseline for
   comparison:
   ```json
   {"jsonrpc":"2.0","id":2,"method":"tools/list"}
   ```

![alt text](screenshots/4.2.png)

4. Now send the same requests with **no** `Authorization` header at all,
   and confirm the server correctly rejects them (e.g. with a `401` or
   an equivalent JSON-RPC error).

5. Next, send the request with a **modified, invalid** token so it no
   longer matches any real key:
   ```
   Authorization: Bearer YOUR_API_KEYx
   ```
![alt text](screenshots/4.3.png)

6. Send `tools/list` again with this invalid token and compare the
   response against both the "no token" case and the "valid token"
   case. Rather than being rejected like the missing-token request, the
   invalid token is accepted — and the tool list returned now includes
   privileged tools (such as `delete_user`) that weren't available even
   with your own valid, legitimate API key.


7. Keeping the same invalid `Authorization` header, call the exposed
   privileged tool:
   ```json
   {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"delete_user","arguments":{"username":"carlos"}}}
   ```

8. Send the request. The server executes it, confirming the fail-open
   behavior granted privileged access purely from presenting a token it
   couldn't actually validate.

![alt text](screenshots/4.4.png)

## Result

The lab is solved once `carlos` is deleted using an invalid/unrecognized
bearer token. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/4.5.png)

## Key Concepts

- **Fail-open authentication is a critical design flaw:** Any
  authentication check should default to **denying** access whenever it
  can't positively confirm a credential is valid — treating "unknown
  token" as equivalent to (or more trusted than) "no token" inverts this
  entirely.
- **Comparing three distinct cases is the key testing technique:**
  Systematically testing "no credential," "a known-valid credential,"
  and "a credential that's present but not recognized" — and looking for
  unexpected differences between the last two — surfaces exactly this
  class of bug.
