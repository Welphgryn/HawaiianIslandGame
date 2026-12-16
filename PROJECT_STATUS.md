# Current Project Status

**Updated:** December 16, 2026 (Pacific/Honolulu)  
**Maintainer:** Coordinator; update at handoff or merge boundaries.

## What is verified

- The repository contains a saved product brief, release roadmap, 28-package task board and shared agent instructions.
- The plan covers iOS and Android, computer-only opponents, a shared leaderboard and selected ads and/or paid advantages.
- The documentation dependency graph has been checked for cycles and local document links checked.
- No playable game build, backend deployment, purchase flow, ad integration or live leaderboard has been verified.
- The existing `opportunitywatchtower.bundle` remains uninspected.

## Work state

- **Current stage:** Foundation; no implementation package is complete.
- **Active workers / branches / PRs:** None assigned by this planning session.
- **Task board:** All 28 work packages remain TODO.
- **Ready next:** P01, repository audit; P02, smallest version 1 and core design decisions.
- **Next unlocks:** Rules and score specification, screen plan, architecture/contracts, account prerequisites and acceptance targets.

## Decisions still needed

The timing model, initial economy and battle rules, ranking formula, paid advantage, engine/backend, visual scope, target audience/markets, weekly capacity and spending limit remain open. See GAME_DESIGN.md and P02–P07.

## Last working build and verification

- **Last working mobile build:** None verified.
- **Build/test commands:** Not established; B01 must document reproducible setup and the real commands.
- **Publisher accounts and store eligibility:** Not checked; P06 owns this.
- **Release date:** Not committed.

## Handoff rules

Read [AGENTS.md](AGENTS.md), then take a ready task from [TASKS.md](TASKS.md). Record ownership before concurrent implementation. Use the [ROADMAP.md](ROADMAP.md) completion gates, including the economy simulator and private-beta feature cutoff.

Replace this snapshot with verified results as work progresses. Record the current commit/build, actual checks and outcomes, active owners, blockers and next ready tasks; do not mark intentions as accomplishments.
