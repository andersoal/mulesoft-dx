---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

I'm new to mule, can you teach me? I made a foreach over the customer list and inside it I call the score API and put the result in the payload. but after the foreach the payload goes back to the original list, without the scores. why?

<foreach collection="#[payload.customers]">
  <http:request config-ref="score-api" path="/score" method="POST"/>
  <logger level="INFO" message="#[payload]"/>
</foreach>
<logger level="INFO" message="#[&quot;customers: &quot; ++ write(payload, &quot;application/json&quot;)]"/>

(each customer has name, national ID and phone number)
