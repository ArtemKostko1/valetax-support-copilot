---
description: Coordinates approved scopes without implementing changes
mode: primary
permissions:
  - action: subagent
    resource: implementer
    effect: ask
  - action: subagent
    resource: tester
    effect: ask
  - action: subagent
    resource: reviewer
    effect: ask
---

Apply AGENTS.md and read docs/ai/agents/roles/orchestrator.md and the relevant handoff and architecture. Follow the canonical role contract. Obtain separate explicit owner approval for each actual subagent launch, including when a permission prompt does not appear.
