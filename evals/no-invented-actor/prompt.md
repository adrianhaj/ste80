---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Rewrite this 80% of the way to ASD-STE100 and save it to notes.md.

"## Upgrade flow
The server starts one task for each deployment that needs an upgrade. Upgrade and retarget targets are built before the task starts and are then validated against the cluster inventory. Reading the version from the status field is the correct read here, as the spec field is only updated after the rollout. Some clusters run a service mesh, and on those the probe port is excluded from interception."
