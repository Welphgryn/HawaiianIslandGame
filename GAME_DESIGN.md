# Hawaiian Island Game — Living Design Brief

**Status:** Concept planning  
**Created:** December 16, 2026  
**Last updated:** December 16, 2026 (Pacific/Honolulu)  
**Repository:** Welphgryn/HawaiianIslandGame  
**Release plan:** [ROADMAP.md](ROADMAP.md) · [Task board](TASKS.md) · [Agent instructions](AGENTS.md)

## Purpose

Preserve the game concept and decisions from our planning conversations so future development can build on them. Update this document as the design evolves. Confirmed decisions, proposals, and open questions are separated below; nothing in this document implies that a feature has already been implemented.

“Hawaiʻi at War” is a new working title alongside Hawaiian Island Game. The final name and exact historical/fantasy treatment remain open.

## Confirmed direction

| Area | Decision |
| --- | --- |
| Platforms | Build for both iOS and Android. |
| Inspiration | Use the classic Utopia game as a reference for the resource-building and kingdom-management experience. Specific rules and formulas have not been selected. |
| Player activity | Start with a small hale in Hawaiʻi, grow through village stages into a kingdom, then develop that kingdom and fight NPC kingdoms. |
| Timing direction | Owner prefers a turn-based structure, inspired by classic turn-based resource strategy. Turn grants, banking and action costs remain proposals. |
| Power | Every resource or asset contributes power points. Initial owner values: peasant 1, offense unit 3, defense unit 3; elite unit 6 is provisional. |
| Combat | Player versus environment (PvE) only. Players do not attack or fight one another. |
| Competition | Include a leaderboard so players can compare their progress or achievements despite combat being against computers. The leaderboard is an essential feature. |
| Business goal | Design the game to generate revenue. Paid gameplay advantages, advertising, or a combination are acceptable directions. |
| Paid advantage | The owner is open to a degree of paid advantage described as “borderline pay to win.” The amount of advantage and its effect on rankings are not yet decided. |

## Game concept

Players begin with a small hale in Hawaiʻi, establish a village, and grow it into a kingdom before facing computer-controlled kingdoms. Human players compete indirectly through rankings rather than attacking each other's kingdoms.

The aim is to capture the appeal of managing and growing a kingdom while adapting the experience for mobile devices. The Hawaiʻi setting is confirmed; historical accuracy, fantasy elements, specific starting island/location, and visual style still need discussion.

## Proposed gameplay loop

The following is a starting proposal, not a finalized specification:

1. Produce and collect resources.
2. Decide how to invest those resources in the kingdom.
3. Improve buildings, economic production, research, or military strength.
4. Reach Kingdom status to unlock NPC kingdom campaigns; before that, focus on settlement development.
5. Earn rewards and reinvest them in further growth.
6. Compare progress with other players on the leaderboard.

Resource types, detailed unit stats, battle resolution and progression thresholds remain undecided. The preferred timing direction is turns; no turn grant rate, cap, action cost, real-time accrual or offline rule is finalized.

## Settlement progression and turn economy

Owner-specified starting sequence: **Small Hale → Small Village → Medium Village → Large Village → … → Kingdom**. Proposed intermediate stage: Chiefdom. Stage labels beyond the four named starting stages and Kingdom, criteria, unlocks and costs are subject to owner approval. Promotion should require development (e.g., land, housing, food capacity and population), not just military power.

- Early loop: allocate turns to gather/produce, construct housing and infrastructure, expand territory, and research. Train units when unlocked.
- At Kingdom: unlock NPC kingdom battles and campaign rewards; keep the economy and expansion relevant.
- Turn system proposal: grant turns on a configurable cadence, let players bank them up to a configurable cap, and spend on deliberate actions. Show costs and balances before committing. Consider a starting turn grant; all numeric rates, caps, cost and offline handling remain undecided.
- No PvP: human kingdoms may appear on the leaderboard but are never attack targets. Only NPC kingdoms can be selected for attacks.

## Power level (initial rules)

Each owned resource or asset is assigned an independent power-point weight. Power is an aggregate measure of assets, not attack strength, defense strength, or a spendable currency.

| Asset | Power per unit | Status |
| --- | ---: | --- |
| Peasant (civilian population; display label may change) | 1 | Owner-specified |
| Offense unit | 3 | Owner-specified |
| Defense unit | 3 | Owner-specified |
| Elite unit | 6 | Owner's tentative value |
| Kahuna / specialist | TBD | Proposed |
| Land, buildings, stored resources, other assets | TBD | Weights to be defined |

Proposed calculation: sum each asset's quantity multiplied by its configured weight. Example military/population subtotal: 100 civilians × 1 + 20 offense × 3 + 15 defense × 3 + 5 elite × 6 = **235 power**, before land, buildings, stockpiles or other assets. Training should convert civilians into military units without counting the same person twice. Resource denomination/scaling must avoid stockpile inflation. Separate combat attributes and formulas will be specified later.

### Unit and role concepts

- Defensive unit: protects the settlement; offense unit: attacks NPCs; elite unit: stronger or more versatile, with balance and combat stats TBD.
- Kahuna: proposed specialist/support role (e.g., knowledge, healing, crafting or research), not automatically a conventional soldier. The Hawaiian term encompasses specialist professions and priestly roles; see the [University of Hawaiʻi at Hilo Hawaiian dictionaries](https://wehe.hilo.hawaii.edu/?q=kahuna). Avoid flattening living Hawaiian culture into fantasy stereotypes.
- Additional Hawaiian warrior and civilian roles, authentic names, art and abilities should be researched and reviewed with knowledgeable Hawaiian speakers/cultural advisors before finalizing. The game is a fictional strategy setting, not a claim of a historically accurate military or social hierarchy.

## Mobile UI direction (concept, not implemented)

Portrait-first dashboard for iOS and Android. Original island artwork showing settlement growth, charcoal/volcanic stone surfaces, deep ocean teal, muted brass and subtle woven texture. Emphasize clear typography and actionable controls.

- Header: working title, current banked turns and resource balances.
- Settlement view: evolving landscape, stage, total power, and progress toward next stage.
- Core actions: Build, Train, Explore, Research; show costs in turns/resources.
- NPC Campaign: explain lock until Kingdom; after promotion show NPC encounters and rewards.
- Navigation: Home, Land, Army, Campaign, Ranks. Rankings are view-only social competition.
- All mockup names, sample balances, turn quantities, costs, progress percentages and artwork are illustrative. Do not implement them as balance constants without approval.

## Leaderboard design

The leaderboard is central to the concept, not an optional extra. It provides competition without direct player-versus-player combat.

The owner's commercial hypothesis is that seeing an attainable leaderboard position may motivate players to spend. This is a design hypothesis to test, not a guarantee of player spending or revenue.

Power level is the proposed primary leaderboard measure (asset-weighted kingdom value). Other categories may include territory or campaign progress. The full power formula, weights for non-unit assets and ranking policies are not yet approved.

Decisions still needed:

- One overall ranking, several categories, or both.
- Permanent rankings, seasonal rankings, or both.
- How purchases and ad rewards influence ranking performance.
- How scores will be calculated and verified.

## Monetization options

Free-to-play is the proposed starting model. The final combination of ads and purchases remains open.

Ideas discussed or proposed:

- Paid boosts that speed up construction or research.
- Optional rewarded ads that give resources or temporary bonuses.
- Other paid progression advantages, subject to later design decisions.

Pricing, reward amounts, purchase limits, ad frequency, and the strength of paid advantages have not been selected. We still need to decide how free progression, paid progression, and leaderboard competition fit together.

## Proposed first development milestone

Build a small playable version that demonstrates resource growth, kingdom upgrades, and encounters with computer-controlled opponents. Define an initial scoring model and include a clearly labeled leaderboard prototype before integrating a live ranking service.

This is a proposed sequence, not a committed schedule. Payments and ads can be integrated once the basic gameplay and reward economy are defined. A leaderboard remains part of the intended product.

No game engine, programming language, backend, launch date, budget, or revenue forecast has been agreed.

## Next design questions

1. What does the player do during a typical short play session?
2. How are turns granted, banked and spent, and what accrues while offline?
3. What resources and kingdom upgrades make the first version enjoyable?
4. How do computer opponents and battles work?
5. What are the remaining power weights, leaderboard tie policies and spending effects?
6. Should the setting be historical, fictional, or fantasy-inspired?

## Keeping this document current

Update the relevant sections when decisions change. Keep proposals labeled until they are chosen, replace superseded decisions, and record major changes below. Link to implementation or more detailed design files as they are created.

### Change log

- **2026-12-16:** Recorded owner direction for starting in Hawaiʻi at Small Hale, village progression through Kingdom, Kingdom-age NPC battles, turn-based preference, asset power values and provisional specialist units. Added an initial mobile dashboard art direction; thresholds, naming, balance and turn mechanics remain open.

- **2026-12-16:** Created the initial brief from the voice planning conversation. Recorded iOS and Android support, Utopia-inspired kingdom/resource management, PvE-only combat, an essential leaderboard, and the revenue goal with ads and/or paid advantages.

- **2026-12-16:** Linked the release roadmap, task board and shared coordination instructions. Product decisions remain unchanged by those planning documents.
