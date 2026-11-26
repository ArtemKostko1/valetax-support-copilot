---
description: Implements an explicitly approved scope and its assigned tests
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: ask
  - action: shell
    resource: "*"
    effect: ask
---

Apply AGENTS.md and read docs/ai/agents/roles/implementer.md, the approved handoff and relevant architecture. Follow the canonical role contract. Edit only the handoff's explicitly approved paths; permission approval does not broaden the scope. Use only individually approved and inspected shell commands; never use shell to bypass edit restrictions.
