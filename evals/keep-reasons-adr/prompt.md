---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Rewrite this ADR section 80% of the way to ASD-STE100. Save it to adr.md.

"## Decision
The model list is written to a ConfigMap that we name by a hash of its content, which makes each name immutable, so a pod that restarts mid-rollout keeps reading its own model list, and the server mounts it read-only. We did not choose a fixed name that is updated in place, since the kubelet refreshes a mounted ConfigMap under running pods at different times, so replicas of one revision could serve different model lists for up to a minute."
