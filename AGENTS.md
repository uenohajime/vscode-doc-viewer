# AGENTS.md

List of custom agents defined in this repository for GitHub Copilot, with their
roles. The agent files live under [.github/agents/](.github/agents/).

| Agent             | File                                                                     | Role                                  |
| ----------------- | ------------------------------------------------------------------------ | ------------------------------------- |
| `demo/triage`     | [.github/agents/triage.agent.md](.github/agents/triage.agent.md)         | Entry point; routes requests.         |
| `demo/planner`    | [.github/agents/planner.agent.md](.github/agents/planner.agent.md)       | Task decomposition.                   |
| `demo/researcher` | [.github/agents/researcher.agent.md](.github/agents/researcher.agent.md) | Investigates existing code and specs. |
| `demo/coder`      | [.github/agents/coder.agent.md](.github/agents/coder.agent.md)           | Implementation.                       |
| `demo/reviewer`   | [.github/agents/reviewer.agent.md](.github/agents/reviewer.agent.md)     | Review.                               |
| `demo/doc-writer` | [.github/agents/doc-writer.agent.md](.github/agents/doc-writer.agent.md) | Documentation updates.                |

See [README.md](README.md) for the overall collaboration graph and screenshot
capture procedure.
