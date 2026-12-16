# Agent Instructions

These shared instructions are for the coordinator and any coding assistant working in this repository. Read them explicitly when starting a session; automatic instruction-file discovery varies by tool.

## Read first

1. [PROJECT_STATUS.md](PROJECT_STATUS.md): the latest short handoff and verified project state.
2. [GAME_DESIGN.md](GAME_DESIGN.md): confirmed product decisions versus proposals.
3. [ROADMAP.md](ROADMAP.md): release milestones and quality gates.
4. [TASKS.md](TASKS.md): current task ownership, dependencies and completion evidence.

Current baseline: planning documents exist. A runnable game, backend and store builds have not been verified. The existing bundle is uninspected. Do not report planned features as implemented.

## Product boundaries

- Target both iOS and Android.
- Kingdom/resource strategy inspired by the classic Utopia experience.
- Combat is against computers only. Do not add attacks against human players.
- A shared leaderboard is essential.
- Revenue comes from the selected purchases and/or ads. The exact paid advantage is a design decision, not permission to invent unrelated monetization systems.
- Engine, backend, detailed rules and timing are undecided until their foundation tasks are completed.
- Follow the user's current instructions when they revise the design, and update the relevant documentation.

## Coordinator and worker roles

The owner intends to use several coding tools, with one coordinator organizing the work. The coordinator owns the shared task board, cross-cutting contracts, integration order and final milestone evidence. Workers own explicitly claimed tasks. Tool and model names do not imply assignments or capabilities.

Before assigning a task, confirm its dependencies are DONE or intentionally N/A. Record the owner, branch and intended files in TASKS.md. If a task is too large, split it into linked subtasks with the same acceptance coverage.

Workers return a concise handoff containing the task ID, changed files, commit/PR, checks actually run and their results, unresolved issues and any contract change. The coordinator marks DONE only after merge and verification, and refreshes PROJECT_STATUS.md at handoff or merge boundaries.

## Keep concurrent work isolated

- Use a separate branch and worktree or separate checkout for every active worker. Start from the current integrated branch.
- Prefer branch names such as `task/B02-simulation` and `task/B03-client`.
- Agree on schemas, API examples and simulation rules before splitting dependent implementations. Use contract fixtures or mocks to unblock interface work.
- Assign shared files to one owner. Workers propose board/specification updates in their handoff; the coordinator applies them.
- Keep a PR focused on its assigned task. Avoid broad formatting, unrelated dependency upgrades or speculative features.
- Never overwrite another worker's changes or force-push shared history. Bring in current changes and resolve conflicts deliberately.
- Merge dependencies before their consumers, then run the relevant integration checks.
- Coordinate changes to contracts, lockfiles, migrations, build configuration and common entry points.

## Engineering expectations

- Record the chosen architecture and reproducible setup when those decisions are made.
- Keep economy/battle formulas testable and configurable. Verify meaningful invariants such as correct resource accounting and rewards issued once.
- Treat network requests, local time, locally stored balances and submitted scores according to the documented trust model.
- Use compatible, versioned data migrations and test save/recovery behavior.
- Keep development/staging data and accounts separate from production.
- Never commit secrets, signing keys or live credentials.
- Verify on both target platforms before claiming cross-platform completion.
- Review code and asset provenance during the initial audit. Preserve existing work until its purpose is understood.

## Scope and completion discipline

Freeze version 1 feature scope when private beta starts. Put new ideas in a post-release backlog; continue fixes, tuning and store-required changes. Record the owner decision and delivery impact if feature scope is reopened.

A roadmap checkbox describes future work, not a completed action or a running agent. Follow the live task and existing user authorization; do not infer a deployment or publication request merely from a release task appearing in the backlog.

Do not choose a major product rule or architecture silently when it changes other lanes. Document a proposal and have the coordinator resolve it with the owner when necessary. Continue independent work while a decision is pending.

Use the smallest relevant set of checks for a change. Documentation edits need link/content checks; gameplay, persistence, purchase and ranking changes need tests of their actual behavior. Do not claim a test passed unless it ran.

Milestone completion requires the evidence in ROADMAP.md and TASKS.md. Distinguish local completion, a submitted PR, a merged change, a passing device build, store submission, store approval and public availability.
