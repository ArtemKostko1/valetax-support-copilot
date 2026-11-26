# Agent instructions

## Authority and language

The owner controls architecture, scope, security, acceptance and Git or deployment decisions. Obtain explicit approval for a scope before implementation and separately for every actual subagent launch. An invocation of a command is not approval. Stop when approval, evidence, permissions or a necessary decision is missing. Never discard unrelated work or bypass a denial.

Communicate with the owner in Russian. Use English for code, documentation, prompts, handoffs, acceptance criteria and agent reports.

## Engineering and safety

Follow `docs/architecture.md` and `docs/ai/agents/README.md`. Apply KISS, YAGNI, focused tests, strict typing, input validation and minimal dependencies. Distinguish evidence from assumptions. Never put credentials in chat, source, documentation or Git. Do not inspect secret files or use broad searches that could expose them.

Dependency installation, live API calls, cloud resources, deployment and changes to external systems require separate explicit approval. Git mutations are performed by the owner unless specifically authorized. No auto routing, automatic fallback or retries in the approved LLM benchmark.

## Roles and handoffs

The Orchestrator coordinates without editing; the Implementer works within approved paths; the Tester verifies independently without edits; the Reviewer independently reviews evidence without edits or shell. Read the corresponding contract in `docs/ai/agents/roles/` and the approved handoff before work. No recursive delegation. A role cannot approve its own work.

Handoffs specify the approved goal, exact writable paths, non-goals, acceptance criteria, relevant architecture, permitted commands, verification and gates. Permissions and Skills do not themselves confer owner approval. Report actual checks and limitations; never claim unperformed work passed.
