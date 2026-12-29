# Design: Monkey + Banana Refresh (2026-11-26)

**Status: APPROVED by the user 2026-11-26 ("Yes, write the plan").** Picture: `Reference Images/Monkey Refresh 2026-11-26/design.png`. Ideas picture: `brainstorm-ideas.png` (the user picked **all 12**: "All of them, i like these ideas, go ahead and add them").

## Why
The user, after playing: "it felt very stale, the monkeys throw bananas that are very tiny and not too colorful, and they also move kinda stiff." Wants "more diversity and fluidity to the monkeys and the banana throwing ... to overall make the process cooler."

## Today (checked 2026-11-26)
- All 49 monkey tiers share ONE body mesh (`Fur` 132666860011774) and all 26 gorilla tiers share ONE gorilla body (85136503350544). Parts per monkey: Fur (head + body + legs in one piece), Tan (face + belly), Dark, White, Blush, ArmL, ArmR, Tail (monkeys) + accessories. Only arms + tail move; the whole block slides and bobs when walking.
- All 75 bananas share one banana mesh (BananaBody + BananaEnds), recoloured per tier; B1 is 2.4 studs, B20 6 studs, tiers 25+ are small bunches. Flat SmoothPlastic, one colour.
- Animation is code (Client `anims` + `BulkMoveTo`, only within 110 studs). Throw styles: Client `TH` table (40+ signature throws; tiers 1-5 all `toss`). Server throw loop sets `Throw`, adds the banana 0.9 s later; `NextThrow` every ~4 s; `MAX_PILE` 60.

## Goals
- Bananas you notice from your normal camera: big, bright, shiny, a flight you can follow, a landing that feels good.
- Monkeys that move like living animals: head, legs, bounce, follow-through.
- No two monkeys feel the same: personalities, mixed throws, play.
- A few "wow" moments: banana rain, tap a monkey.

## Non-goals
- Income does not change: banana values, throw rate, pile size and pickup stay as they are. Banana rain and taps only move a throw in time, never add one.
- No new tiers or monkeys. At rest the monkeys look the same as today (the user loved the models).

## Anti-goals
- Phones dropping frames on a full island (40 monkeys, ~10 bananas a second).
- Monkeys coming apart: gaps at the neck or legs, hats floating off heads, auras / wings / halos / mutation effects out of place.
- A pile so cluttered or tall you can't see or reach the bananas.
- A sound on every throw or landing (dozens a second); no cheer sounds (user rule).
- Bare text banners for the moments (user rule).

## Approaches (the user handed the how: "go ahead"; my calls)
- **Movement: cut the 2 body models into blocky pieces** (head, body, 2 legs; the face parts go with the head) and move them with our code like the arms today. *Not picked:* bendy "bones" (skinned meshes): smoother bending, but heavier on phones with 40 monkeys, and the blocky style looks right as solid chunks (user's Animal Empire rule: rigid chunks per bone, no gaps).
- **Bananas: one new banana model** (bigger, a shine stripe, a dark edge, a texture for patterns), recoloured per tier as today. *Not picked:* Roblox's outline effect (Highlight): it only works on 31 things at once.
- **Order: three parts, each testable and publishable on its own**: 1 Bananas (ideas 1-4), 2 Movement (5-7), 3 Variety + moments (8-12). Bananas first: the fastest visible win. *Not picked:* one big drop (nothing to publish for a long time).

## Part 1: Bananas (ideas 1-4)
1. **Bigger, juicier:** Tier 1 about 1.75x today (2.4 -> ~4.2 studs); higher tiers still grow but the top stays near today's biggest so the pile stays walkable. Brighter, saturated tier colours; a light shine stripe and a dark edge on every banana.
2. **A flight you can see:** a higher arc, the banana spins end over end, stretches as it leaves the hand, a thin trail in its colour, a soft shadow where it will land. It still lands exactly when the server adds it (0.9 s after the throw).
3. **A landing that feels good:** squash, a small bounce and wobble, a little puff. The pile becomes a heap: bananas toward the middle rest on top of others (a mound, at most ~3 studs high). Pickup unchanged.
4. **Banana variety:** a pattern per group of tiers (plain, spots, stripes, swirl, sparkle, stars ...); higher tiers keep their bunches; cute faces on the top tiers and event bananas. Looks only.

## Part 2: Movement (ideas 5-7)
5. **Bouncy and springy:** squash before a hop or jump, stretch on the throw, squash on landing; arms, head and tail overshoot and settle (follow-through).
6. **Real head + legs:** the head turns to look at things (you walking up, the pile, a flying banana, a friend), nods while eating, tilts when curious; legs take real steps; sitting and napping fold the legs. All 49 monkey tiers and 26 gorilla tiers (gorillas knuckle-walk with real legs). Hats and accessories on the head move with it. Everywhere monkeys already move (your island, other islands, the Jungle, the title screen, cutscenes).
7. **Smoother walking:** speed up and slow down, lean into turns, skips, runs and small hops.

## Part 3: Variety + moments (ideas 8-12)
8. **A personality per monkey:** Lazy, Hyper, Show-off, Shy, Friendly. Changes how often it walks, naps, plays and emotes, and how it throws. Random but stays the same for that monkey (not saved, nothing shown on screen: you feel it).
9. **Many throws for everyone:** 6 basic throws (overhand, underhand lob, spin, two-hand, behind the back, kick-up) mixed for every monkey without a signature throw; personalities have favourites. Signature monkeys keep their own throw.
10. **Monkeys playing with bananas:** a throw sometimes becomes a pass (a nearby friend catches it and throws it into the pile, still landing on time); idle monkeys juggle; a monkey sometimes peels and bites a snack banana (looks only).
11. **Banana rain:** every few minutes while you're on your island, all your monkeys throw at the same moment and the bananas rain into the pile. No banner and no cheer: a soft whoosh. Their next throws just move to that moment (no extra bananas).
12. **Tap a monkey:** tap or click one of your monkeys: it does a trick and throws its next banana right now; the one after waits the normal time, so tapping never adds bananas. A short cooldown per monkey. Never blocks walking or the camera.

## Checkpoints with the user (pictures before anything goes in the game)
- The new banana look (render) before Part 1 goes in.
- The re-cut monkey + gorilla moving (pictures) before Part 2 goes in.

## Constraints
- Client main chunk is at Luau's 200-register limit: new code inside existing function blocks / tables (see Studio Gotchas).
- Animation stays code-driven (`BulkMoveTo`, within 110 studs); the Settings performance option (`Set_perf`) turns the extras down.
- Models: Blender MCP -> FBX -> `RobloxTools/upload_asset.py --group 864589949` -> insert (never read the API key). Backups in ServerStorage before edits; test on noSave stores; PC + 640x480; save, never publish; vault docs after every change.
- Shiny / galaxy / mutation looks, auras, wings, halos, nameplates and the Index pictures keep working with the new pieces.

## Left to the builder
Exact sizes, heights, timings, personality weights, which tiers get which pattern, how often banana rain comes (every 3-5 min), the tap cooldown, how pieces are named.
