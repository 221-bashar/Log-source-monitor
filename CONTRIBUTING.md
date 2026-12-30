# How we work

## Who does what

This is a proposal. Sapir, Igor and Chavi can swap parts before work starts.

| Member | Owns | Folder | Reviewed by |
|---|---|---|---|
| Bashar (`221-bashar`) | Log receiver, database, connecting the parts | `src/receiver/` | Yuval |
| Yuval (`yuvalad5`) | Dashboard: source list, status, history | `src/dashboard/` | Sapir |
| Sapir (`0xsapir`) | Health rules: healthy, late, silent, recovered | `src/health/` | Bashar |
| Igor (`imarder10-stack`) | Linux lab and sending logs to the receiver | `lab/` | Chavi |
| Chavi (`0xchavy`) | Test events, failure scenarios, full-system tests | `src/test_events/` | Igor |

The reviewer is also the backup: they learn that part well enough to explain and demo it.

### Plan by version

| Member | Week 2: plan | Weeks 3-4: Version 1 | Weeks 5-6: Version 2 |
|---|---|---|---|
| Bashar | Event format, database tables | Receive and store two log types | Connect new features, fix slow parts |
| Yuval | Page sketches | Status page using sample data, then real data | Recovery view, timeline page if we add it |
| Sapir | Write the rules in plain words | Detect silent sources and recovery | Late logs, no duplicate alerts, planned maintenance |
| Igor | Choose two log types, build the VM | Send both log types from one server | Second server, setup guide |
| Chavi | Write the failure scenarios | Send one test event per log type | Measure detection time and false alarms, backup video |

### Later features

If Version 1 works by the end of Week 4, we add small versions of two more ideas, in this order:

1. **Incident Lens:** Bashar saves the status changes, Yuval shows them on a timeline and Chavi checks the order.
2. **Config Guard:** Igor collects five settings, Sapir compares them and Yuval adds the changes to the timeline. Chavi tests it.

### Other roles

- **Team leader:** Bashar. Sends the weekly update.
- **Presentation owner:** Chavi. Starts the slides by Week 3.
- **Organizer:** Sapir. Keeps the board and decision log up to date.

## Agree on this first

Every part uses the same event format, so nobody has to wait for someone else's code. Proposed format:

```json
{
  "source_id": "lab-server-01",
  "log_type": "login",
  "event_time": "2027-01-10T10:00:00Z",
  "received_time": "2027-01-10T10:00:02Z",
  "is_test": false,
  "message": "Failed login for test-user"
}
```

A change to this format needs a message to the whole team before it is merged.

## From task to merge

1. Take a task from the Jira board and move it to **In Progress**.
2. Create a branch from `main`, such as `feature/LSM-14-silent-source`. `LSM-14` is the Jira task key.
3. Make small commits with clear messages.
4. Open a pull request, put the Jira key in its title, such as `LSM-14 Detect a silent source`, and move the task to **Review / test**.
5. The automatic tests run, and your reviewer checks the change.
6. Fix the comments. Once it is approved, **the author** merges it and moves the task to **Done**.

Keep a pull request under about 200 changed lines. Merge with **Create a merge commit**, not squash, so each person's commits stay visible for grading.

## How to review

Do not approve from reading alone. Download the branch and run it.

- [ ] It does what the task says.
- [ ] I ran it, and it works on my computer.
- [ ] I tried one wrong or empty input, and it did not crash.
- [ ] There is a test for the main behavior.
- [ ] There are no passwords, keys, real emails or real personal data.
- [ ] The author explained one part that I chose, in their own words.

The last check matters most when AI helped write the code. If the author cannot explain it, it is not ready.

**Good comments** say what is wrong and why: "This crashes when `event_time` is missing. Can we reject the event instead?"

Review within 24 hours. If your reviewer is away, ask Bashar or Yuval.

## GitHub settings for `main`

Set these under **Settings > Branches**:

- [ ] Require a pull request before merging
- [ ] Require 1 approval
- [ ] Require review from Code Owners
- [ ] Dismiss old approvals when new commits are pushed
- [ ] Require the `tests` check to pass
- [ ] Require all comments to be resolved
- [ ] Apply the rules to administrators too

All five members need **write** access. The `tests` check appears in the list after it has run once.
