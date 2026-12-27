# Cruise Sim: Design Document

Status: draft 6, 2026-12-27. "Cruise Sim" is a working title.
Companion document: [PLAN.md](PLAN.md) (milestones and PRs).

Numbers in this document are starting values for tuning, not commitments.

## 1. Summary

Build a cruise ship deck by deck in a side-on cutaway, fill it with passengers, and send it to sea. Then read what they thought of it, fix what they hated, survive what went wrong, and buy a second ship.

**The core idea:** SimTower with a building that moves. The ship is a closed system. Passengers cannot leave between ports, supplies run down, weight affects handling, and major construction waits until you dock. Your layout, route and price all meet in one place: the reviews.

### Design pillars

1. **Every problem is visible, and it happened to someone.** If guests are unhappy, the player can see the elevator queue or the cabin beneath the nightclub that caused it.
2. **Decisions connect across zoom levels.** Route affects ship design (cold routes need indoor venues); ship design affects route (range, draft, speed).
3. **Trouble makes stories.** Disasters are systems the player prepared for, or didn't. They are not random fines.
4. **Good in ten minutes, good for ten hours.** Every session ends at a natural stop: arriving in port.

### Goals and non-goals for 1.0

| Goals | Non-goals |
|---|---|
| Full game as a native Steam app on Linux, Windows and macOS, with Steam Deck support checked before launch | Multiplayer |
| Free web edition on desktop and iPhone: arcade and one-ship zen | Full game in the browser |
| One codebase and one save format everywhere | 3D or walk-around view |
| Full, arcade and zen modes | User accounts or required online services |
| Fully playable offline | Realistic naval architecture or navigation |
| Native iOS and Android apps possible later without a rewrite | Modding support (content is data-driven, so it stays possible) |

## 2. The game

### 2.1 Core loops

| Loop | Length at 1x | What the player does |
|---|---|---|
| Moment | 5–30 s | Spot a queue, mess or incident; respond |
| Day at sea | 4 min | Manage the daily rhythm: breakfast, pool, dinner, shows, sleep |
| Voyage | 12–28 min | Depart, visit ports, return, read reviews, collect profit |
| Refit | between voyages | Rebuild using what the reviews said |
| Company | hours | Upgrade hulls, open regions, grow a fleet |

Speeds are pause, 1x, 3x and 10x, plus "skip to next port", which stops automatically for incidents. Building and planning always work while paused.

### 2.2 Zoom levels

| Level | Shows | Main decisions |
|---|---|---|
| **Room** | One venue and the individual people in it | Upgrade, staffing, prices; follow a person |
| **Ship** | Full cutaway, deck by deck | Layout, elevators, crew, incident response |
| **Voyage** | Regional sea map, route, weather | Ports, speed, detours, provisioning |
| **Company** | World map, all ships, finances | Fleet, brands, loans, new regions |

Room and Ship are one continuous pinch or scroll zoom. Voyage and Company are separate scenes joined by a transition when the player zooms past the limit. Buttons and keys reach every level directly, so zoom is never the only way there.

Overlays at Ship level: crowding, noise, cleanliness, satisfaction, weight, power, and hazard.

### 2.3 Building the ship

The ship is a 2D grid seen from the side. Each **cell** is one deck high; rooms are one or more cells wide and one to three decks tall. The hull shape masks which cells can be used.

| Hull class | Grid (cells × decks) | Passengers | Unlock |
|---|---|---|---|
| Coastal ferry | 40 × 6 | 120 | Start |
| Small cruiser | 64 × 9 | 500 | Stage 2 |
| Ocean liner | 96 × 13 | 1,600 | Stage 3 |
| Mega-ship | 128 × 18 | 4,000 | Stage 4 |

The free web edition uses the first two hulls.

**Room categories**

- **Cabins:** inside, ocean view, balcony, suite, crew. Windows need decks above the waterline. A cabin's view is a property of its type; the depth of the ship is not modelled.
- **Food:** buffet, main dining, specialty restaurant, café, bar, galley. Restaurants need galley capacity.
- **Fun:** pool, theatre, casino, gym, spa, nightclub, kids' club, shops, promenade.
- **Transport:** stairs, elevator shafts, service elevators, gangway.
- **Operations:** bridge, engine, generator, laundry, stores, water plant, medical bay, fire station, lifeboats, waste.

**What makes a ship different from a tower**

- **Adjacency:** noise, smell and vibration spread to nearby cells. Engines and nightclubs make bad neighbours; stores and corridors make good buffers.
- **Weight:** heavy rooms high up reduce stability, which worsens seasickness and storm risk. Uneven bow-to-stern weight costs fuel. Both show as simple gauges. Side-to-side list is not modelled because the view has no depth.
- **Utilities:** power, water and waste are ship-wide capacity against demand. There is no pipe or wire laying.
- **Safety:** lifeboat seats must cover everyone aboard or the ship may not sail. Bulkheads and fire doors divide the ship into zones used by disasters.
- **When you can build:** furnishing and small swaps any time; room construction in port; transport shafts and structural changes only in drydock.

### 2.4 Elevators and movement

Elevators are the central layout puzzle, as in SimTower.

- A shaft has up to 8 cars. The player sets which decks each serves and can give schedules by time of day.
- Guests take stairs for up to 3 decks, and accept at most 2 transfers.
- Demand is spiky: dinner seatings, show endings, and especially the gangway rush in port.
- Service elevators keep crew, food and luggage away from guests.
- Long waits lower satisfaction, and the shaft is recorded as the cause so a review can name it.

### 2.5 Passengers and crew

**Everyone aboard is a unique person you can watch.** Each guest has a name, age, look, home town, two or three traits, and their own needs, mood and history. Guests travel in **parties** of 1–4 who share a cabin, a budget and a daily plan. Party members eat together but split up for the afternoon, so one goes to the spa while another queues for the slide.

- **Needs:** food, rest, fun, relaxation, social, hygiene, comfort. People choose a venue by need, distance, price, crowding and taste.
- **Segments:** families, retirees, couples, party-goers, luxury travellers, adventurers, business groups. Each weighs needs, price and ports differently.
- **Traits:** about 24, each changing behaviour the player can see, such as Light Sleeper, Foodie, Impatient, Seasick, Gambler, Hates Crowds, Early Bird.
- **Memory:** each person keeps their strongest positive and negative moments with time, place and cause. These feed the reviews.

**Watching people**

- Tap anyone to open their card: what they are doing and why, needs, mood, current thoughts, party, and the day so far as a timeline. For example: "14:10 waited 22 minutes for elevator B. 14:35 pool full, gave up. 14:50 ice cream, much better."
- **Follow** keeps the camera on them across decks. **Pin** up to 10 people to get notified about their big moments.
- Thoughts are short lines built from real events, never random flavour text. If someone complains of noise, there is noise.
- **Relationships:** guests become friends, fall out, or (adults only) start a romance when they keep meeting in the same places. Friends plan activities together, so a good bar produces stories.
- **Returning guests:** the company remembers up to 200 notable guests, such as reviewers, pinned people and disaster survivors. Some book again and compare the ship with last time.
- Following someone never changes what they do. Everyone on the ship being viewed is simulated the same way, watched or not.

**Crew** are staffing levels per department, constrained by crew cabins and wages. Morale falls with overwork and poor quarters, which slows service. Officers and members of housekeeping, repair, medical and fire teams are also unique people with names, skills and histories, and can be followed. Other visible crew are decoration.

### 2.6 Routes and voyages

- Real-world geography, stylised, with **real ports**. Three regions in 1.0, about 30 ports:
  - **Caribbean (first):** Miami, Nassau, Cozumel, George Town, Falmouth, San Juan, Charlotte Amalie, Philipsburg.
  - **Mediterranean:** Barcelona, Palma, Marseille, Civitavecchia (Rome), Naples, Valletta, Dubrovnik, Kotor, Piraeus (Athens), Santorini, Istanbul.
  - **Northern Europe:** Southampton, Amsterdam, Hamburg, Copenhagen, Oslo, Bergen, Geiranger, Stockholm, Tallinn, Helsinki, Reykjavik.
- Location, climate and rough ship size limits come from cited public sources. Fees, prices and appeal are game values. The credits say that no port endorses the game.
- Port art avoids official logos, and avoids modern buildings and artworks whose designs may be protected. Story text never blames a real port or authority for a disaster, and real historical disasters are not re-enacted.
- The player picks a home port, stops, days at sea and speed. Ships follow a hand-authored graph of sea lanes, so routes never cross land.
- Ports have fees, appeal by segment, seasons, a dock size limit, and supply prices. Each port can wear out if the same ship visits too often.
- Speed trades time against fuel, which rises steeply (roughly the cube of speed).
- Weather systems move across the map. The player can detour, slow down, skip a port, or risk it.
- Provisioning covers fuel, food and water. Too little means shortages; too much means weight and waste.

### 2.7 Luxury level

Each ship has an **advertised class** of 1 to 5 stars, chosen by the player, and an **actual luxury score** (0–100):

`35% cabin quality + 25% service (crew per guest) + 25% facilities + 15% condition`

Class sets the base fare, which segments book, and what guests expect. Higher classes also have hard requirements, such as specialty dining for 4 stars. Overclaiming earns more per ticket and then bad reviews; an honest 2-star ship can be loved and profitable. **Luxury is a strategy, not a ladder.**

### 2.8 Reviews and ratings

**Reviews are written by the people you watched.** Each guest's score compares experience to expectation:

`stars = clamp(3.5 + (experience − expectation) / 15, 1, 5)`

Experience is the segment-weighted average of need satisfaction over the voyage, adjusted by remembered moments. Expectation comes from advertised class, fare paid and current reputation.

- About 5% of guests post a review, weighted towards the very happy and very unhappy. Members of one party can disagree.
- Text is assembled from templates using the person's real memories and traits. No generative AI or network is involved.
- **Every complaint is a link.** Tapping "we waited forever for the elevator" moves the camera to that shaft and shows the overlay.
- **Every review has an author.** Tapping the name opens that person's card and voyage timeline, with the moments behind the score highlighted. It works after they have gone ashore, because reviewers' histories are kept.
- **It also works forwards.** A guest's card shows the review they would write now, so the player can step in before the voyage ends.
- Similar complaints group into a ranked "what to fix" list.
- Ship rating is a rolling average that favours recent voyages. Rating sets both how many people want to book and how much they will pay (below).
- Critics visit occasionally, unannounced, with extra weight.

**Ratings set ticket prices**

`going rate = class base fare × rating multiplier × route and season`

| Ship rating | 2.0 | 2.5 | 3.0 | 3.5 | 4.0 | 4.5 | 5.0 |
|---|---|---|---|---|---|---|---|
| Multiplier | 0.55 | 0.70 | 0.85 | 1.00 | 1.15 | 1.35 | 1.60 |

- The player sets any fare. Below the going rate the ship fills faster; above it bookings fall off steeply, and almost nobody pays more than 1.5 times the going rate.
- For the starting ferry (section 2.9), moving from 3.5 to 4.5 stars lifts the fare from $90 to about $121 and adds roughly $11,300 a voyage when full. Falling to 2.5 stars cuts it to $63 and turns the $6,970 profit into a loss of about $2,750.
- A higher fare also raises expectations, so a price rise must be earned. This naturally limits runaway success.
- To prevent a death spiral, ratings move gradually, new ships count as 3.5 stars for their first three voyages, and discounts and refits both help a poor ship recover.
- The pricing screen shows what the rating is worth, such as "your 4.2 stars add $21 per night", and which complaints cost the most.

### 2.9 Economy

Income is fares, onboard spending and excursion commission. Costs are crew, fuel, food, port fees, maintenance, loans and construction.

Starting ferry, one 3-night voyage at full occupancy (120 guests):

| Item | Calculation | Amount |
|---|---|---|
| Fares | 120 × 3 × $90 | $32,400 |
| Onboard spend | 120 × 3 × $25 | $9,000 |
| Crew | 45 × 3 × $70 | −$9,450 |
| Fuel | 3 × $3,500 | −$10,500 |
| Food | 120 × 3 × $18 | −$6,480 |
| Port fees | 2 × $2,500 | −$5,000 |
| Maintenance | 3 × $1,000 | −$3,000 |
| **Profit** | | **$6,970 (17%)** |

These fares assume a 3.5-star rating. Break-even is about 96 guests, or 80% full. That makes occupancy, and so reputation, matter from the first voyage. A headless balance tool tests these numbers across many simulated voyages.

Running out of cash triggers an emergency loan, then a forced ship sale, and only then bankruptcy.

### 2.10 Fleet

- Buy used ships (cheap, worn, awkward layouts) or commission new ones from saved blueprints.
- Each ship has a captain and hotel director whose skill and policies run it when the player is elsewhere.
- Ships can share a brand. Shared brands share reputation, good and bad.
- The Company view flags ships needing attention. Unwatched ships must be safe to ignore for one voyage.

### 2.11 Disasters

Every disaster runs through **warning → onset → response → aftermath**. Preparation (rooms, crew training, maintenance, layout) must matter more than reaction speed, particularly on touch screens. An alert pauses the game or slows it to 1x, by player preference.

| Disaster | How it works | Prepare with | Respond with |
|---|---|---|---|
| Stomach bug | Spreads between parties through shared venues | Medical bay, cleaning, uncrowded buffets | Isolate cabins, close venues, deep clean |
| Fire | Spreads cell to cell; stopped by fire doors | Fire station, doors, maintenance | Send teams, seal zones, evacuate decks |
| Engine or power failure | Demand exceeds capacity, or poor maintenance | Backup generator, upkeep | Shed load, repair, call a tow |
| Storm | From the weather map; scales with stability | Stability, stabilisers | Detour, close decks, secure ship |
| Flooding | Hull damage fills zones, tilting the ship bow or stern | Bulkheads, pumps | Seal doors, pump, abandon ship |
| Medical emergency | A guest needs care the ship may lack | Medical bay level | Treat, divert to port, airlift |
| Supply shortage | Provisioning error or missed port | Reserve stores | Ration, emergency resupply |

Aftermath covers compensation, inspections, press coverage and repair. Abandoning ship is possible: a well-equipped ship evacuates everyone and the company survives.

**Two further incidents, switched off by default when a new game starts in Light**

| Incident | How it works | Prepare with | Respond with |
|---|---|---|---|
| Person overboard | Accident in heavy weather or on a poorly kept deck | Railings, deck closures, lookout training | Turn back, launch rescue boat, call coastguard |
| Engine-room explosion | Neglected engines under heavy load; starts fire and flooding | Maintenance, bulkheads, engine placement | Seal zones, rescue teams, abandon ship |

Outbreaks also have a rare deadly strain, and flooding can end in a sinking with people still aboard. These can force hard choices, such as sealing a flooding zone before everyone is out.

#### Disaster settings

| Setting | Options |
|---|---|
| **Tone** | Light, Serious or Dark (below) |
| **Frequency** | Off, rare, normal, frequent |
| **Types** | Each disaster can be switched off on its own |

| | Light | Serious | Dark |
|---|---|---|---|
| Worst outcome for people | Injured and airlifted | Deaths, reported in text | Deaths, seen aboard |
| What is shown | Slapstick, smoke, rescue | Distress, covered stretchers | Panic, bodies at a distance, abandoned decks |
| Aftermath | Lawsuits, jokes in the press | Inquiries, families, memorial | As Serious, plus named victims and their stories |

- **Tone changes presentation, not difficulty.** The simulation records a "critical outcome" with the same cost and reputation damage at every tone. Tone decides whether that means an airlift or a death, so it can be changed at any time without affecting saves, balance or replays. Changing tone mid-game does not turn any disaster type on or off.
- Frequency and types are game rules. They are stored in the save, and are fixed for the arcade daily seed so that scores compare fairly.
- The player chooses a tone at first launch. Serious is preselected in the full game and Light in the free web edition.
- **Limits at every tone:** no gore, no suffering in close-up, no children shown as casualties, and no self-harm theme in overboard incidents.
- After a death, reviews, music and crew messages drop their humour for the rest of the voyage.
- Store age ratings must be declared for the darkest setting, not the default.

### 2.12 Modes

The free web edition includes arcade, and zen with one ship. All modes run the same simulation with different **rule data**. Mode-specific branches in simulation code are not allowed.

| | Full game | Arcade | Zen |
|---|---|---|---|
| Structure | Four-stage career, or sandbox | One ship, one 10-minute scored run | Endless |
| Scope | All zoom levels, fleet | Ship and Room; route preset | All, player's pace |
| Money | Full economy | Simplified cash and score multiplier | Off, or gentle |
| Disasters | On, all settings available | Frequent and escalating; tone adjustable | Off, or cosmetic weather |
| Failure | Bankruptcy | Rating reaches zero | None |
| Unlocks | By progress | Fixed kit, rotating modifiers | Everything |
| Extra | Scenarios | Daily seed, medals | Photo mode |

**Career stages:** 1. Ferry (learn to build and break even). 2. Regional line (routes, class, reviews). 3. Ocean line (disasters at full strength, second ship). 4. Fleet (brands, mega-ships, several regions).

**Arcade in detail:** a prebuilt but flawed ship leaves port. Demand grows each "day" (about 90 seconds), the player builds instantly from limited cash, and incidents escalate. Score is happy guests × rating multiplier. The daily seed is the same for everyone.

## 3. User experience

- **iPhone is a first-class target,** not a port. The baseline is a 390-point-wide screen, portrait and landscape. A cutaway is wide, so landscape is preferred for building and portrait suits management and reading.
- **Input:** touch, mouse and keyboard from the start; gamepad on desktop and later Steam Deck. All input becomes the same abstract actions. Nothing depends on hover, right-click or a long press alone.
- **Building on touch:** choose a room, drag a ghost shown above the finger, then confirm. Undo is always available until the change is paid for.
- **Accessibility:** scalable text, touch targets of at least 44 points, colour-blind-safe overlays with patterns, reduced motion (ship sway and shake), captions for sound cues, and no required fast reactions outside arcade.
- **Localisation:** all strings are externalised from the first PR. English ships first. Review templates must use a message format that supports plural and gender rules.
- **Art:** a warm, toy-like dollhouse look. Everything is modelled in Blender and rendered from the side into 2D images, so the game stays 2D. Strong silhouettes matter most, because rooms are often seen small. **People are simple pawns,** in the spirit of RimWorld rather than The Sims: their stories carry the detail, not their animation. See section 4.12.
- **Audio:** layered ambience that follows zoom (murmur, venue, ocean), adaptive music, clear alert sounds. Blender cannot produce this, so it needs its own source (section 6).
- **Originality:** genre inspiration only. No SimTower or RimWorld names, art or interface copying, and no real cruise brands.

## 4. Technical design

### 4.1 Stack decision

**Decision: Godot 4, one project, with the game written in typed GDScript.** It exports native apps for Linux, Windows and macOS now, native iOS and Android apps later, and a web build for browsers. No Electron or other browser wrapper is used.

| Option | For | Against | Verdict |
|---|---|---|---|
| **Godot 4 + GDScript** | Native on every target including Linux; strong 2D and UI tools; free, open source; runs headless for tests; established Steam add-on | iPhone Safari is its weakest target; GDScript is slow for heavy simulation | **Chosen** |
| Defold | Very small web builds; native on all targets | UI tools are basic for a management game; smaller community | Fallback if Godot fails on iPhone |
| Rust or C++ with a custom renderer | Fastest; full control | We would build the UI, tools and asset pipeline ourselves | Rejected |
| Unity | Mature, broad store support | Heavy on mobile web; licensing | Rejected |
| TypeScript in Electron | Best browser version | Not native | Ruled out by requirement |
| TypeScript in Tauri | Smaller than Electron | Still a web view; developers report the Steam overlay does not attach on Windows; a different browser engine on each system | Rejected |

**Why the iPhone risk is now acceptable.** The free web edition holds only arcade and one-ship zen, on ships of up to 500 passengers. The mega-ship and fleet never have to run in Safari. Milestone 0 still tests this on a real iPhone before the game is built.

**Constraints that keep the web build safe**

- **GDScript, not C#:** Godot 4 cannot export C# projects to the web, per its current documentation.
- **Compatibility renderer everywhere:** it is the only one the web supports, and using it on all platforms keeps one look and one set of bugs.
- **Single-threaded web export:** the default, and the one Godot says works well on iOS.
- **No native extensions (GDExtension) in shared code:** they need special web builds, and the Rust binding's documentation says they do not work in Safari. The Steam add-on is an extension, so it is included in desktop builds only.
- **Pinned engine version:** start on the current stable release (4.8 according to secondary sources; confirm in PR 0.1). Upgrade only between milestones.

**If GDScript is too slow,** the hot loops move to C++ as a module compiled into our own Godot builds. That works on every platform, including Safari, but means maintaining custom export templates. It is a fallback, not the starting point.

### 4.2 Linux and Steam

- Linux is a primary platform: development, CI and headless tests all run on it, and it ships on the same day as Windows.
- Steam gets a **native Linux build**. The Steam Deck is meant to run this build, not the Windows one through Proton.
- **No Steam Deck is available during development,** so Deck testing waits until milestone 9. Until then, the Linux development laptop (Intel i7-8550U, integrated UHD 620 graphics) stands in for it, running at the Deck's 1280 × 800. Its graphics should be weaker than the Deck's, so passing there is encouraging, but it is not proof.
- Builds target the Steam Linux Runtime so they do not depend on the player's distribution.
- Steam features use the GodotSteam add-on, which lists Linux, Windows and macOS support. Milestone 0 tests the overlay on desktop Linux and Windows. Its behaviour on the Deck stays unconfirmed until milestone 9.

### 4.3 Architecture

```
┌─────────────── Godot scenes ───────────────┐        ┌──────────────────┐
│ UI panels ─┐                               │        │ sim (plain       │
│            ├─ actions ─► commands ─────────┼───────►│ GDScript objects)│
│ Game view ─┘                               │        │ fixed ticks      │
│    ▲                                       │        │ seeded random    │
│    └── view state ◄── read-only views,  ◄──┼────────┤                  │
│                       events               │        └──────────────────┘
│ platform interface                         │
└──────┬───────────────┬───────────────┬─────┘
      web       desktop (Steam)   mobile (later)
```

```
project.godot
sim/        Rules only: no nodes, scenes, input, clock or file access
content/    Rooms, hulls, ports, segments, disasters, modes, review text
view/       Ship, map and company scenes; camera; overlays
ui/         Panels, theme, build tools
platform/   Interface plus web, desktop, Steam and mobile implementations
tools/      simcli: headless runner for balance, replay and benchmarks
art/        Blender scripts, shared parts, render settings, asset manifest
assets/     Rendered images and audio used by the game
tests/
export_presets.cfg
```

A CI check enforces the `sim` boundary. The view never changes simulation state directly; it only sends commands.

### 4.4 Simulation

- **Fixed tick:** one tick is one game minute. A day is 1,440 ticks, so 1x runs at 6 ticks per second and 10x at 60. The view interpolates between ticks.
- **Compressed movement:** elevators move 1 deck per tick and guests walk about 2 cells. This is unrealistic by the clock, but it makes distance matter and looks right at 1x.
- **Work only when needed:** people schedule their next decision and sleep until then. Most do nothing on most ticks, which is what makes GDScript viable. Parties plan together, which saves work.
- **Threads:** desktop builds may run the simulation on a background thread. The web build runs it on the main thread, spread across frames. Results must be identical.
- **Deterministic:** the same version, seed and command log give the same result on every platform. This supports bug reports, daily seeds, replays and tests.
  - All randomness comes from our own integer generator, with one seeded stream per system.
  - Money is integer cents. Global random functions, clock access and trigonometric or power functions are banned in `sim` by a CI check. Lookup tables or basic arithmetic replace them.
  - Iteration order is explicit. CI compares state hashes across Linux, Windows, macOS and web builds.
- **Data layout:** people and parties use packed arrays indexed by ID. Other entities are plain objects, not scene nodes.
- **Identity:** names, looks and biographies are generated from a person's seed when needed, so they cost almost nothing to store. Each person keeps a fixed-size log of up to 24 events as codes, turned into text only when shown.
- **Pathfinding:** a graph of deck segments and transport links, with cached routes recalculated only when the layout changes.
- **Commands:** the only way to change state. Each is validated and returns either success or a displayable reason.

### 4.5 Many ships at once

Simulating every guest on every ship is too expensive, so there are two levels of detail:

- **Detailed:** the ship being viewed. People, elevators and spread are fully simulated.
- **Summary:** all other ships. Results per game hour come from a **performance profile** measured by running the ship's layout in detail, off to the side, for a sample voyage whenever its layout or policies change.

Rules that keep this honest:

1. The voyage ledger (money, satisfaction totals, supplies, condition) is the authority in both levels.
2. Switching happens through a command, so replays stay deterministic.
3. Zooming in creates people from the ledger and seed. Zooming out folds them back. The same seed gives the same people, and pinned guests, reviewers and returning guests keep their full record.
4. An automated test requires both levels to agree within 5% on profit and 0.2 stars on rating, across a set of reference ships.
5. A disaster on a summary ship is resolved by its officers' policies unless the player steps in, which switches it to detailed.

This is the hardest technical part of the full game. It is deferred to milestone 7, but the ledger it needs is built in milestone 3.

### 4.6 Rendering and UI

- Rooms are grouped per deck, and only visible groups draw. Guests use batched drawing, not one node each. Each pawn is a few layered, tinted parts. Distant guests become crowd sprites and then density shading.
- UI uses Godot's built-in controls with one shared theme and separate phone and desktop layouts.
- Panels refresh at most 10 times per second and only when their data changes.
- Loss of the graphics context, reported on iOS browsers, must not lose progress. The page reloads into the latest autosave if it cannot recover.

### 4.7 Performance budgets

| Metric | iPhone 12-class, Safari (500 people) | Development laptop, native Linux at 1280 × 800 (4,000 people) |
|---|---|---|
| Frame rate | 60 fps typical, 30 worst case | 60 fps typical, 40 worst case |
| Simulation tick, average | 4 ms | 8 ms |
| Memory | 250 MB | 1 GB |
| Download | 20 MB compressed | 500 MB |
| Save file | 1 MB compressed | 2 MB compressed |

At 10x speed, 60 ticks at 8 ms uses 480 ms of each second, so desktop builds need the background thread. If a device falls behind, game speed drops; the simulation never skips ticks.

Simulating individuals instead of parties raises the number of moving agents from about 1,800 to 4,000 on the largest ship. This is the biggest performance cost in the design. If milestone 0 shows it is too much, the order of retreat is: C++ for the hot loops, then party members splitting up less often, then a smaller mega-ship. Unique identities are kept in every case.

The iPhone memory limit matters most: one developer reported Safari reloading a Godot page above roughly 300 MB. The engine alone takes a large share of the 20 MB download, so the page needs a proper loading screen.

### 4.8 Saves

- A save is a versioned snapshot with a checksum. Every format change ships with a migration and a stored sample save that CI loads forever.
- Autosave runs on port arrival, on backgrounding, and every 2 minutes, across three rotating slots plus manual saves.
- Desktop saves are files, synced with Steam Cloud on Steam.
- Web saves use Godot's browser storage (IndexedDB). **Safari can delete a site's stored data after seven days of use without visiting that site.** Installing to the Home Screen avoids that cap, so the game will ask for persistent storage, explain installation, and offer file export and import.
- Home Screen apps may not share storage with Safari. Milestone 0 checks this; if they don't, the game suggests installing early and uses export to move saves.
- Zen saves exported from the web edition can be opened in the full game.

### 4.9 Platform interface and editions

One `Platform` interface covers storage, achievements, leaderboards, cloud saves, haptics, sharing, window control and app lifecycle. Each feature reports whether it is available, so game code never checks which platform it is on.

| Edition | Contents | Where |
|---|---|---|
| **Free web** | Arcade, and zen with one ship of up to 500 passengers | Desktop browsers and iPhone Safari |
| **Full** | Everything | Steam on Linux, Windows and macOS; later iOS and Android |

Editions are export settings. Paid content is left out of the web build, not merely locked. iPhone players get the full game when the App Store version ships.

### 4.10 Online services and privacy

Version 1.0 needs only static hosting. Arcade shows local scores and a shareable daily result, and Steam builds use Steam leaderboards. Global web leaderboards are optional later; because runs are deterministic, a server could verify a score by replaying its commands. Any analytics or crash reporting is opt-in.

### 4.11 Testing

| Layer | Method |
|---|---|
| Rules | Unit tests, and property tests (no lost guests, money always balances, no invalid layouts), run headless on Linux |
| Determinism | Recorded games replayed on Linux, Windows, macOS and web builds |
| Balance | `simcli` runs hundreds of seeds and reports profit, ratings and bankruptcy |
| Performance | Benchmarks in CI, plus a manual check on an iPhone and the development laptop at each milestone; Steam Deck in milestone 9 |
| UI | Scripted flows at phone and desktop sizes; screenshots of key views; web build smoke test in Chromium and WebKit |
| Fun | Playtest questions at each milestone gate in the plan |

### 4.12 Art pipeline

All graphics are made by Claude in Blender through the Blender MCP server: rooms, hulls, guests, crew, port and map art, effects, icons and store images. Fonts, plain panels and simple particle motion come from Godot.

**A trial on 2026-12-27** built a simple cabin from a script in Blender 5.2.3 and rendered it at 768 × 336 in 21 seconds on the development machine's CPU. The look suits the game. It also showed why review is needed: the chair floated above the floor.

**How an asset is made**

1. **Explore:** Claude models and adjusts in a live Blender session through MCP, checking its own renders.
2. **Record:** the final version is saved as a Python script in `art/`, using shared parts and materials. The script is the source of truth, so any asset can be rebuilt or restyled without the live session.
3. **Render:** headless Blender renders every changed asset with fixed camera, lights and scale.
4. **Check:** automatic checks cover size, transparency, floor alignment, tiling edges, palette and memory cost.
5. **Review:** each art PR includes a contact sheet at actual game sizes. You approve the look.

**Standards**

- One camera (flat, side-on), one light setup and one palette for all in-game art.
- Rooms are built from about 60 shared parts, such as beds, tables and railings. Quality tiers swap parts and materials.
- Each room has a base image and a separate glow image, so day, night and power cuts are lighting changes in Godot rather than new renders.
- **People are simple pawns:** a rounded body, a large head, hair and a hat or accessory, with dot eyes and no arms, legs or detailed face. The design is our own and does not copy RimWorld's art.
  - Two views only, front and side; the side view is mirrored for the other direction.
  - Movement is a slide with a small bob, done in Godot. There are no walk cycles or skeletons.
  - Activities use a pose offset, a prop or a small icon: lying in bed, a plate, a towel, "Zzz", a music note, a green face for seasickness.
  - Clothing colour and shape show the segment or crew role. Hair, skin tone, build and accessories make individuals recognisable.
  - The person card shows the same pawn, larger. There is no separate portrait art.
- Pawn parts are rendered once in Blender as separate layers, then combined and tinted in Godot. About 60 parts give thousands of combinations.
- Damage, fire, water and dirt are overlays shared by all rooms.
- Tone-specific art is separate, so the Light setting never loads Dark images.
- Coastlines come from public-domain Natural Earth data.
- Rendered images are committed with Git LFS. CI does not need Blender; it checks that each image matches its script's recorded hash.

**Limits to plan for**

- Pawns must be easy to tell apart at small sizes and still look right beside the detailed rooms. Milestone 0 tests both.
- Full re-renders run on the development machine. At the trial's speed, 200 room images take a little over an hour one at a time.
- Steam asks developers to disclose AI-generated content that players see, so the store page should declare this art. Some players avoid such games.
- Copyright protection for AI-made art is limited or unsettled in some countries. Take legal advice before launch if exclusive ownership matters.

## 5. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| The core loop isn't fun | Fatal | Playable slice by milestone 3 with an explicit stop-or-continue gate |
| Scope is large | High | Arcade and zen form a releasable game at milestone 6, before fleet work |
| Four zoom levels feel like four shallow games | High | Ship level is the heart; other levels must feed decisions back to it |
| Cutaway building is awkward on a phone | High | Touch prototype in milestone 0, before the real builder |
| Summary and detailed ships disagree | High | Shared ledger, agreement test, late introduction |
| Godot web build is unstable or slow on iPhone | High | Real-device trial in milestone 0; small ships only; fall back to Defold, or drop iPhone web and bring the iOS app forward |
| GDScript is too slow for 4,000 individuals | High | Benchmark in milestone 0; sleeping guests; background thread; C++ module if needed; stated retreat order |
| People feel generic or their stories random | High | Thoughts only from real events; traits must be visible in behaviour; tested at the milestone 2 gate |
| Rating-based fares cause runaway wins or death spirals | High | Gradual ratings, expectation rises with fare, automated balance runs |
| Steam Deck problems surface late, because testing waits for milestone 9 | Medium | Laptop stand-in at the Deck's resolution; text and gamepad designed for a small screen from the start; launch without claiming Deck support if needed |
| Steam overlay fails on desktop Linux | Medium | Milestone 0 trial; the game works without the overlay |
| iPhone memory limits | Medium | Budget from day one; on-device checks |
| Scripted Blender art looks generic or inconsistent | High | Style trial in milestone 0; shared parts, camera and lights; your approval on every art PR |
| Simple pawns look alike or clash with the rooms | Medium | Strong hair, colour and accessory differences; tested side by side in milestone 0 |
| AI-art disclosure puts off some buyers | Medium | Be open about it; invest in a distinctive style |
| Dark content raises age ratings or clashes with the cosy modes | Medium | Tone settings, firm limits, disasters off by default in zen, rate for the darkest setting |
| Art volume | Medium | Art lands with each milestone; a content cap for 1.0 |

**1.0 content cap:** 4 hulls, 35 rooms, 7 segments, 24 traits, 9 disasters and incidents, 3 regions with about 30 ports, 20 arcade modifiers.

## 6. Decisions

**Confirmed 2026-12-27**

| Question | Decision |
|---|---|
| Steam app technology | Native, no Electron, with Linux included |
| View | Side-on 2D cutaway |
| Sales model | Free web edition with arcade and one-ship zen; paid full game on Steam |
| Graphics | Made by Claude in Blender through MCP |
| Ports | Real ports, invented cruise lines |
| Disasters | Dark disasters included, with player settings and the limits in section 2.11 |
| People | Unique individuals who can be followed and who write the reviews; drawn as simple pawns |
| Ticket prices | Ship rating sets the going rate |

**Open**

| Question | Status |
|---|---|
| Where do music and sound come from? | To be decided by the end of milestone 5. Nothing before PR 6.6 depends on it |

## 7. Sources for platform claims

- Godot web export (C#, renderer, threads, Safari): [official docs](https://docs.godotengine.org/en/latest/tutorials/export/exporting_for_web.html), [4.3 progress report](https://godotengine.org/article/progress-report-web-export-in-4-3/)
- Godot on iPhone, user reports: [context loss and crashes](https://forum.godotengine.org/t/webgl-context-loss-and-app-crash-in-godot-4-3-exported-web-on-ios-browsers/81024), [random crashes](https://forum.godotengine.org/t/game-crashes-randomly-on-ios-devices-html-export/114043)
- Extensions on the web: [godot-rust book](https://godot-rust.github.io/book/toolchain/export-web.html), [forum thread](https://forum.godotengine.org/t/what-is-the-status-of-web-export-if-my-game-uses-c-from-gdextension/125375)
- Godot version: [Wikipedia](https://en.wikipedia.org/wiki/Godot_(game_engine))
- Steam add-on: [GodotSteam](https://github.com/GodotSteam/GodotSteam), [asset library entry](https://www.godotengine.org/asset-library/asset/2445)
- Defold: [web manual](https://www.defold.com/manuals/html5/), [size comparison, 2023](https://defold.com/presentations/w3c_june_2023.pdf)
- Steam overlay and system web views: [WebView2 discussion 4019](https://github.com/MicrosoftEdge/WebView2Feedback/discussions/4019)
- Steam AI disclosure: [PC Gamer on the 2026 rewrite](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/), [Steamworks content survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)
- App Store age ratings: [Apple reference](https://developer.apple.com/help/app-store-connect/reference/age-ratings)
- Safari storage: [WebKit storage policy](https://webkit.org/?p=14403), [web.dev](https://web.dev/articles/storage-for-the-web)

Apart from the Blender trial, these came from search summaries and include user reports, not our own testing. Port facts still need sourcing when port data is written. Milestone 0 verifies the ones the design depends on.
