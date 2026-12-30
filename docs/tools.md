# Tools we use

| Purpose | Tool | How we use it |
|---|---|---|
| Project management | Jira | One board for all tasks |
| Method | Kanban | One active task per person |
| Source control | GitHub | Short branches, merged through pull requests |
| Documentation | GitHub Markdown | Kept in this repo, next to the code |
| Team communication | Discord | Calls, screen sharing and technical questions |
| Instructor updates | WhatsApp | The weekly update from the team leader |
| Automatic checks | GitHub Actions | Runs the tests on every pull request |
| Backend | Python and FastAPI | Receives logs and serves data to the dashboard |
| Database | SQLite | One file, no server to install |
| Diagrams | Mermaid | Written as text inside Markdown files |
| API documentation | Swagger / OpenAPI | Created automatically by FastAPI at `/docs` |
| Testing | pytest | Each person tests their own part |

## Why Jira and not GitHub Projects

Both can run a Kanban board. We chose Jira because the team leader already knows it and many companies use it.

Use only Jira for tasks. Two boards will quickly disagree.

The columns, rules and first tasks are in [kanban.md](kanban.md).

## Communication rules

- A decision made on Discord or WhatsApp counts only after it is written in `docs/decisions.md`.
- Never post passwords, keys or real personal data in chat, in the repo or in an AI tool.
