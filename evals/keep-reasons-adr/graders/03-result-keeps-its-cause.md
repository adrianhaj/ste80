---
type: llm
focus: trace
weight: 1
---

adr.md still says that replicas of one revision could (or can) serve different model lists for up to a minute, as a result of the kubelet refresh. It does not say that they do serve different lists
