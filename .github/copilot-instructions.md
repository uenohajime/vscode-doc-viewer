# Copilot instructions — vscode-doc-viewer demo

This repository is a demo workspace for the VS Code extension
[Coding Agent Viewer](https://marketplace.visualstudio.com/items?itemName=uenohajime.vscode-doc-viewer).

- Place custom agent definitions under `.github/agents/**/*.agent.md` (the
  standard GitHub Copilot location).
- When adding a new agent, always keep `namespace: demo` and include at least
  one entry in `handoffs:` that links it to an existing agent (do not leave it
  as an isolated node in the Agent Collaboration Graph).
- Put images for the published site under `docs/images/` and reference them
  from `docs/index.md`.
- This repository contains no application code — only documentation and agent
  definitions.
