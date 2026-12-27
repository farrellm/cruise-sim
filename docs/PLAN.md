# Cruise Sim: Milestones and PRs

Status: draft 6, 2026-12-27. Design: [DESIGN.md](DESIGN.md).

## How to read this

- Each PR is one reviewable change that leaves `master` working.
- **Size** is review effort: S is under about 300 changed lines, M is 300–800, L is 800–1,500. Split anything larger. Generated files and art don't count.
- **Needs** lists PRs that must merge first. PRs that don't depend on each other can run in parallel.
- Milestones 0–3 are detailed. Later ones are firm in scope but should be re-planned at the preceding gate.
- No calendar dates are given, because team size and hours are not known.

## Overview

| # | Milestone | What you can do at the end | PRs |
|---|---|---|---|
| 0 | Foundations and risk checks | Run a test ship natively on Linux, and on an iPhone | 8 |
| 1 | Ship builder | Build, save and reload a ship | 8 |
| 2 | Living ship | Follow individual guests as they live aboard | 9 |
| 3 | First voyage | Play the core loop for profit. **Go/no-go gate** | 8 |
| 4 | Luxury and reviews | Improve a ship by reading its reviews, and charge more for it | 8 |
| 5 | Disasters | Prepare for, fight and recover from trouble | 9 |
| 6 | Arcade and zen | **Public web beta** | 7 |
| 7 | Fleet and career | Play the full game | 9 |
| 8 | 1.0 quality | **Free web edition 1.0**; full game finished on desktop | 6 |
| 9 | Steam 1.0 | **Steam launch** on Linux, Windows and macOS | 7 |
| 10 | Mobile apps | **iOS and Android launches** | 5 |

```
0 → 1 → 2 → 3 → 4 → 5 → 6 (beta) → 7 → 8 (web edition) → 9 (Steam) → 10 (mobile)
                                    └── 9.1–9.3 can start here in parallel
```

## Rules for every PR

- CI passes: types, lint, tests, build, and the determinism check once it exists.
- New rules come with tests. New UI works at 390 points wide with touch, and with mouse and keyboard.
- Player-facing text goes through the string catalogue.
- Tuning values live in `content`, not code.
- Save format changes include a migration and a sample save.
- The PR description includes a screenshot or clip for visible changes.
- Art PRs include the Blender scripts, the rendered images and a contact sheet at game size. You approve the look before merge. Art can follow its feature PR, so placeholders never block gameplay work.

---

## Milestone 0: Foundations and risk checks

**Goal:** settle the choices that would be expensive to change later.

The repository is on GitHub, with `master` as the default branch.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 0.1 | Project and CI | Godot project on a pinned version, typed GDScript with warnings as errors, test framework, `sim` boundary check, headless tests on Linux in GitHub Actions, README, CLAUDE.md | Using a node or clock in `sim` fails CI | M | – |
| 0.2 | Exports and previews | CI builds for Linux, Windows, macOS and web; web preview link per PR; phone and desktop layouts; string catalogue | The same commit runs natively on Linux and opens on an iPhone | M | 0.1 |
| 0.3 | Simulation kernel | Tick loop, seeded random streams, command queue, state hash, banned-function check | 10,000 ticks give the same hash on Linux, Windows, macOS and web | M | 0.1 |
| 0.4 | Simulation host | Speed control, interpolation, background thread on desktop, frame-spread ticks on web | Moving dots stay smooth at 10x with the UI busy; both hosts give the same hash | M | 0.2, 0.3 |
| 0.5 | iPhone web trial | Throwaway scene: 64 × 9 grid, 500 simulated people, pinch zoom, drag-to-place; backgrounding; storage in Safari and Home Screen | Written results for frame rate, memory, download, touch and storage | M | 0.4 |
| 0.6 | Linux and Steam trial | Throwaway scene: 128 × 18 grid, 4,000 simulated people in GDScript; GodotSteam with Valve's test app ID for overlay, achievement and gamepad | Written results for the Linux development laptop and Windows | M | 0.4 |
| 0.7 | Art trial | Render setup, shared camera and lights, asset manifest and checks; one finished cabin, dining room, hull section and a handful of simple pawns, made in Blender through MCP and shown in Godot | You approve the style at phone and desktop sizes; every image rebuilds from its script | L | 0.2 |
| 0.8 | Decision records | Record results from 0.5–0.7; update design and budgets; decide whether a C++ module is needed | Stack and art style confirmed or changed | S | 0.5–0.7 |

**Gate, all four required:**

1. **iPhone:** the 500-person scene holds 30 fps on an iPhone 12-class device within 250 MB, survives backgrounding, and placing a room by touch feels acceptable. If not, try Defold, or drop iPhone web and bring the iOS app forward.
2. **Speed:** 4,000 individually simulated people average 8 ms per tick or less on the development laptop. If not, follow the retreat order in design section 4.7.
3. **Steam:** achievements and gamepad work in the native Linux build. Overlay failure is recorded but does not block.
4. **Art:** you approve the rendered room and the pawns moving through it, and can tell the pawns apart at phone size.

**Hardware needed:** an iPhone, a Windows PC and a Mac (or cloud Mac). Development itself happens on Linux. A Steam Deck is not needed until PR 9.6.

## Milestone 1: Ship builder

**Goal:** building an empty ship is satisfying in itself.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 1.1 | Content schema | Validated definitions for hulls and rooms; ferry hull and first 12 rooms | Invalid content fails CI with a clear message | M | 0.3 |
| 1.2 | Layout rules | Place, remove, move; hull mask, collisions, waterline, room requirements; property tests | Random commands never create an invalid ship | M | 1.1 |
| 1.3 | Ship view and camera | Chunked deck rendering, placeholder art, pan and zoom for touch, mouse and keyboard | Mega-ship grid pans at 60 fps on desktop | L | 0.4, 1.1 |
| 1.4 | Build tools | Room palette, placement ghost, reasons for invalid placement, confirm, undo and redo | A ferry can be built by touch alone | L | 1.2, 1.3 |
| 1.5 | Stairs and elevators | Shafts, cars, served decks, access checks | Unreachable rooms are flagged | M | 1.2, 1.4 |
| 1.6 | Weight and utilities | Stability, trim, power, water and waste; gauges and overlays | Moving the pool up visibly lowers stability | M | 1.4 |
| 1.7 | Saves | Snapshot format, migrations, desktop files and browser storage, autosave slots, export and import | A save made on iPhone loads on Linux | M | 1.2 |
| 1.8 | Art: ferry | First batch of shared parts, ferry hull, first 12 rooms, build-tool icons | A built ferry has no placeholder rooms | L | 0.8, 1.1 |

**Gate:** three people who haven't seen the game each build a working ferry without help.

## Milestone 2: Living ship

**Goal:** the ship is interesting to watch, and layout mistakes are visible.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 2.1 | People and parties | Unique people generated from seeds: names, looks, first 12 traits; parties, segments (first 3), boarding, cabin assignment | 4,000 people load within the desktop budget; the same seed gives the same people | L | 1.2 |
| 2.2 | Movement and routes | Deck graph, cached routes, walking, stairs | Everyone reaches a reachable target; layout edits re-route safely | M | 1.5, 2.1 |
| 2.3 | Elevator simulation | Queues, capacity, dispatch, schedules by time of day | Tests cover dinner rush; no guest waits forever | L | 2.2 |
| 2.4 | Needs and choices | Individual needs, shared party plans with splitting up, daily rhythm, venue scoring, traits, capacity, prices | Guests spread sensibly between venues; each trait measurably changes behaviour | L | 2.2 |
| 2.5 | Guest rendering | Batched layered pawns, slide-and-bob movement, crowd simplification by zoom | Budgets met on iPhone with a 500-guest ship and on the development laptop with the mega-ship | M | 2.1, 1.3 |
| 2.6 | Crew and upkeep | Departments, wages, crew cabins, cleaning, wear, noise and smell | Understaffing visibly slows service | M | 2.4 |
| 2.7 | Inspection and overlays | Tap a room or shaft; crowding, noise, cleanliness, satisfaction overlays | A tester can find the worst bottleneck on a ship | M | 2.3, 2.4, 2.6 |
| 2.8 | Follow a person | Person card with needs, mood and thoughts; event log and timeline; follow camera; pinning and alerts; named crew teams | A tester can explain why a chosen guest is unhappy; following never changes the simulation hash | L | 2.4–2.6 |
| 2.9 | Art: people | Simple pawn parts for guests and crew: bodies, heads, hair, clothes, accessories; tinting; activity props and icons; crowd sprites | Two random guests are easy to tell apart at Room zoom; segments are recognisable at Ship zoom | M | 0.8, 2.5 |

**Gate:** a tester given a badly laid-out ship finds and fixes the main problem unprompted. Left alone for ten minutes, most testers choose to follow someone and can retell what happened to them.

## Milestone 3: First voyage (vertical slice)

**Goal:** the complete loop of build, sail, earn and refit, with one ship.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 3.1 | Voyage ledger | Voyage states, building limits by state, single ledger for money, supplies and satisfaction | Every cent is traceable; totals always balance | M | 2.4 |
| 3.2 | Caribbean map | Natural Earth coastlines; the 8 real ports in the design doc with cited facts; sea-lane graph; map scene and zoom transition | Routes never cross land; every port fact has a source | L | 1.3 |
| 3.3 | Route planner | Home port, stops, speed, duration, fuel and cost forecast | Forecast is within 10% of actual cost in calm conditions | M | 3.1, 3.2 |
| 3.4 | Demand and economy | Bookings, fares, onboard spend, costs, loans, bankruptcy steps | Matches the design doc's ferry example | M | 3.1, 3.3 |
| 3.5 | Port days | Gangway rush, excursions, provisioning, port construction | Port arrival stresses the elevators | M | 2.3, 3.1 |
| 3.6 | Voyage flow and report | Departure checklist, skip to port, simple rating, profit report | A full voyage plays start to finish on iPhone | M | 3.4, 3.5 |
| 3.7 | Balance tool | `simcli` scripted players, many seeds, comparison report in CI | Sensible play survives; careless play struggles | M | 3.4 |
| 3.8 | Art: Caribbean | Map styling, ship miniatures, 8 port scenes | Ports are recognisable without official logos | M | 3.2 |

**Go/no-go gate:** at least 5 testers play for 30 minutes. Continue if most choose to start another voyage unprompted and can name something they want to change on their ship. If not, rework milestones 2 and 3 before adding systems.

---

## Milestone 4: Luxury and reviews

**Goal:** reviews are how the player learns, and class is a real strategic choice.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 4.1 | Guest memories | Each person's notable moments with time, cause and place, built on the 2.8 event log; bounded storage | Every strong mood change has a traceable cause | M | 2.8, 3.1 |
| 4.2 | Luxury class | Advertised class, actual score, requirements, room quality tiers, fare ranges | Overclaiming lowers ratings in balance runs | M | 3.4 |
| 4.3 | Ratings and ticket prices | Expectation model, rolling rating, going-rate multiplier, bookings against fare, pricing screen, critics | Matches the fare examples in the design doc; balance runs show no runaway wins or death spirals | L | 4.1, 4.2 |
| 4.4 | Review text | Reviews written by individuals; templates, segment and trait voices, repetition control, localisable format | 100 reviews in a row read as varied and match the facts | M | 4.1 |
| 4.5 | Review screens | Feed, filters, links to the cause, author card with voyage timeline, "review they would write now", ranked "what to fix" list | One tap goes from a review to its cause or its author, even after the author has left | L | 4.3, 4.4 |
| 4.6 | More to build | Remaining 4 segments, up to 25 rooms, small cruiser hull, marketing | Each segment has a viable ship design | L | 4.2 |
| 4.7 | Relationships and returning guests | Friendships, feuds and romances; remaining 12 traits; company guest book of up to 200; repeat bookings | Friends seek each other out; a returning guest refers correctly to an earlier voyage | L | 4.4 |
| 4.8 | Art: rooms and class | 13 more rooms, quality tiers, small cruiser hull | Quality tiers can be told apart at Ship zoom | L | 4.6 |

**Gate:** testers improve their rating by acting on reviews, and see it raise their ticket prices. Balance runs show profitable 2-star and 4-star strategies.

## Milestone 5: Disasters

**Goal:** trouble that is tense, fair and memorable.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 5.1 | Incident framework | Four phases, alerts, automatic pause, response teams, frequency rules, aftermath costs | A test incident runs through every phase and survives save and load | L | 3.6 |
| 5.2 | Weather and storms | Moving systems, forecast, detours, seasickness, stability effects | Weather is visible before it can hurt you | M | 5.1, 3.3 |
| 5.3 | Fire | Cell spread, doors, zones, teams, evacuation of decks | Good fire doors clearly limit damage | M | 5.1 |
| 5.4 | Stomach bug and medical | Spread through venues, isolation, medical bay, diversion to port | Isolation and cleaning measurably slow spread | M | 5.1 |
| 5.5 | Power, engine and shortages | Failure from wear or overload, load shedding, tow, rationing | Backup power changes the outcome | M | 5.1 |
| 5.6 | Flooding and abandon ship | Zone flooding, trim, pumps, lifeboats, recovery for the company | A compliant ship can evacuate everyone | L | 5.3 |
| 5.7 | Aftermath and tuning | Compensation, press, inspections, safety drills, difficulty and frequency settings, switches per disaster type | Prepared ships fare at least twice as well in balance runs | M | 5.2–5.6 |
| 5.8 | Dark disasters and tone | Light, Serious and Dark tones; person overboard, engine-room explosion, deadly outbreak, sinking with loss; hard choices; tone-aware text | Changing tone never changes the simulation hash; the limits in the design doc hold at every tone | L | 5.7, 4.4 |
| 5.9 | Art: disasters | Fire, smoke, water, damage and storm overlays; rescue boats; separate Serious and Dark art | Light never loads Dark art; you approve the Dark set | L | 5.8 |

**Gate:** after losing to a disaster, testers can say what they would do differently. Testers at each tone find it fits what they chose.

## Milestone 6: Arcade and zen (public web beta)

**Goal:** a complete smaller game that can be released on its own. If scope must be cut, stop here and polish.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 6.1 | Modes and editions | Mode definitions as data, main menu, new-game flow, free web and full export settings | No mode checks exist in `sim`; the web build contains no full-game content | M | 5.8 |
| 6.2 | Zen mode | Money and incident options, everything in the edition unlocked, photo mode | No way to fail; settings change mid-game | M | 6.1 |
| 6.3 | Arcade core | 10-minute run, instant building, escalation, scoring, results | A run ends in 8–12 minutes with a clear score | L | 6.1 |
| 6.4 | Arcade variety | Starting ships, modifiers, medals, daily seed, shareable result, local scores | The same seed gives the same run on all browsers | M | 6.3 |
| 6.5 | Teaching | Contextual tutorial, first-voyage guide, in-game help | A new player finishes a voyage without outside help | M | 6.1 |
| 6.6 | Presentation pass | Fill art gaps for arcade and zen, menus and title screen in Blender art; ambience, music, alerts | No placeholder art in arcade or zen; download budget met | L | 5.9, 6.3 |
| 6.7 | Beta readiness | Opt-in crash reports, feedback link, install prompt, storage warnings, context-loss recovery, offline test | Survives backgrounding on iPhone; works in airplane mode | M | 6.2–6.5 |

The audio source is still undecided. It must be chosen, and any licences secured, by the end of milestone 5.

**Gate:** beta players return for second sessions, crash rate is acceptable, and testers say they would want the full game.

## Milestone 7: Fleet and career

**Goal:** the full game.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 7.1 | Several ships | Company state above ships, ship switching, save migration | Old saves load as one-ship companies | L | 6.1 |
| 7.2 | Summary simulation | Performance profiles, hourly summary updates, disaster policies | Reference ships agree within 5% profit and 0.2 stars | L | 7.1 |
| 7.3 | Detail switching | Create and fold people when changing view; keep records for pinned, reviewing and returning guests | Repeated zooming gives no advantage, stays deterministic, and a pinned guest is the same person afterwards | L | 7.2 |
| 7.4 | Company view | World map, ship status, finances, attention list | Six ships are manageable at 1280 × 800 and at phone size | M | 7.1 |
| 7.5 | Officers and brands | Captains, directors, policies, shared reputation | An ignored ship runs safely for one voyage | M | 7.2 |
| 7.6 | Shipyard | Used market, blueprints, new builds, ocean liner and mega-ship hulls, drydock, sale | A saved blueprint can be built and sailed | L | 7.1 |
| 7.7 | Regions | Mediterranean and Northern Europe, 22 more real ports with cited facts, seasons, port fatigue | Each region favours a different ship design | L | 7.4 |
| 7.8 | Career | Four stages, goals, unlocks, scenarios, sandbox setup | Career is winnable in balance runs; no stage stalls | L | 7.5–7.7 |
| 7.9 | Art: fleet and regions | Ocean liner and mega-ship hulls, company view, two region maps, 22 port scenes | No placeholders in the career | L | 7.6, 7.7 |

**Gate:** testers running three or more ships still spend time at Ship level and enjoy it. If the fleet feels like bookkeeping, reduce ship count and deepen officers.

## Milestone 8: 1.0 quality and free web edition

**Goal:** the full game is finished on desktop, and the free web edition is ready to bring players to it.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 8.1 | Content complete | Fill to the 1.0 content cap | Every item has a purpose in balance runs | L | 7.8 |
| 8.2 | Final art and audio | Last 10 rooms, consistency pass and full re-render, day and night, remaining audio | No placeholders remain; you approve a full contact sheet | L | 8.1, 7.9 |
| 8.3 | Accessibility | Text scaling, colour-safe overlays, reduced motion, captions, keyboard and screen-reader menus | Checklist passes on iPhone and desktop | M | – |
| 8.4 | Performance | Late-game profiling, memory, load time | All budgets met on real devices | M | 8.1 |
| 8.5 | Final balance | Difficulty curves, career pacing, arcade scoring | Targets agreed and enforced in CI | M | 8.1 |
| 8.6 | Free web edition 1.0 | Landing page, link to the Steam game, zen save transfer, credits, licences, privacy notice, release and rollback process | A release and a rollback have both been rehearsed | M | 8.2–8.5 |

## Milestone 9: Steam 1.0 on Linux, Windows and macOS

Native desktop builds exist from PR 0.2, so this milestone covers release quality and Steam. PRs 9.1–9.3 can start after milestone 6. Open the Steam store page as soon as the art direction is final, to gather wishlists.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 9.1 | Desktop release builds | Windowing, file locations, crash handling, Steam Linux Runtime target | Works offline on Linux, Windows and macOS, on at least three Linux distributions | M | 0.8, 1.7 |
| 9.2 | Packaging and signing | Release packaging per platform, Windows signing, macOS notarisation, upload to a private Steam branch | One tagged commit produces every build | M | 9.1 |
| 9.3 | Gamepad | Full gamepad control, on-screen glyphs, readable text at 1280 × 800 | The whole game is playable with a gamepad alone | L | 6.1 |
| 9.4 | Steam features | Achievements, cloud saves, leaderboards, overlay, rich presence | Cloud conflict is handled without losing a save | M | 9.2 |
| 9.5 | Desktop polish | Resolution and interface scaling, settings, key rebinding | Good at 1280 × 800 through 4K | M | 9.1 |
| 9.6 | Steam Deck pass | Native Linux build on real hardware: speed, overlay, controls, suspend and resume, text size, on-screen keyboard, cloud saves with desktop | Runs a mega-ship at 40 fps or better and meets Valve's Deck checklist, or launch goes ahead without claiming Deck support | M | 9.3–9.5, 8.4 |
| 9.7 | Steam release | Store images made in Blender, AI-content disclosure, mature-content survey covering the Dark setting, demo, closed playtest, review submission | Valve approves the Linux, Windows and macOS builds for the same launch day | M | 9.6, 8.6 |

**Needs from you:** a Steamworks account and app fee, an Apple Developer account for macOS notarisation, a Windows signing certificate, and a Steam Deck to borrow or buy for PR 9.6.

## Milestone 10: Mobile apps

These are native Godot exports of the full game, and the first time iPhone players can get it. iOS builds need a Mac. Re-check store rules then, because they change yearly.

| PR | Title | Scope | Done when | Size | Needs |
|---|---|---|---|---|---|
| 10.1 | Mobile builds | Godot iOS and Android exports, lifecycle, safe areas, haptics, full-game performance on phones | Survives being killed in the background without data loss | M | 9.6 |
| 10.2 | iOS features | Game Center, iCloud saves, sharing, purchase or unlock | Passes TestFlight testing | M | 10.1 |
| 10.3 | iOS release | Store page, privacy details, age rating based on the Dark setting, review submission | Approved by Apple | M | 10.2 |
| 10.4 | Android support | Device range, back button, Play Games, performance tiers | Budgets met on a chosen mid-range phone | L | 10.1 |
| 10.5 | Android release | Store page, data safety form, content rating, testing track, submission | Approved by Google | M | 10.4 |

---

## First steps

1. Start with PR 0.1. After it, 0.2 and 0.3 can run in parallel.
2. Run all three trials (0.5, 0.6 and 0.7) before any milestone 1 work. The art trial can start as soon as 0.2 is merged.
