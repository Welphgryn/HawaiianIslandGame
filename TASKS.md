# Shipping Task Board

**Updated:** December 16, 2026 (Pacific/Honolulu)  
**Plan:** [ROADMAP.md](ROADMAP.md)  
**Product decisions:** [GAME_DESIGN.md](GAME_DESIGN.md)  
**Collaboration rules:** [AGENTS.md](AGENTS.md)  
**Short handoff:** [PROJECT_STATUS.md](PROJECT_STATUS.md)

These 28 work packages cover the proposed route from the current concept to release and early operation. All are **TODO**. No worker is assigned and no implementation is claimed. The detailed scope is provisional until the initial design decisions are made.

## How to use the board

The coordinator owns status, ownership and integration updates, including the short PROJECT_STATUS.md handoff. Workers provide evidence in their handoffs rather than editing this board concurrently.

Status sequence: **TODO → CLAIMED → IN PROGRESS → REVIEW → DONE**. Use **BLOCKED** with a reason and the next required action. Use **N/A** only for an explicitly excluded conditional feature, with the reason recorded.

A worker may start when every dependency is DONE or has an accepted N/A decision. A PR is not DONE until it is merged and its completion checks pass. Break large work packages into smaller linked issues or subtasks before implementation, without dropping their acceptance criteria.

**Ready first:** P01 (repository audit) and P02 (version 1 decisions). These can proceed independently. After the rules and shared contracts exist, simulation, client, backend, QA planning and presentation work can proceed in parallel.

## Work packages

### P01 — Audit the existing repository

- **Status:** TODO
- **Suggested lane:** Coordinator
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** None
- **Deliverable:** Inventory the bundle, usable code/assets, build instructions, and existing licence.
- **Done when:** Any reusable material is identified; a reproducible starting point or an explicit fresh-start decision is recorded.

### P02 — Lock the smallest version 1

- **Status:** TODO
- **Suggested lane:** Owner + coordinator
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** None
- **Deliverable:** Update GAME_DESIGN.md with the play loop, target audience, first release markets, budget, scope limits, time model, and selected monetization channels.
- **Done when:** The first playable session and release feature list are specific; unresolved choices have an owner and do not masquerade as decisions.

### P03 — Specify the economy, battles, and score

- **Status:** TODO
- **Suggested lane:** Simulation
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P02
- **Deliverable:** Versioned rules and sample calculations for resources, costs, time, AI opponents, rewards, and leaderboard scoring.
- **Done when:** Worked examples cover a new player, later progression, free play, paid/ad rewards, ties, and any proposed reset rules.

### P04 — Choose the stack and shared contracts

- **Status:** TODO
- **Suggested lane:** Coordinator + engineering
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P01, P02, P03
- **Deliverable:** Architecture decision, client/backend boundary, data schemas, API examples, offline policy, minimum devices, and engine/SDK feasibility spike.
- **Done when:** The chosen stack has a credible iOS/Android build path and supports the selected billing/ads; all implementation lanes agree on versioned contracts.

### P05 — Define screens and presentation

- **Status:** TODO
- **Suggested lane:** Client + design
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P02
- **Deliverable:** Mobile wireframes, navigation, onboarding outline, visual direction, starter content list, and asset budget.
- **Done when:** The resource-to-upgrade-to-battle-to-ranking loop is understandable on a phone; the initial content scope is bounded.

### P06 — Prepare publisher and service accounts

- **Status:** TODO
- **Suggested lane:** Owner + coordinator
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P02
- **Deliverable:** Account inventory for Apple, Google, hosting and selected monetization; publisher identity, app IDs, signing access, agreements, payout setup, and test-account requirements.
- **Done when:** Required access and remaining owner actions are documented; account type and any mandatory testing window are confirmed. Do not put credentials in Git.

### P07 — Write the acceptance and measurement plan

- **Status:** TODO
- **Suggested lane:** QA
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P03, P04
- **Deliverable:** Test matrix, analytics event definitions, defect severity levels, beta recruitment plan, and numerical pilot success targets.
- **Done when:** Each launch gate has a test or measurement, an owner, and a required sample/window; targets are proposals until the owner selects them.

### B01 — Establish builds and environments

- **Status:** TODO
- **Suggested lane:** Build/release
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P04, P06
- **Deliverable:** Documented local setup, CI, signed device builds, dev/staging separation, secret handling, and dependency pinning.
- **Done when:** A clean checkout produces installable test builds on an iPhone and Android device; CI verifies the agreed checks.

### B02 — Implement the kingdom simulation

- **Status:** TODO
- **Suggested lane:** Simulation
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P03, P04
- **Deliverable:** Resource production/spending, upgrades, research and force progression selected for version 1, with configurable balance data.
- **Done when:** Meaningful tests verify costs, rewards, timing and progression limits; examples in P03 match the implementation.

### B03 — Build the playable mobile interface

- **Status:** TODO
- **Suggested lane:** Client
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P04, P05, B01
- **Deliverable:** Kingdom, resource, upgrade and battle screens using the shared contracts and fixtures.
- **Done when:** A player can perform the proposed loop on both device types; loading, empty and error states are handled.

### B04 — Implement identity and persistent state

- **Status:** TODO
- **Suggested lane:** Backend
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P04
- **Deliverable:** Chosen guest/account flow, authenticated API, database schema/migrations, kingdom storage, recovery model and access controls.
- **Done when:** Users cannot read or change another player's private state; saved progression survives restart and the defined recovery flow.

### B05 — Implement computer opponents

- **Status:** TODO
- **Suggested lane:** Simulation
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B02, P05
- **Deliverable:** A small progression of AI-controlled encounters, resolution rules, rewards and defeat/retry behavior.
- **Done when:** Battles are reproducible under the chosen rules, reward once, and contain no player-versus-player attack path.

### B06 — Connect the complete play loop

- **Status:** TODO
- **Suggested lane:** Integration
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B02, B03, B04, B05
- **Deliverable:** An on-device loop backed by the agreed source of truth for economy and battle results.
- **Done when:** Collect, spend, fight, receive rewards, quit, and resume works on both platforms; client edits cannot mint ranked progress.

### B07 — Ship a trustworthy leaderboard

- **Status:** TODO
- **Suggested lane:** Backend + client
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B06
- **Deliverable:** Cross-platform ranking service and UI with own-rank display, ties, update cadence, and any selected season/reset policy.
- **Done when:** Ranks derive from validated progression; forged scores and duplicate rewards are rejected; test accounts are excluded from production rankings.

### B08 — Harden saves and interrupted sessions

- **Status:** TODO
- **Suggested lane:** Backend + QA
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B06
- **Deliverable:** Retry-safe actions, concurrent-session handling, network-loss behavior, time validation and save migrations.
- **Done when:** Disconnect, retry, device-clock change, reinstall/recovery and schema-upgrade tests do not duplicate rewards or silently lose progress.

### B09 — Complete the release experience

- **Status:** TODO
- **Suggested lane:** Client + content
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B03, B05
- **Deliverable:** Tutorial, initial content progression, settings, readable UI, final initial art/audio, accessibility and device performance work.
- **Done when:** New testers can complete the loop without coaching; supported-device performance targets pass and placeholder release content is removed.

### B10 — Add operating tools and telemetry

- **Status:** TODO
- **Suggested lane:** Backend + operations
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B04, P07
- **Deliverable:** Staging/production plan, crash/error reporting, gameplay events, restricted support tools, backups, recovery instructions and service cost alerts.
- **Done when:** Events reconcile with test actions, a backup is restored in a test environment, and incidents can be diagnosed without exposing secrets.

### M01 — Implement purchases if selected

- **Status:** TODO
- **Suggested lane:** Commerce
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B06, P06
- **Deliverable:** Store product configuration, Apple/Google billing integration, validated transaction ledger, fulfillment, refunds and applicable restoration.
- **Done when:** Success, pending, cancel, retry and duplicate callbacks are tested; entitlements are delivered once. Mark N/A with a reason if purchases are excluded from this release.

### M02 — Implement rewarded ads if selected

- **Status:** TODO
- **Suggested lane:** Ads
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B06, P06
- **Deliverable:** Chosen ad SDK, test placements, reward limits, completed-ad verification and applicable privacy/consent behavior.
- **Done when:** Test ads work on both platforms; no-fill, cancellation, interruptions and duplicate callbacks are handled. Mark N/A with a reason if ads are excluded.

### M03 — Balance progression and monetization

- **Status:** TODO
- **Suggested lane:** Simulation + product
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B07, B09, M01, M02
- **Deliverable:** A repeatable economy simulator comparing free/paid/ad scenarios at simulated days 1, 7 and 30, plus selected prices/rewards, score trajectories and tunable balance configuration. Record activity/spending assumptions; the outputs are not revenue predictions.
- **Done when:** Reward sources and sinks reconcile, no repeatable infinite-reward exploit remains, and the intended paid advantage is explicitly documented.

### Q01 — Verify the complete release candidate

- **Status:** TODO
- **Suggested lane:** QA + integration
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** B07, B08, B09, B10, M01, M02, M03
- **Deliverable:** Device/OS test results, API/access checks, purchase/ad scenarios, load tests at the planned pilot size and defect log.
- **Done when:** No unresolved blocker involving startup, saves, reward duplication, purchases or account isolation; agreed performance checks pass.

### Q02 — Run private beta on both stores

- **Status:** TODO
- **Suggested lane:** Product + QA
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** Q01, Q03, P06, P07
- **Deliverable:** TestFlight and Google Play test builds, a frozen version 1 feature list, recruited testers, session/retention/ranking feedback and tracked fixes. Route new features to a post-release backlog.
- **Done when:** Both platforms have real tester evidence; applicable Google testing and production-access requirements are satisfied, not merely assumed.

### Q03 — Prepare store listings and privacy flows

- **Status:** TODO
- **Suggested lane:** Store/release
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** P06, B04, B09, M01, M02
- **Deliverable:** Store copy, screenshots, icon, audience/age ratings, privacy policy, data declarations, support URL, account deletion where applicable, review access and SDK audit.
- **Done when:** Listings match the actual game and SDK data use; links and deletion flows work; current submission requirements are checked.

### Q04 — Close beta findings

- **Status:** TODO
- **Suggested lane:** Coordinator + engineering
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** Q02, Q03
- **Deliverable:** Prioritized fixes, updated balance, regressions, and a release decision with evidence against P07 targets.
- **Done when:** Blocking defects are closed and verified; any missed pilot targets have a documented fix/retest decision.

### R01 — Submit and obtain store approval

- **Status:** TODO
- **Suggested lane:** Release
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** Q04
- **Deliverable:** Final signed builds, review materials, selected in-app products, and responses to Apple/Google review findings.
- **Done when:** Each target store has approved the intended release; any account-level production access is active. Submission alone is not approval.

### R02 — Run a limited public release

- **Status:** TODO
- **Suggested lane:** Product + operations
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** R01
- **Deliverable:** Release in selected initial markets, live support/monitoring, controlled player acquisition, and real retention/revenue/cost measurements.
- **Done when:** The planned observation window and sample are reached; product stability, support and business results support expansion or identify another iteration.

### R03 — Release version 1 on both platforms

- **Status:** TODO
- **Suggested lane:** Owner + coordinator
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** R02
- **Deliverable:** Expand to selected launch markets, publish launch materials, confirm support coverage, and tag the released code/configuration.
- **Done when:** Real users can install and complete the loop on both platforms; saves, ranking, selected monetization, support and monitoring function in production.

### R04 — Operate the first 30 days

- **Status:** TODO
- **Suggested lane:** Operations + product
- **Owner / branch / PR:** Unassigned / — / —
- **Depends on:** R03
- **Deliverable:** Daily early-launch checks, bug triage, balance adjustments, backup checks, cost/revenue review and a prioritized next-release backlog.
- **Done when:** Actual results are recorded and the next update follows player evidence rather than an expanding untested feature list.

## Coordination log

- **2026-12-16:** Initial board created. Dependencies describe future work; they do not imply that agents have started it.
