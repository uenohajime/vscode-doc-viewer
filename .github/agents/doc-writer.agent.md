---
name: demo:doc-writer
description: Updates README / CHANGELOG to match the implementation, then notifies triage of completion.
tools:
  - search/codebase
  - edit/editFiles
  - azure-mcp/search
  - search/changes
handoffs:
  - agent: demo:triage
    label: Completion notification
    prompt: Documentation updates are complete; notify the user and close the loop.
---

# Doc Writer Agent

Updates Markdown documentation to match the implementation, then notifies
`demo/triage` of completion to close the loop.
