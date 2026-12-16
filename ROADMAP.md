# Hawaiian Island Game — Roadmap to Release

**Updated:** December 16, 2026 (Pacific/Honolulu)  
**Status:** Planning complete enough to begin the foundation tasks; implementation has not been validated.  
**Task status and ownership:** [TASKS.md](TASKS.md)  
**Product brief:** [GAME_DESIGN.md](GAME_DESIGN.md)

## Starting point

The repository currently has the design brief, a title-only README before this update, a licence file, and an uninspected `opportunitywatchtower.bundle`. A runnable game, backend, store accounts and app-store builds have not been verified. Audit the bundle before deciding whether any existing work can be reused.

This roadmap, task board and agent instructions are planning deliverables. They are not evidence of completed game features.

## Release target

Ship a mobile kingdom/resource strategy game on **both iOS and Android**, inspired by the classic Utopia experience. Players build their kingdoms and fight **computer-controlled opponents only**. They compete indirectly through an essential cross-platform leaderboard.

Revenue is a core goal. Version 1 should use the selected ads and/or purchase model, with the effect of paid advantages on progression and rankings deliberately defined.

Proposed scope control: start with one coherent kingdom progression, a small resource/building/unit set, a limited sequence of AI encounters and one understandable ranking system. Defer additional social systems, large campaigns and elaborate presentation until the first loop is proven. Direct player-versus-player combat is outside the agreed product.

## Milestones and completion gates

| Milestone | Work packages | Completion evidence |
| --- | --- | --- |
| 1. Foundation and scope | P01–P07 | Reuse audit, version 1 rules, economy/score examples, architecture/contracts, screen plan, account plan and acceptance targets exist. |
| 2. First playable on phones | B01–B06 | A fresh checkout produces test builds; a player can collect, upgrade, fight an AI, receive rewards and resume on iPhone and Android. |
| 3. Reliable progression and ranking | B07–B10 | Validated leaderboard, resilient saves, release content/onboarding, telemetry and recovery tools pass their checks. |
| 4. Working monetization and balance | M01–M03 | Chosen billing/ads work in test environments, reward delivery is reliable, and paid/free progression and ranking effects are understood. |
| 5. Private beta and release candidate | Q01–Q04 | Device and integration checks pass, real testers provide evidence, privacy/store materials are ready and blocking defects are closed. |
| 6. Store approval | R01 | Both stores approve the intended builds and applicable account-level production access is active. |
| 7. Limited public release | R02 | Selected initial markets produce real stability, retention, spending/ad and operating-cost evidence. |
| 8. Version 1 release and operation | R03–R04 | Both platforms are live in selected launch markets with support, monitoring, recovery and an evidence-based next-update plan. |

The task board contains the exact dependencies and done checks. Some milestones overlap; the table is an outcome sequence, not a rule that every worker must wait for an entire phase to finish.

## Build the right things first

### Define the game before splitting implementation

Choose the normal short play session, resource types, upgrade paths, battle rules, timing model and ranking formula. Decide whether progress advances through turns, timers, offline accrual or a combination. Do not silently import mechanics or turn rates from another project.

Set the target audience, presentation scope, release markets, selected monetization channels and maximum early spending. Record the minimum device/OS targets and the intended amount of paid advantage.

### Prove both mobile build paths early

Choose the engine and backend after checking the actual needs: strategy interface, saves, network access, selected ad/purchase SDK support, and iOS/Android distribution. Verify access to the necessary Apple build/signing setup or an appropriate build service, plus real test devices.

The first playable must run on both platforms. A browser preview can help during development, but does not satisfy this milestone.

### Treat ranking and purchases as online systems

A shared leaderboard requires a common online score service. Define the server/client authority boundary before the economy is implemented. Ranked resource gains, battle rewards, purchased entitlements and score updates must be validated against the chosen rules.

Support retries, interrupted sessions, simultaneous sessions, device-clock changes and save migrations. Keep test players and fabricated prototype scores out of live rankings. Choose the guest/account, recovery and deletion experience before storing long-term progression.

### Establish whether the game is enjoyable

Start with a small complete loop and observe new testers using it. Fix confusing progression or empty waiting periods before expanding the amount of content.

Define numerical beta/pilot targets in P07: tutorial completion, next-day and seven-day return rates, crash-free sessions, rank engagement, purchase conversion or rewarded-ad usage, and service cost per active player. Record the sample size and observation window. The targets are project decisions, not universal industry benchmarks.

## Parallel execution plan

Use the user's preferred coding tools as workers and a single coordinator as the integration owner. Assignment is by capability and task, not by a presumed model capability.

| Workstream | Typical packages | Boundary |
| --- | --- | --- |
| Simulation and balance | P03, B02, B05, M03 | Pure rules, configuration and meaningful rule tests. |
| Mobile client and presentation | P05, B03, B09 | Screens, input, onboarding, art/audio integration and device usability. |
| Backend and rankings | B04, B07, B08, B10 | Identity, persisted state, score authority, support and operations. |
| Build, commerce and release | B01, M01–M02, Q01–Q03, R01 | Packaging, selected SDK integrations, verification and store readiness. |

With three workers, the coordinator can combine or rotate these lanes. QA planning and design can run alongside implementation. Dependencies still apply: parallel workers should use approved contracts and fixtures rather than inventing incompatible APIs.

Follow [AGENTS.md](AGENTS.md): claim tasks, use separate branches/worktrees or separate checkouts, define shared interfaces first, and merge small reviewed changes. Only the coordinator updates the shared task ledger. No automatic task assignments or workers were launched by creating these documents.

## Store preparation belongs near the beginning

Start publisher/account preparation during foundation work; finish store materials before external beta when required. Account access, identity checks, signing, agreements, payout setup and tester recruitment can otherwise delay release.

The following official guidance was checked on December 16, 2026. Recheck it before submission because policies and SDK requirements change.

- **Apple beta:** use TestFlight for beta distribution. External testing can require App Review; allow time for that review. [TestFlight guidance][testflight]
- **Google account-dependent gate:** personal developer accounts created after November 13, 2023 currently need at least **12 testers continuously opted into a closed test for 14 days**, followed by an application for production access. Confirm whether this applies to the chosen account; completing the period does not itself approve production access. [Google testing requirements][google-testing]
- **Purchases:** the proposed implementation path is Apple in-app purchase and Google Play Billing for the chosen digital products. Test successful, pending, cancelled, retried and refunded transactions, with entitlement validation and duplicate protection. Restore eligible durable purchases and recover consumable balances through the game's ledger as appropriate. [Apple review guidance][apple-review] · [Google billing][google-billing] · [Google billing tests][google-billing-tests]
- **Privacy and ads:** inventory the data used by the game and its SDKs; complete Apple's privacy disclosures and Google's Data safety form accurately. Apple requires permission through App Tracking Transparency when tracking occurs; an ad integration does not make every use case tracking. [Apple privacy details][apple-privacy] · [Apple review guidance][apple-review] · [Google Data safety][google-data]
- **Accounts:** if the app allows account creation, implement the applicable deletion flows. Apple requires in-app account deletion; Google's requirements include an in-app path and an external web resource for requesting deletion. [Apple account deletion][apple-delete] · [Google account deletion][google-delete]
- **Submission:** prepare accurate screenshots, icon, description, audience/age ratings, support and privacy URLs, reviewer access, functional services and review notes. Confirm current upload SDK, Android target API and billing SDK requirements against the actual build shortly before submission. [Apple review preparation][apple-submit]

Ads, purchases and public availability are future implementation/release tasks. Creating this roadmap has not enrolled accounts, spent money, submitted apps or published a game.

## Release checklist

Before the limited public release:

- [ ] Both mobile builds pass the agreed device/OS matrix.
- [ ] The complete resource/build/AI-battle loop and tutorial work without developer assistance.
- [ ] Save recovery, migrations, retries and network-loss behavior pass.
- [ ] Leaderboard scores are validated, and reset/tie policies match the documented rules.
- [ ] Selected purchases/ads reward exactly once and handle failed or interrupted flows.
- [ ] No unresolved blocker threatens startup, player data, payments or account isolation.
- [ ] Store listings, SDK disclosures, required privacy/account flows and review access are complete.
- [ ] Store approvals and applicable production access are confirmed.
- [ ] Production monitoring, tested backup recovery, restricted support access and a bad-release response plan exist.
- [ ] Pilot markets, recruitment/promotion approach, budget, measurement window and success targets are recorded.

Before broadening the launch, compare actual pilot results with the chosen targets. Fix the loop or operating problems when needed. A live app and a profitable app are separate milestones; report net proceeds and costs rather than treating gross purchases as profit.

For the first 30 days, monitor stability, lost-progress/payment reports, ranking anomalies, retention, ad/purchase performance and operating costs. Keep a small support queue and prioritize the next update from observed results.

## Three controls that keep delivery on track

### One current-status handoff

Keep [PROJECT_STATUS.md](PROJECT_STATUS.md) short and current. The coordinator records what actually works, active task owners/branches, the last verified build and checks, blockers, and the next ready tasks. Update it at handoff or merge boundaries so every coding tool starts from the same facts.

### An economy simulator before live monetization

Make M03 produce a repeatable simulation harness in addition to manual balance review. Model the same starting kingdom under free play, rewarded-ad use and selected paid-boost scenarios over simulated day 1, day 7 and day 30.

Report resource flows, upgrade times, AI progress, score trajectories and the effects of proposed season/reset rules. Vary activity and spending assumptions and flag runaway growth, dead ends or reward loops. These are modeled scenarios, not predictions of real retention, spending or profitability. Use real beta/pilot evidence to update the assumptions.

### A version 1 feature cutoff

Freeze the version 1 feature list when Q02 private beta starts. Put new feature ideas in a post-release backlog. Continue fixes, balancing and required store changes; reopen feature scope only for a release blocker or an explicit owner decision, with the delivery impact recorded. A fast-moving coding team still needs a stable finish line.

## Timing, budget and immediate next actions

There is **no committed release date yet**. Engine choice, weekly availability, reuse from the bundle, artwork scope and account status are unknown. Estimate task sizes after the architecture spike and first playable; add testing windows, review turnaround and defect-fix time. More coding agents can parallelize independent work, but cannot remove these dependencies.

Track one-time and recurring costs separately: publisher accounts, build tooling/devices, art/audio, backend/database, monitoring, selected SDK/services, tester recruitment, support and any paid promotion. Set a spending limit before provisioning paid services.

The next work is concrete:

1. **P01:** inspect the existing bundle and document what is usable.
2. **P02:** choose the smallest first release and the first short play session.
3. **P03–P05:** write the rules, choose the stack/contracts and sketch the phone screens.
4. **P06–P07:** resolve publishing prerequisites and define the acceptance/measurement plan.
5. Start the independent implementation lanes once their prerequisites are met.

[testflight]: https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/
[google-testing]: https://support.google.com/googleplay/android-developer/answer/14151465?hl=en-419
[apple-review]: https://developer.apple.com/app-store/review/guidelines/
[google-billing]: https://developer.android.com/distribute/play-billing
[google-billing-tests]: https://developer.android.com/google/play/billing/test?hl=en
[apple-privacy]: https://developer.apple.com/app-store/app-privacy-details/
[google-data]: https://support.google.com/googleplay/android-developer/answer/10787469?hl=en
[apple-delete]: https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/
[google-delete]: https://support.google.com/googleplay/android-developer/answer/13327111?hl=en
[apple-submit]: https://developer.apple.com/help/app-review/before-submitting-for-review/complete-review/

## Change log

- **2026-12-16:** Created the release roadmap, dependency-based task board and coordination instructions for work across multiple coding tools. Added a shared status handoff, a required economy simulation deliverable and a version 1 feature cutoff.
