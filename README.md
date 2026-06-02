# vscode-doc-viewer demo workspace

This repository is a sample workspace that demonstrates the VS Code extension
[Coding Agent Viewer (`uenohajime.vscode-doc-viewer`)](https://marketplace.visualstudio.com/items?itemName=uenohajime.vscode-doc-viewer).

It ships **six custom agents** for GitHub Copilot that hand off work to one
another via `handoffs`, so you can visualize their collaboration with the
extension's Agent Collaboration Visualizer / Outline / Copilot Session Visualizer
and publish the screenshots on a static site
([docs/](docs/index.md) — intended for GitHub Pages).

## Bundled agents

Six `*.agent.md` files live under [.github/agents/](.github/agents/) (the
standard location recognized by GitHub Copilot). They all use the `demo`
namespace and form the loop below, which renders as a clean DAG in the Agent
Collaboration Graph.

```mermaid
flowchart TD
  triage --> planner
  triage --> researcher
  triage --> doc-writer
  planner --> coder
  planner --> researcher
  researcher --> planner
  coder --> reviewer
  reviewer --> coder
  reviewer --> doc-writer
  doc-writer --> triage
```

| File                                                                     | Role                                               |
| ------------------------------------------------------------------------ | -------------------------------------------------- |
| [.github/agents/triage.agent.md](.github/agents/triage.agent.md)         | Entry point. Classifies the request and routes it. |
| [.github/agents/planner.agent.md](.github/agents/planner.agent.md)       | Task decomposition.                                |
| [.github/agents/researcher.agent.md](.github/agents/researcher.agent.md) | Investigates existing code and specs.              |
| [.github/agents/coder.agent.md](.github/agents/coder.agent.md)           | Implementation.                                    |
| [.github/agents/reviewer.agent.md](.github/agents/reviewer.agent.md)     | Review.                                            |
| [.github/agents/doc-writer.agent.md](.github/agents/doc-writer.agent.md) | Documentation updates.                             |

## Setup

1. Launch VS Code Insiders and open this repository.
2. Install the
   [Coding Agent Viewer](https://marketplace.visualstudio.com/items?itemName=uenohajime.vscode-doc-viewer)
   extension (requires VS Code 1.120 or later).
3. [.vscode/settings.json](.vscode/settings.json) already configures
   `markdownViewer.agentGlob` and other settings for this demo.

## Screenshot capture procedure

Save the captured images under [docs/images/](docs/images/) and link them from
[docs/index.md](docs/index.md). With GitHub Pages configured to publish from the
`main` branch `/docs` folder, the site is served as-is.

Use the file names below — they are the ones referenced by
[docs/index.md](docs/index.md).

| #   | Action                                                                                                             | Output file                             |
| --- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------- |
| 1   | Open `.github/agents/triage.agent.md` and run `Coding Agent Viewer: Open Preview` from the Command Palette.        | `docs/images/01-markdown-preview.png`   |
| 2   | Show the Outline view in the Coding Agent Viewer Activity Bar container.                                           | `docs/images/02-outline.png`            |
| 3   | Click `Open Agent Collaboration Graph` from the Agent Detail view title bar.                                       | `docs/images/03-agent-graph.png`        |
| 4   | Select the `triage` node in the graph and run `Focus subtree`.                                                     | `docs/images/04-focus-subtree.png`      |
| 5   | Use `Add edge` to add a new handoff and capture the source `*.agent.md` YAML being updated.                        | `docs/images/05-add-edge.png`           |
| 6   | Run `Coding Agent Viewer: Open Copilot Session Visualizer` and pick a session that used these agents in this repo. | `docs/images/06-session-visualizer.png` |
| 7   | Show the Agent Usage view in the Activity Bar (invoke each agent at least once in this repo, then Refresh).        | `docs/images/07-agent-usage.png`        |

Capture tips:

- Capture in both Dark+ and Light+ VS Code themes for a richer gallery.
- Wait until the Mermaid / Cytoscape rendering settles before taking the shot.
- The Copilot Session Visualizer reads chat history from **VS Code Insiders**,
  so actually invoke the demo agents in Insiders before capturing.

## Publishing the site (GitHub Pages)

1. In the GitHub repository settings → Pages, choose
   **Source = `Deploy from a branch`**, **Branch = `main` / `/docs`**.
2. [docs/index.md](docs/index.md) becomes the site entry point automatically.
3. Drop any additional images into [docs/images/](docs/images/) and reference
   them via relative paths.

## License

This is a sample repository — reuse it freely.
