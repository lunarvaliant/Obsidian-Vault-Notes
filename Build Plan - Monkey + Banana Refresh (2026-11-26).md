# Monkey + Banana Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. (The user's way: inline, superpowers:executing-plans, no subagents.)

**Goal:** big, bright bananas with a flight and landing you can see; monkeys with a real head and legs that move springy and smooth; personalities, mixed throws, banana play, banana rain and tap-a-monkey. Income unchanged.

**Architecture:** Part 1 replaces the one shared banana mesh with a textured banana + outline shell (2 parts, as today) and reworks the client flight + a server mound pile. Part 2 re-cuts the 2 shared bodies into pieces; `Fur` stays as an invisible proxy at today's size (every effect placed from `Fur` keeps working) and one shared posing helper moves the pieces. Part 3 adds client personalities / throws / play, and a server "pull a throw earlier" helper used by banana rain and taps.

**Tech Stack:** Studio MCP (studio `3a58c1b3-ee4a-4c3b-b4dd-b14af09b4fc4`): `StarterPlayer.StarterPlayerScripts.Client`, `ServerScriptService.GameServer`, `ReplicatedStorage.Shared.Config`, `ReplicatedStorage.Assets.Tiers` / `.Bananas`. Blender MCP (meshes, renders) -> FBX -> `RobloxTools/upload_asset.py --group 864589949`; textures -> Decal -> image id. Scripts + renders in `RobloxTools/mm/refresh/`; ledger `RobloxTools/mm/refresh/progress.md`.

**Spec:** [[Game Design/Design - Monkey + Banana Refresh (2026-11-26)]]

## Global Constraints
- Income does not change: banana values, throw rate, pile size (`MAX_PILE` 60) and pickup stay as they are. Banana rain and taps only move a throw in time, never add one.
- At rest the monkeys look the same as today; shiny / galaxy / mutation looks, auras, wings, halos, nameplates, Index pictures keep working.
- No sound on every throw or landing; no cheer sounds; no bare text banners.
- Client main chunk is at the 200-register limit: new code goes inside existing function blocks or on the existing `TH` table (never a new top-level local or closure). GameServer: helpers on existing tables (`FUN`, `ISL`, `EV`, `ACTIONS`).
- Animation stays code (`BulkMoveTo`, within 110 studs); no per-frame `Size` changes on monkeys; `Set_perf` low turns the extras down.
- Backups in ServerStorage (`Backup_2026_11_26_refresh`) before edits; `loadstring` before every write; test on noSave / test stores; PC + 640x480; save, never publish; never read the API key; vault docs after every change.
- User checkpoints: the new banana picture before Part 1 goes in; the re-cut monkey + gorilla moving before Part 2 goes in.

## Review Focus
1. A full island (40 monkeys: monkeys + gorillas, shinies, mutations, Divine wings) near the camera: frame time within budget, nothing flickers. -> Task 5 / Task 9 checks.
2. All 75 tiers x variants at extreme poses (head turned, mid-flip, napping, on a palm): no gaps, no floating hats / halos / wings. -> Task 4 + Task 5 checks.
3. A full pile (60) on the mound: no banana through the fence or outside the sand, pickup from every side, Auto Collect still works. -> Task 3 check.
4. Turbo boost + weather speed + banana rain + taps together: every flight still lands when the server adds the banana; never a doubled or lost banana. -> Task 9 check.
5. Merging / selling a monkey mid-throw, mid-pass or mid-juggle: props and flights clean up, nothing stuck in the air. -> Task 8 check.

---

### Task 1: Baselines + backups
- [ ] Backups: `ServerStorage.Backup_2026_11_26_refresh` (Client, GameServer, Config, Assets.Tiers, Assets.Bananas).
- [ ] Studio-only hooks: player attribute `QA_AnimMs` (average ms of the Client anim RenderStepped over the last 60 frames) and plot attribute `QA_Throws` (server count of bananas added).
- [ ] Record in the ledger: `QA_AnimMs` with 40 monkeys near the camera; throws per minute with 10 monkeys over 3 min; "at rest" screenshots of T1, T6, T13, T21, T25 (gorilla), T44, T64, T75 + a shiny, a galaxy and a Divine from one fixed camera (`RobloxTools/mm/refresh/before/`).

### Task 2: The new banana (ideas 1, 4)
**Produces:** `Assets.Bananas.B1..B75` = Model {`Banana` (MeshPart, TextureID = the tier's pattern texture, Color = tier colour), `Edge` (MeshPart, inverted-hull outline shell, dark tier colour)}; tiers that are bunches today stay bunches (each banana = Banana + Edge). Config `C.BANANA_LOOK[tier] = {pattern = "plain"|"spots"|"stripes"|"swirl"|"sparkle"|"stars", face = bool}`.
- [ ] Blender: one banana mesh with UVs + an outline shell; textures 512x512 with transparent body (the part Color shows through), opaque brown ends and a light shine stripe; 6 pattern versions + face versions. Lengths: T1 4.2 studs, +0.12 per tier, single bananas capped at 6.5; bunches keep a footprint <= 6.5.
- [ ] Render T1, T6, T13, T21, T30 (bunch), T64 (face) next to today's -> **send the picture to the user and wait for a yes** (change it until they say yes).
- [ ] Upload, rebuild B1-B75 (B70-B75 event bananas keep their shapes, get an `Edge` + a face part); brighter, saturated tier colours.
- [ ] Check: every B<n> has `Banana` + `Edge`, <= today's part count +0 per banana; server + client code that reads banana parts (pile float spin, pickup, Golden Banana) still works; console clean.

### Task 3: Flight + landing + mound pile (ideas 2, 3)
**Files:** Client flights loop (`-- flying bananas`, `TH.land`, release block `st.released`), GameServer `pileTarget(plot)`.
- [ ] Server `pileTarget(plot)`: same random spot, plus mound height `h = 2.8 * (1 - d^2)` (`d` = 0 at the centre, 1 at the edge); random tilt up to 25 degrees.
- [ ] Client flight: arc x1.5, end-over-end spin, one Trail in the banana's colour, a shadow disc at the target (fades in), `ScaleTo` stretch at release (1.25 long) and squash at landing (0.75), then a small bounce + wobble and a puff. Landing time unchanged (`0.9 - rel`).
- [ ] Check: flight end vs server banana position (< 0.5 studs, same moment within 0.05 s); full pile (60): all inside the sand, none above 3 studs, pickup from all 4 sides + Auto Collect; `QA_AnimMs` <= 1.2x baseline; before/after picture to the user.

### Task 4: Re-cut bodies (idea 6, models)
**Produces:** in every `Assets.Tiers.T<n>`: `Fur` = invisible proxy (same CFrame / Size as today, Transparency 1, CastShadow false); visible `FurHead`, `FurBody`, `FurLegL`, `FurLegR` (Color / Material copied from today's Fur); `Tan` -> `TanFace` + `TanBelly`; attribute `FollowPart = "Head"` on TanFace, Dark, White, Blush and on every accessory whose centre is above the neck line (`"Body"` otherwise); neck / hip pivots = attributes `NeckY`, `HipY` on the model (model space).
- [ ] Blender: split the monkey body (132666860011774) and the gorilla body (85136503350544) at the neck and hips; pieces fit back together with no gap at rest; render both, pieces lifted apart + put together, and a few poses -> **send to the user and wait for a yes**.
- [ ] Upload; rebuild script for all 75 templates (one run, logged in the ledger).
- [ ] GameServer `shinyLook` / `galaxyLook` / `mutLook`: paint parts whose name starts with `Fur` (except the proxy), `ArmL`, `ArmR`, `Tail`.
- [ ] Check: all 75 have the 4 pieces + proxy; at-rest screenshots match Task 1 (same camera); shiny / galaxy / every mutation looks right; Index + shop renders unchanged.

### Task 5: Head + legs moving (idea 6)
**Interfaces:** `register(m, kind)` also sets `st.head`, `st.legL`, `st.legR`, `st.followH` (set of FollowPart = "Head" parts). New `TH.body(st, root, a) -> {CFrame}` (a = {armR, armL, armRz, armLz, tail, headYaw, headPitch, headRoll, legL, legR}) replaces the per-part posing in the plot loop, the Jungle wild loop and the Fort walker loop.
- [ ] `roamPose` returns the head and leg angles: legs step with `r.cycle`, fold when sitting / napping; gorillas knuckle-walk with legs; head looks at (in order) you within 10 studs, its throw target, a flying banana near it, a friend, else idle glances; nods during "eat".
- [ ] Check: extreme poses for all 75 tiers (head yaw 60 degrees, mid-flip, nap, palm hug): seam gap at neck / hips < 0.05 studs; head accessories keep their offset to `FurHead`; the title screen, island cutscenes, Jungle wild monkeys and Fort walkers show the head + legs moving; `QA_AnimMs` <= 1.5x baseline with 40 monkeys; console clean.

### Task 6: Springy + smoother walking (ideas 5, 7)
- [ ] Springs (critically damped, per monkey state) on arms, head and tail so they overshoot and settle; squash before hops / jumps and on landing done with the pose (body dips, legs bend out, head sinks), never `Size`.
- [ ] Walking: speed eases in and out, lean into turns, random skips, short runs and small hops on to / off the slot tiles.
- [ ] Check: side-by-side clip frames (pictures) of walk / hop / throw before vs after to the user; `QA_AnimMs` <= 1.5x baseline.

### Task 7: Personalities + many throws (ideas 8, 9)
**Interfaces:** `TH.persona(m) -> "lazy"|"hyper"|"show"|"shy"|"friendly"` (stable hash of the plot OwnerId, slot index, tier); `TH.style(tier, persona)`.
- [ ] Persona weights in the roam `decide()` (walk / nap / sit / social / climb) and walk speed; shy monkeys prefer palms, friendly ones tag and high-five more, hyper ones get zoomies.
- [ ] New keyframe throws in `TH.P` / `TH.S`: `lob`, `behind`, `kickup`; tiers without a signature throw mix `fastball`, `lob`, `spin`, `hurl` (two-hand), `behind`, `kickup` + their tier-band style, weighted by persona. Signature monkeys unchanged.
- [ ] Check: 10 monkeys of tiers 1-5 over 2 min show >= 5 different throws; same monkey keeps its persona after a rejoin; console clean.

### Task 8: Playing with bananas (idea 10)
- [ ] Pass: 15% of throws when an idle friend is within 12 studs and not further from the pile: the banana flies to the friend's hands (first 45% of the flight), the friend relays it into the pile; total flight time unchanged.
- [ ] Emote `juggle` (3 small bananas over the hands, idle / sitting); the `eat` emote shows a peel + a bite.
- [ ] Check: merge / sell a monkey mid-pass, mid-juggle, mid-throw: no banana or prop left behind (count workspace FX children before / after); passes still land on time.

### Task 9: Banana rain + tap a monkey (ideas 11, 12)
**Interfaces:** GameServer `FUN.pullThrow(m, at)` (sets `NextThrow = at`, attribute `After` = the normal next throw after the old one; the throw loop uses `After` when set, then clears it); Config `C.RAIN = {min = 180, max = 300}`, `C.TAP_COOLDOWN = 10`; remote `MonkeyTap(slotName)`; plot attribute `RainT`; monkey attribute `Trick`.
- [ ] Rain: every 180-300 s while the owner is on their island, `pullThrow` every monkey to the same moment; clients see `RainT` and play a soft whoosh (no banner, no cheer).
- [ ] Tap: TouchTap / mouse click (not a drag, not on UI) raycast on your own monkeys -> `MonkeyTap`; server checks owner, monkey exists, cooldown; sets `Trick` and `pullThrow(m, now)`; client plays a trick (show-off flip) + throw. One-time coach tip "Tap a monkey!" after the tutorial (designed card, as the other tips).
- [ ] Check (`QA_Throws`): 10 monkeys, 5 min, constant tapping + 2 rains vs the Task 1 baseline: within 5%; turbo + weather on: flights land on time, no doubled / lost banana; tapping another player's monkey is rejected; console clean.

### Task 10: Full check, docs, save
- [ ] New player (noSave): tutorial 1-7, merge, expand cutscene, Jungle Search, Travel, rejoin; PC + 640x480; `QA_AnimMs` and throws / min vs Task 1; Settings performance `Set_perf` low turns trails, puffs, springs and juggling off; console clean.
- [ ] Vault: Changelog, Code Map (Fur proxy + pieces, `TH.body`, `TH.persona`, `FUN.pullThrow`, `MonkeyTap`, `C.RAIN`, banana textures), Studio Gotchas, START HERE; results picture to the user; save the place.
