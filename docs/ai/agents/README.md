# Agent workflow

The owner approves scope, architecture, each actual subagent launch and final acceptance. Apply `AGENTS.md` and the active handoff. Contracts in `roles/` are canonical; OpenCode profiles are adapters.

Workflow: Orchestrator prepares a compact scope; after approval, Implementer implements, Tester checks independently, and an independent Reviewer reviews complete evidence; the owner accepts. Each actual launch requires its own explicit approval. No recursive delegation. Handoffs state the approved goal, exact paths and ownership, non-goals, criteria, architecture, permitted commands, checks, risks and gates.

## Change-review evidence

The owner or an expressly authorized agent with appropriate permissions collects evidence, not the shell-denied Reviewer or Orchestrator. Supply approved scope and criteria, base SHA, the complete tracked diff against that base including staged and unstaged changes, paths and full content of all in-scope untracked files, Tester scenarios and actual results, relevant architecture and known limitations. Exclude secrets and unnecessary personal data. Missing or ambiguous evidence means `BLOCKED`; do not infer a diff or perform a partial change review.

Retain the report before an authorized owner or agent cleans only temporary evidence it created. Refresh evidence after changes and obtain focused independent review when necessary. This is a manual workflow, not existing automation. Before a Git baseline exists, change review may be blocked; any separately approved snapshot review has explicitly limited coverage and does not substitute for change review.

Report checks as PASS, FAIL, NOT RUN, NOT VERIFIED, BLOCKED or PASS WITH NOTES, with evidence and limitations. Runtime permissions, saved approvals and shell behavior are not a substitute for owner approval or an operating-system sandbox.
