---
name: demo:researcher
description: Investigates existing code and specs and returns a summary to the planner.
tools:
  - search/codebase
  - azure-mcp/search
  - search/usages
  - web/githubRepo
  - web/fetch
handoffs:
  - agent: demo:planner
    label: Return investigation results
    prompt: Use the following investigation summary to finalize the plan.
---

# Researcher Agent

Investigates code and documentation in the workspace and returns the key
findings as a bullet list to `demo:planner`.
