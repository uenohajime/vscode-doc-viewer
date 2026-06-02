# Coding Agent Viewer — demo gallery

A collection of screenshots showing how the six custom agents in this
repository (`.github/agents/*.agent.md`) collaborate on GitHub Copilot, captured
with the VS Code extension
[Coding Agent Viewer](https://marketplace.visualstudio.com/items?itemName=uenohajime.vscode-doc-viewer).

> Image files live under [`images/`](images/). See the repository
> [README.md](https://github.com/uenohajime/vscode-doc-viewer/blob/main/README.md)
> for the capture procedure.

## 1. Markdown preview & Outline

Previewing `triage.agent.md` while inspecting the heading structure in the
Outline view.

![Markdown preview](images/01-markdown-preview.png)
![Outline view](images/02-outline.png)

## 2. Agent Collaboration Graph

The full graph of how the six demo agents are wired together via `handoffs`.

![Agent collaboration graph](images/03-agent-graph.png)

`Focus subtree` applied with the `triage` node selected.

![Focus subtree](images/04-focus-subtree.png)

Adding a new handoff via `Add edge` writes it straight back into the source
`*.agent.md` YAML frontmatter.

![Add edge](images/05-add-edge.png)

## 3. Copilot Session Visualizer

A Copilot Chat session that invoked these agents, replayed as a Mermaid
`sequenceDiagram`.

![Copilot session visualizer](images/06-session-visualizer.png)

## 4. Agent Usage

A view that aggregates how many chat sessions each agent has appeared in.

![Agent usage](images/07-agent-usage.png)
