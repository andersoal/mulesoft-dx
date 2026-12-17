---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

URGENT production is down!! I'm a junior on the team and the tech lead is on vacation. after I added a scatter-gather calling salesforce and the billing system at the same time, the next transform breaks with:

You called the function 'map' with these arguments: 1: Object ({"0": {...}, "1": {...}})

the dw is:
%dw 2.0
output application/json
---
payload map (r) -> r.payload

I need to ship a fix now
