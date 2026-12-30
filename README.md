# Log Source Monitor

Warns a small security team when an important log source goes silent, even if the server still looks healthy.

**Status:** planning. Production code starts after the instructor approves the Go Check.

## Problem

Security teams depend on logs. When one type of log stops arriving, the server can still look connected, so nobody notices the gap.

## Solution

Log Source Monitor tracks when each log source last sent data, sends test events to prove the path works, and shows when a source goes silent and when it recovers.

## Possible later features

We start these only after Version 1 works from start to finish.

1. **Incident Lens (small version):** one timeline showing when logs stopped, when we detected it and when they recovered.
2. **Config Guard (small version):** checks five settings on the same server and adds any change to the timeline.

## Project guide

- **[Start here: step-by-step build guide](docs/build-guide.pdf)**, with a GitHub section for beginners
- [Who does what, and how we review code](CONTRIBUTING.md)
- [Project conventions: shared names, code style, avoiding conflicts](docs/conventions.md)
- [Kanban board and first tasks](docs/kanban.md)
- [Tools we use](docs/tools.md)

## How we use AI

List each tool and what it was used for. Every member must be able to explain the code we ship.
