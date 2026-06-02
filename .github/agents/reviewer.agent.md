---
name: demo:reviewer
description: Reviews implementation diffs; sends back to the coder if fixes are needed, otherwise hands off to the doc-writer.
tools:
  - search/codebase
  - azure-mcp/search
  - search/usages
  - search/changes
  - read/problems
  - execute/testFailure
handoffs:
  - agent: demo:coder
    label: Request fixes
    prompt: Apply the following review feedback and re-request review when done.
  - agent: demo:doc-writer
    label: Request documentation update
    prompt: The implementation passed review; update README / CHANGELOG to match the changes.
---

# Reviewer Agent

Reviews the diff and hands off to one of the following:

- Issues found → `demo:coder`
- No issues → `demo:doc-writer`
