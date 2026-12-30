# Kanban board

The live board is in **GitHub Projects**. This file explains the rules and lists the first tasks.

## Columns

| Column | Meaning | Move a task here when |
|---|---|---|
| Backlog | Everything we might do | Someone has an idea |
| This version | Needed for the version we are building now | The team agrees it is needed |
| In progress | Being worked on today | You start it |
| Review / test | Waiting for a teammate | You open a pull request |
| Done | Merged into `main` and working | The pull request is merged |

## Rules

- Each person has one task in **In progress**.
- Every task has one owner.
- A task should take a few days at most. Split bigger ones.
- Move your own tasks.
- If you are stuck for a day, add a comment to the task and tell the team on Discord.
- The organizer checks the board before each weekly update.

## Set up the board

1. Create a project in GitHub with the **Board** layout and link it to this repo.
2. Rename or add columns to match the table above.
3. Create one issue for each task below, choose its owner and add it to the board.
4. Create two milestones, **Version 1** and **Version 2**, and add each issue to one.
5. Give all five members write access to the board, and make it public so the instructor can see it.

## First tasks

### Week 1-2: before writing product code

| Task | Owner | Done when |
|---|---|---|
| Send the Go Check | Bashar | The instructor has replied |
| Turn on the rules for `main` | Bashar | A direct push to `main` is blocked |
| Agree on the event format | Bashar | All five approve it in writing |
| Write the problem page with evidence | Chavi | `docs/problem.md` has at least two sources |
| Compare three existing tools | Sapir | The page says what each does and lacks |
| Write the health rules in plain words | Sapir | Healthy, late, silent and recovered are defined |
| Sketch the status page | Yuval | The team has commented on it |
| Choose two log types and build the VM | Igor | The VM starts and creates both logs |
| Write three failure scenarios | Chavi | Each has steps and an expected result |

### Week 3-4: Version 1

| Task | Owner | Done when |
|---|---|---|
| Receive one event and check its format | Bashar | A valid event is saved and a broken one is rejected |
| Save the last time each source sent data | Bashar | The time updates with every event |
| Send the first log type from the VM | Igor | Real events reach the receiver |
| Send the second log type from the VM | Igor | Both types arrive |
| Detect a silent source | Sapir | Status changes after the time limit passes |
| Detect recovery | Sapir | Status returns to healthy when logs resume |
| Show sources with sample data | Yuval | The page shows name, status and last event |
| Connect the page to real data | Yuval | Stopping a log changes the page |
| Send a test event for each log type | Chavi | Both are received and marked as tests |
| Test the full system | Chavi | One log type is stopped, detected and restored |
| Record a Version 1 clip | Chavi | The clip is in the weekly update |

### Backlog: Version 2 or later

- Show late logs separately from silent ones
- Avoid repeated alerts for the same problem
- Planned maintenance times
- Second server
- Measure detection time and false alarms

### Later features: only if Version 1 works by the end of Week 4

| Order | Task | Owner | Done when |
|---|---|---|---|
| 1 | Incident Lens: save every status change with its time | Bashar | Stopped, detected and recovered are stored |
| 2 | Incident Lens: show one timeline page | Yuval | The page shows the events in the right order |
| 3 | Incident Lens: check the timeline | Chavi | It matches a prepared answer key |
| 4 | Config Guard: collect five settings | Igor | Settings are read without changing the server |
| 5 | Config Guard: compare with the approved values | Sapir | Each setting shows match, changed or unknown |
| 6 | Config Guard: add changes to the timeline | Yuval | A changed setting appears beside the log gap |

The timeline shows what happened and when. It must not claim that a setting caused the problem.

## Task template

```text
Title: Detect a silent source
Owner:
Version: 1
Why: The team needs to know when logs stop.
Done when:
- Status changes to silent after the time limit passes
- A test covers it
```
