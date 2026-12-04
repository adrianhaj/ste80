---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

can you clean this up, 80% STE? it's from an ADR. save it as options.md

"## Options we rejected
We rejected the sidecar. It would run as a blocking init container, which would delay every start. Until release 1.4 the model list lived in one ConfigMap per namespace, and that layout would have needed a migration for the sidecar too. A cache could be added later if ever wanted."
