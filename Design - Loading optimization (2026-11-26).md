# Design: load what matters first (2026-11-26)

**Status: APPROVED by the user 2026-11-26 ("Yes, build it").** Picture: `Reference Images/Optimization 2026-11-26/loading-design.png`. Options picture: `loading-options.png` (the user picked **A: quick cuts, then streaming**).

## Why
The user: "when someone is loading in, they completely ignore other players and other shit and they only focus on what they are gonna see. because due to us having almost no loading screen or title screen for new players and they go straight to the tutorial if their device is slow, it will def cause some harm."

## Today (measured 2026-11-26)
- `workspace.StreamingEnabled = false`: every player downloads the whole world before playing: ~3,100 parts in workspace (6 plots 1,800, Fort island 865, hub + islands + decor 434) + 1,644 parts in `ReplicatedStorage.Assets` (monkey models 737, bananas 310, Fort sets 215, decor sets 165 ...).
- The Fort is turned off, but `workspace.FortLand` (865 parts) and `Assets.FortSets` (215) are still sent to everyone.
- Every plot has 538 copies of the same stud Texture; 250 of them sit on the 50 slot tiles (5 faces each, the tiles are 0.6 studs thin).
- `ReplicatedFirst.Splash` covers the wait and fades when the HUD (new player) or the title (returning player) is up. Only 1 `PreloadAsync` in the Client.

## Goals
- A new player on a slow phone gets their own plot + the tutorial + the HUD first, and as early as possible.
- Other islands, other players' plots and the far map arrive after, while they already play.
- Less for every device to download, keep in memory and draw.

## Anti-goals
- Anything missing or broken for a player (a pad, a monkey, an island piece, a menu picture) because it "hasn't arrived yet".
- The game looking different (no visible texture or colour change).
- Your own plot popping in piece by piece in front of you.

## Approaches (the user picked A)
- **A: quick cuts first, then streaming (picked).** Safe wins now, then Roblox streaming with a code check.
- B: streaming right away. Biggest gain, but riskier without the cuts and checks first.
- C: quick cuts only. Safe, but slow phones still load the whole world first.

## Part 1: quick cuts (safe)
- Move `workspace.FortLand` and `Assets.FortSets` to `ServerStorage.OldMap` (kept, not deleted) while `C.REBIRTH_ERA` is off; the Fort code skips cleanly when they are missing (*my call*).
- Remove only the stud textures nobody can see: the side faces of thin tiles (slot tiles, pad bases) and bottom faces. Every texture you can see stays, so the look is identical (*my call*; before/after pictures).
- The splash also waits (at most ~8 s more) for the player's own plot and the HUD icon pictures to finish loading (`ContentProvider:PreloadAsync`), so nothing pops in during the first tutorial step (*my call*).

## Part 2: streaming (Roblox loads near things first)
- `StreamingEnabled` on. *My calls*: StreamingMinRadius ~160 (your whole island first), StreamingTargetRadius ~700 (on normal devices the whole map still arrives, so other islands stay visible across the sea), StreamOutBehavior Opportunistic (slow phones may drop far parts to save memory).
- Your own plot always stays loaded for you (Roblox "persistent for this player"); each plot and the hub tree arrive whole, never half built ("atomic").
- Code check: every place that expects the map / other plots / islands to exist from the start is changed to wait for them or handle them arriving later (roaming monkeys, island growth, plot decor, tree sway, leaderboards, Galaxy Machine, Group Chest). Before the server moves a player (Travel, Jungle Search, joining, the expand cutscene) it asks Roblox to load that spot first.

## Checks
- Parts and textures sent at join: before vs after.
- Join to playable time with Studio's slow-network setting, new player: before vs after.
- Full new-player run + rejoin + Travel + Jungle Search + Expand cutscene with streaming on: nothing missing, console clean; PC + 640x480.

## Left to the builder
Exact radii, which models are atomic / persistent, how long the splash may wait, the order of the code check.
