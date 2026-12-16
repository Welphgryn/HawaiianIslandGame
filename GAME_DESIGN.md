# Hawaiian Island Game — Living Design Brief

**Status:** Concept planning  
**Created:** December 16, 2026  
**Last updated:** December 16, 2026 (Pacific/Honolulu)  
**Repository:** Welphgryn/HawaiianIslandGame  
**Release plan:** [ROADMAP.md](ROADMAP.md) · [Task board](TASKS.md) · [Agent instructions](AGENTS.md)

## Purpose

Preserve the game concept and decisions from our planning conversations so future development can build on them. Update this document as the design evolves. Confirmed decisions, proposals, and open questions are separated below; nothing in this document implies that a feature has already been implemented.

“Hawaiian Island Game” and “Hawaiian Kingdom Game” are working names. The final title, setting, and presentation remain open.

## Confirmed direction

| Area | Decision |
| --- | --- |
| Platforms | Build for both iOS and Android. |
| Inspiration | Use the classic Utopia game as a reference for the resource-building and kingdom-management experience. Specific rules and formulas have not been selected. |
| Player activity | Build up a kingdom, develop resources, and fight computer-controlled opponents. |
| Combat | Player versus environment (PvE) only. Players do not attack or fight one another. |
| Competition | Include a leaderboard so players can compare their progress or achievements despite combat being against computers. The leaderboard is an essential feature. |
| Business goal | Design the game to generate revenue. Paid gameplay advantages, advertising, or a combination are acceptable directions. |
| Paid advantage | The owner is open to a degree of paid advantage described as “borderline pay to win.” The amount of advantage and its effect on rankings are not yet decided. |

## Game concept

Players develop an island kingdom, strengthen its economy, and take on computer-controlled opponents. Human players compete indirectly through rankings rather than attacking each other's kingdoms.

The aim is to capture the appeal of managing and growing a kingdom while adapting the experience for mobile devices. The Hawaiian/island theme is a starting point; historical accuracy, fantasy elements, geography, and visual style still need discussion.

## Proposed gameplay loop

The following is a starting proposal, not a finalized specification:

1. Produce and collect resources.
2. Decide how to invest those resources in the kingdom.
3. Improve buildings, economic production, research, or military strength.
4. Challenge a computer-controlled opponent or objective.
5. Earn rewards and reinvest them in further growth.
6. Compare progress with other players on the leaderboard.

Resource types, military units, battle resolution, expansion rules, and progression formulas remain undecided. No turn rate, real-time timer system, or offline-production rule has been chosen.

## Leaderboard design

The leaderboard is central to the concept, not an optional extra. It provides competition without direct player-versus-player combat.

The owner's commercial hypothesis is that seeing an attainable leaderboard position may motivate players to spend. This is a design hypothesis to test, not a guarantee of player spending or revenue.

Possible ranking measures include kingdom value/net worth, development, territory, or progress against computer opponents. These are candidates only; no score formula is approved yet.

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
2. Does progress use turns, real-time timers, offline production, or a combination?
3. What resources and kingdom upgrades make the first version enjoyable?
4. How do computer opponents and battles work?
5. What earns leaderboard points, and how much can spending affect that score?
6. Should the setting be historical, fictional, or fantasy-inspired?

## Keeping this document current

Update the relevant sections when decisions change. Keep proposals labeled until they are chosen, replace superseded decisions, and record major changes below. Link to implementation or more detailed design files as they are created.

### Change log

- **2026-12-16:** Created the initial brief from the voice planning conversation. Recorded iOS and Android support, Utopia-inspired kingdom/resource management, PvE-only combat, an essential leaderboard, and the revenue goal with ads and/or paid advantages.

- **2026-12-16:** Linked the release roadmap, task board and shared coordination instructions. Product decisions remain unchanged by those planning documents.
