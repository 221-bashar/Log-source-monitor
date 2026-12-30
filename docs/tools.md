# Tools we use

| Purpose | Tool | How we use it |
|---|---|---|
| Project management | GitHub Projects | One board for all tasks, linked to issues and pull requests |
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

## Why GitHub Projects and not Jira

Jira is free for a team our size and is good experience. We chose GitHub Projects because:

- tasks, code and reviews stay in one place
- nobody needs another account or tool to learn
- the course brief recommends it
- the instructor can see the board and commits together as proof of each person's work

If the team prefers Jira, use only Jira. Two boards will quickly disagree.

The columns, rules and first tasks are in [kanban.md](kanban.md).

## Communication rules

- A decision made on Discord or WhatsApp counts only after it is written in `docs/decisions.md`.
- Never post passwords, keys or real personal data in chat, in the repo or in an AI tool.
