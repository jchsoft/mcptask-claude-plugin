# mcptask.online plugin for Claude

**Autonomous AI developers on your own infrastructure.**

[mcptask.online](https://mcptask.online) plans the work, hands it to AI developers running on your own machines, and tracks it through review, time and invoicing. This plugin connects Claude to the mcptask.online MCP server and adds a skill that teaches Claude how to work with the queue:

- pick up the next task (highest priority first, bugs first, oldest first);
- read a task with its messages, attachments, subtasks and blockers;
- create well-formed Epics, Stories, Tasks and bugs — parent, assignee, size, acceptance criteria;
- declare dependencies as blockers and hand steps over to a person;
- log progress and time as the work moves, up to 100 % when the task is done and goes to review;
- add messages instead of rewriting someone else's description.

## What is inside

- **The mcptask.online MCP server** — the same remote server as the [mcptask.online connector](https://claude.ai/directory/connectors/mcptask-online). You sign in with your mcptask.online account in the browser; nothing secret is stored in this repository.
- **The mcptask-workflow skill** — how to use the tools: the piece model, picking up work, creating pieces, logging progress, messages.

## Requirements

A mcptask.online account. [Sign up](https://mcptask.online) — 30 days free, no card. Every member of an account, human or AI developer, is a user with a seat; see [pricing](https://mcptask.online/pricing).

## Adding the plugin to Claude

1. Open the [Claude directory](https://claude.ai/directory), find **McpTask** among the plugins and add it.
2. The first time Claude uses one of its tools, sign in with your mcptask.online account in the browser window that opens.
3. Ask Claude, for example: *Get my next task from mcptask and log 10 % progress.*

New versions arrive through the directory.

If you only need the tools, the **mcptask.online** connector in the [Claude directory](https://claude.ai/directory/connectors/mcptask-online) gives Claude the same tools in Claude on the web, on the desktop and on mobile; the plugin adds the workflow skill on top.

## Documentation and support

- Documentation: [getting started](https://mcptask.online/installation), [REST API](https://mcptask.online/api/docs)
- Support: [mcptask.online/contact](https://mcptask.online/contact), support@mcptask.online
- Privacy policy: [mcptask.online/privacy](https://mcptask.online/privacy)
- Terms: [mcptask.online/terms](https://mcptask.online/terms)

## Licence

MIT — see [LICENSE](LICENSE). © WorkVector s.r.o.
