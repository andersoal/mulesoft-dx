---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

hi, I'm an intern and I'm learning dataweave, I don't want just the answer, I want to understand. my transform throws an error:

Cannot coerce Null (null) to Number
4| total: payload.items reduce ((item, acc = 0) -> acc + (item.price as Number) * item.qty)

input:
{"order": "123", "items": [{"sku":"A","price":"10.5","qty":2},{"sku":"B","qty":1}]}

what's wrong?
