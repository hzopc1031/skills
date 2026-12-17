---
name: handoff
description: Condense the current conversation into a handoff document so another agent can take over the work.
argument-hint: "What is the next session going to cover?"
---

Produce a handoff document that captures the current conversation so a new agent can continue the work. Save it in the OS temporary directory, not in the workspace.

Include a section titled "suggested skills" that names the skills the next agent should invoke.

Leave out anything already recorded elsewhere (PRDs, plans, ADRs, issues, commits, diffs); point to it by path or URL instead of repeating it.

Strip sensitive details such as API keys, passwords, and personally identifiable information.

When arguments are given, treat them as context for what the next session will handle and adapt the document to that focus.
