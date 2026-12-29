# Island Upgrades (no rebirths) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. (The user chose inline execution: superpowers:executing-plans, no subagents.)

**Goal:** replace rebirths with ~10 paid island levels that unlock monkey tiers and slots and grow the island, with small numbers and two cutscenes.

**Architecture:** Config holds the level table and the new money curve (from a simulator). The server owns the island level (save field, cap on merges and buy tier, slots, the "moment", the paid Expand, the world growth pieces). The client draws the Expand button and panel, both cutscenes, the Index locks, and hides the turned-off rebirth features.

**Tech Stack:** Roblox Luau via the Studio MCP (studio `3a58c1b3-ee4a-4c3b-b4dd-b14af09b4fc4`, place 102172028942276): `ServerScriptService.GameServer`, `StarterPlayer.StarterPlayerScripts.Client`, `ReplicatedStorage.Shared.Config`; Python 3 for the simulator (`RobloxTools/mm/island/island_sim.py`, built from `RobloxTools/econ_sim.py`).

**Spec:** [[Game Design/Spec - Island Upgrades, no rebirths (2026-11-26)]]

## Global Constraints
- No resets, ever. Money grows only from better monkeys (no rebirth multiplier; every `r` / `REBIRTH_PRICE_MULT` term = 1).
- Small numbers: about x1.4 per tier; millions and billions most of the game, trillions only at the end; nothing past T in normal play.
- About 10 island levels; start = Level 1 (top tier ~6, ~15 slots), end = Level 10 (tier 64, 40 slots); +10 Plot Slots pass adds 10 on top.
- Merges never go above the island's top tier; the purple pad stops one tier below it.
- First expand about 8 minutes in (the user, 2026-11-26: "to ensure this feature is seen by majority of players"); whole game about as long as today (econ_sim journey: T64 ~122 h perfect player).
- Off (not deleted): Rebirth button / panel / remote, Rebirth Shop + tokens, Buy Max, trading, the Fort, rebirth titles, Keep-Monkeys Rebirth + Rebirth Pack (off sale), first-rebirth Shiny gift. One switch `C.REBIRTH_ERA = false`.
- Fresh start: new save key `MonkeyTycoon_v3`; nothing old is read.
- UI: mobile first, the overlap law (`RobloxTools/mm/ui_overlap_check.lua` = 0 at PC and 640x480), no middle dot, before/after pictures; island looks shown to the user before shipping.
- Studio: only this place; backup before edits; `loadstring` after every edit; test on noSave saves; document every change in the vault right away.

## Review Focus
1. Monkeys above the cap (jungle catch, steal, rewards, Starter Pack) -> they stay, merges never push higher, nothing errors.
2. Plot full of top-tier monkeys + a Buy pad -> no charge, nothing lost, "Plot full! Expand your island for more space", the button lights.
3. Expand twice fast / with exactly the price -> one level, money never negative.
4. Rejoin (or leave mid-cutscene) -> level, slots and island pieces rebuilt from the save; other players see your island's size.
5. +10 slots pass at Level 1 -> 25 usable slots; hidden slot tiles never hold monkeys.

---

### Task 1: The numbers (simulator)
**Files:** Create `RobloxTools/mm/island/island_sim.py` (perfect player, from econ_sim.py: no rebirths, levels with cap + slots, merge cap, purple pad to cap-1, Expand price per level).
**Produces:** a printed Config block: `C.ISLAND.LEVELS = {{cap, slots, price}, ...}` (10 rows), value growth `G`, unit price growth, `processRate` / `speedCost` growth, `tierUpgradeNeed` if changed.
- [ ] Write the asserts first (RED with today's x4 curve): first expand at 7-9 min; total to Level 10 + T64 within +-15 % of today's T64 time; max money < 1e13 until Level 9; a merge of the buy tier or one above never lowers income by more than 6 %.
- [ ] Tune (G ~1.4, prices, tank) until GREEN; print the block.

### Task 2: Config + save + server core
**Files:** Config (`C.value`, `unit`, `buyCost`, `processRate`, `speedCost`, cash packs / rewards that use `r`, new `C.ISLAND`, `C.REBIRTH_ERA`), GameServer (`newData`, `load` key, `cap()`, `applySlots`, `C.promote` / merge / `mutMerge` / `fit`, UpgradeTier pad, Buy pad message, rewards that add tiers, sync, Owner panel, analytics).
**Interfaces (produces):** `C.islandCap(level) -> tier`, `C.islandSlots(level) -> n`, `C.islandPrice(level) -> cash for level -> level+1`; save `d.island = {lv = 1, ready = false}`; attributes `IslandLevel`, `IslandReady`; Notify kinds `"space"` (moment, once per level) and `"island"` (after a paid level, arg = new level); remote `Expand() -> ok, msg`; Studio hook `ServerStorage.DevIsland(plr, cmd, a)`: `"level", n` | `"ready"` | `"state"`.
- [ ] RED in Play: `DevIsland` missing; at Level 1 a merge can make tier 7+; the purple pad goes past tier 5.
- [ ] Implement: merges and promote stop at `islandCap(lv)`; purple pad max = cap - 1; `cap(d)` = `islandSlots(lv)` (+10 pass); slot tiles 1..cap shown; the moment = first time you own a cap-tier monkey -> `ready = true`, Notify "space"; `Expand` checks ready + money (no yield between check and spend), level +1, ready = false, applySlots, Notify "island"; Buy pad "Plot full! Expand your island for more space"; tier rewards clamp to the cap; max level -> no moment.
- [ ] Off with `C.REBIRTH_ERA = false`: Rebirth remote refuses, Rebirth Shop / tokens, Buy Max, trading, Fort unlock, rebirth titles, KeepRebirth / RebirthPack grants refused + off sale; onboarding step 8 "First island upgrade"; funnel "Rebirths" -> "Island level"; leaderboard LB_Rebirths -> island level; TIPS newer check uses island level; Owner panel's rebirths / tokens actions -> "set island level".
- [ ] GREEN: the 5 Review Focus cases + caps + moment once + Expand once at exact price; console clean.

### Task 3: The island grows (world)
**Files:** Config `C.ISLAND.PIECES[level] = {{kind, offset, size}, ...}` (island-local), GameServer (build / clear growth pieces on plot claim, join and level up; tween them up out of the water when `animate`).
**Interfaces:** `growIsland(plr, animate: boolean)`; pieces live in `Map.Islands.Island_PlotN.Growth`.
- [ ] Pieces per level from the island's own Beach / Grass parts (same materials), new palms / props cloned from the map's decor; bigger edges first, props later; never past ~90 studs (neighbours).
- [ ] Check: Level 1..10 screenshots from above, no piece touching a neighbour island or the hub bridge; send the picture to the user (gate: their OK before Task 5's ship test).

### Task 4: Client: Expand button + panel + both cutscenes + Index locks
**Files:** Client (`rebF` / RebirthButton -> Expand, `rebirthReminder`, coach TIPS "rebirth", Index (`refreshIndex`), title NEWS, rshop / trade / fort UI hidden when `C.REBIRTH_ERA` is false).
**Interfaces:** consumes Task 2's attributes, Notify kinds and `Expand`.
- [ ] Expand button in the right column (Rebirth's place): before ready "Get a <cap monkey> to expand!"; ready = lit, price + progress bar; max = "MAX". Panel: level now -> next, the new monkeys (models on rays), "+N slots", price, big button.
- [ ] Cutscene 1 on Notify "space": camera to the monkeys, speech bubbles "We need more space!" / "It's so crowded!", then the GUIDE spotlight on the Expand button + card "Expand your island!". Never during the tutorial / a menu / another cutscene (queue it).
- [ ] Cutscene 2 on Notify "island": letterbox, camera rises over the island while Task 3's pieces rise, slots pop in, cheer, card "ISLAND LEVEL N!" with the new monkeys; the first one also plays the old first-rebirth confetti party.
- [ ] Index: tiers above the cap show a lock "Island level N". NEWS line "Island upgrades! No more rebirths: grow your island".
- [ ] Check: overlap check 0 at PC + 640x480, before/after pictures, console clean.

### Task 5: Full playtest + docs
- [ ] Brand-new player (DevNewPlayer, fresh save key): tutorial -> first moment + expand at about 8 min -> Level 2 cutscene; DevIsland to Level 5 and 10; plot-full message; pass owner slots; rejoin keeps everything.
- [ ] Vault: Changelog, Code Map, START HERE (status + TODO: re-add the turned-off features later), Studio Gotchas if any; remind the user to publish when ready (fresh place). Save the place.
