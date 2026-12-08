# Lab: Authentication Bypass via OAuth Implicit Flow

**Category:** OAuth Authentication
**Difficulty:** Practitioner
**Lab link:** https://portswigger.net/web-security/oauth/lab-oauth-authentication-bypass-via-oauth-implicit-flow

## Overview

The client application ("blog" site) uses OAuth's **implicit grant
flow** to authenticate users via a social login provider. After the OAuth
provider redirects back with the user's identity information, the client
application's own code decides who you're logged in as — but it does so
by trusting a parameter (e.g. `email`) taken directly from the callback
request, without properly validating it against a verified, signed token
from the OAuth provider. The goal is to log in as the `administrator`
user without ever actually authenticating as them.

## Vulnerability Point Identified

- **Endpoint:** the client application's OAuth callback handler, e.g.
  `GET /oauth-callback?email=<value>...` or similar.

## Analysis / Steps to Reproduce

1. Log in via the "Log in with social media" flow using your own
   low-privilege OAuth account, and capture the full sequence of
   requests in Burp Suite — paying close attention to the final request
   the client application's own domain receives after the OAuth
   provider's redirect.

2. Send the POST /authenticate request to Burp Repeater. In Repeater, change the email address to carlos@carlos-montoya.net and send the request. Observe that you do not encounter an error.
Right-click on the POST request and select "Request in browser" > "In original session". Copy this URL and visit it in the browser. You are logged in as Carlos and the lab is solved.

![alt text](screenshots/1.1.png)

## Result

The lab is solved once you're logged in as `administrator` without ever
having completed a genuine OAuth authentication as that user. PortSwigger
marks the lab as **Solved**.

![alt text](screenshots/1.2.png)

## Key Concepts

- **The implicit flow puts more trust in the client's own validation
  logic:** Because the implicit grant returns tokens/identity data
  directly to the browser (rather than via a secure, server-to-server
  code exchange), a client application absolutely must independently
  verify the authenticity of any identity claim — trusting a bare
  parameter defeats the entire purpose of using OAuth for authentication.
- **"Who are you?" must come from a verified source:** The client should
  determine identity only via a cryptographically verified `id_token`
  (checking its signature, issuer, and audience) or a direct, fresh call
  to the provider's `/userinfo` endpoint using the actual access token —
  never from a client-echoed parameter in a redirect.
- **This is an authentication design flaw, not an OAuth protocol flaw:**
  The OAuth specification doesn't mandate this insecure pattern; it's an
  implementation choice by the client application that undermines the
  security the protocol is meant to provide.
