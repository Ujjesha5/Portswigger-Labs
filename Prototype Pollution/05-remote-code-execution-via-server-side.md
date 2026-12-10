# Lab: Remote Code Execution via Server-Side Prototype Pollution

**Category:** Prototype Pollution (Server-Side)
**Difficulty:** Expert
**Lab link:** https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution

## Overview

This lab is built on Node.js/Express and, like the privilege-escalation
lab, unsafely merges user-controllable input into a server-side object.
Here, the pollutable server also has admin "maintenance job" tooling
that internally spawns a child process. By polluting properties that
configure how that child process is spawned, arbitrary options passed
to Node's `child_process` APIs (such as `execArgv`) can be used to
inject and execute arbitrary system commands.

## Vulnerability Point Identified

- **Mechanism:** A server-side merge vulnerable to prototype pollution,
  combined with an internal feature (a "run maintenance jobs" action)
  that spawns a Node.js child process whose options (such as
  `execArgv`) are read from the (now polluted) prototype chain when not
  explicitly set.

## Analysis

1. Using the same technique as the privilege-escalation lab, find a
   prototype pollution source — an endpoint that merges user-supplied
   JSON into a server object without filtering `__proto__` — and
   confirm it by polluting a test property and observing it reflected
   back in a response.
2. Since this lab's account already has escalated/admin privileges
   (either by design or by chaining the previous privilege-escalation
   technique), access the admin functionality that includes a **Run
   maintenance jobs** feature.

![alt text](screenshots/5.1.png)

3. Identify the gadget: the maintenance job functionality internally
   spawns a Node.js child process. Because `child_process` methods such
   as `execSync`/`fork` read unset options off the prototype chain, an
   attacker who pollutes properties like `execArgv` can smuggle
   additional Node.js command-line flags (e.g. `--eval`) into the
   spawned process. 
4. Pollute `Object.prototype` with an `execArgv` array containing a
   malicious `--eval` payload that executes an arbitrary system command
   (for example, one that touches or deletes a file, or triggers an
   out-of-band interaction with a Burp Collaborator server to prove
   command execution).

![alt text](screenshots/5.2.png)

5. Trigger the **Run maintenance jobs** feature again so the polluted
   `execArgv` is picked up when the child process is spawned, causing
   the injected command to execute on the server.

## Result

The lab is solved once the injected command executes on the server via
the polluted `execArgv` gadget — for example, by deleting the file
`/home/carlos/morale.txt`. PortSwigger marks the lab as **Solved**.

![alt text](screenshots/5.3.png)

## Key Concepts

- **Prototype pollution escalates differently depending on the
  gadget:** the same root cause (an unsafe merge) can lead to simple
  property-reflection, to privilege escalation (an `isAdmin` gadget), or
  all the way to remote code execution, depending on what later code
  reads from the polluted prototype.
- **`child_process` option objects are a particularly dangerous
  gadget class:** any code path where attacker-influenced data reaches
  the options passed to `exec`, `execSync`, `spawn`, or `fork` is worth
  scrutinizing once a pollution source is confirmed.
