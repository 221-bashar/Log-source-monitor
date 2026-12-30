# Project conventions

These rules keep our parts working together and prevent merge conflicts. They are a proposal until all five of us approve them.

Branches, pull requests and reviews are explained in [CONTRIBUTING.md](../CONTRIBUTING.md).

## 1. Avoid merge conflicts

- **Stay in your own folder.** If you need a change in someone else's part, ask the owner or create a Jira task.
- **Keep branches short:** one task, merged within two or three days.
- **Update every morning,** before you start working. On your branch, run `git fetch`, then `git merge origin/main`.
- **Change only what the task needs.** Do not reformat, rename or tidy other code in the same pull request.
- **Never use `git push --force`.**

## 2. Files that several people edit

These files cause the most conflicts. Tell the team on Discord before you change one, and merge that change quickly.

| File | Who changes it | Rule |
|---|---|---|
| `requirements.txt` | Bashar | Ask him to add a package. One per line, in alphabetical order |
| `src/receiver/models.py` (event format) | Bashar | The whole team hears about it first |
| Database tables | Bashar | Tell Sapir and Yuval before the change |
| `README.md`, `CONTRIBUTING.md` | Bashar | Small pull requests with only that change |
| `docs/decisions.md` | Sapir | Add new lines at the bottom. Do not edit old ones |
| `.github/` | Bashar | Reviewed by Yuval |

## 3. Shared names

Use exactly these spellings in code, tests, the database and the dashboard.

| What | Exact names |
|---|---|
| Event fields | `source_id`, `log_type`, `event_time`, `received_time`, `is_test`, `message` |
| Log types | `login`, `audit` |
| Statuses in Version 1 | `waiting`, `healthy`, `silent` |
| Statuses added in Version 2 | `late`, `maintenance` |
| Server names | `lab-server-01`, `lab-server-02` |
| Time limit, in seconds | `silent_after` |
| Test event marker | `lsm-test` |
| Addresses | `POST /events`, `GET /sources` |
| Token header | `X-API-Token` |
| Environment variables | `API_TOKEN`, `RECEIVER_URL` |

"Recovered" is the moment a silent source becomes healthy again. It is not a status.

## 4. Time

- Save and send all times in **UTC**, for example `2027-01-10T10:00:00Z`.
- In Python, use `datetime.now(timezone.utc)`, never plain `datetime.now()`.
- Measure silence with `received_time`, not `event_time`.
- Only the dashboard may convert a time to local time, and only for display.

## 5. Code style

| What | Style | Example |
|---|---|---|
| Python files, functions, variables | `snake_case` | `get_status` |
| Python classes | `PascalCase` | `Event` |
| Constants | `UPPER_CASE` | `TEST_MARKER` |
| JavaScript variables and functions | `camelCase` | `loadSources` |
| Folders | lowercase with `_` | `test_events` |

- Write code, comments, commits and docs in English.
- Indent Python with 4 spaces, and HTML and JavaScript with 2. Do not use tabs.
- Keep functions short, with one job each.
- A comment explains **why**, not what the line does.
- In the dashboard, use `textContent`, never `innerHTML`.
- In SQL, pass values with `?`, never by joining text.

## 6. Tests

- Put tests in the matching folder: `src/health/` is tested in `tests/health/`.
- Give every test file a different name, such as `test_health_rules.py`. Two files with the same name in different folders can break pytest.
- Name a test after what it proves: `test_source_is_silent_after_the_limit`.
- Run `python -m pytest` before every push.

## 7. Branches and commits

| Type | Branch | Commit message |
|---|---|---|
| New feature | `feature/LSM-14-silent-source` | `Detect a silent source` |
| Bug fix | `fix/LSM-30-wrong-status` | `Fix status at the exact time limit` |
| Documents | `docs/LSM-9-setup-guide` | `Add lab setup steps` |
| Practice | `practice/my-name` | `Add my introduction` |

`LSM-14` is the Jira task key. Keep it in capital letters so Jira can link the branch to the task.

Start a commit message with a verb: Add, Fix, Change or Remove. Do not write "update" or "changes" alone.

## 8. Never commit

- Passwords, tokens or keys. Set them as environment variables.
- `.venv/`, `monitor.db`, log files or virtual machine files.
- Real names, emails or logs from real people or companies.

## Changing a rule

Open a pull request with the change, tell the team, and add one line to [decisions.md](decisions.md).
