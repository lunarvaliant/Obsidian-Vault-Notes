# Loading Optimization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. (The user's way: inline, superpowers:executing-plans, no subagents.)

**Goal:** a joining player's device gets their own plot, the tutorial and the HUD first; everything else after, with less to download and draw.

**Architecture:** Part 1 removes what nobody needs (the off Fort island + Fort models, textures on hidden faces) and makes the splash wait for the player's own plot + HUD pictures. Part 2 turns on Roblox streaming with the own plot persistent for its owner and plots / the hub tree atomic, then fixes every place that assumed the whole map exists at load.

**Tech Stack:** Roblox Luau via the Studio MCP (studio `3a58c1b3-ee4a-4c3b-b4dd-b14af09b4fc4`): `ServerScriptService.GameServer`, `StarterPlayer.StarterPlayerScripts.Client`, `ReplicatedFirst.Splash`, `workspace` settings, `ServerStorage.OldMap`.

**Spec:** [[Game Design/Design - Loading optimization (2026-11-26)]]

## Global Constraints
- Never: anything missing or broken for a player because it hasn't arrived; the game looking different; your own plot popping in piece by piece.
- Fort content is moved, never deleted (`ServerStorage.OldMap`), only while `C.REBIRTH_ERA` is off.
- Streaming (my calls in the spec): StreamingMinRadius ~160, StreamingTargetRadius ~700, StreamOutBehavior Opportunistic.
- Backups before edits; `loadstring` before every write; Client new code in functions (200-register limit); test on noSave / test stores; document in the vault right away.

## Review Focus
1. Slow network, brand-new player: the tutorial's first target (the banana Pile) and every pad exist before the guide points at them; the splash never hangs past its cap.
2. Travel / Jungle Search / respawn to a far, not-yet-loaded spot: the player lands on the ground, never in the sea or the void.
3. Another player's plot streams in or out while you play: roaming monkeys, decor styling, island growth, tree sway and the NEW!/name tags handle parts appearing and disappearing with no errors.
4. A far player expands: their island's new pieces and bigger fence are right when you walk over later (and rise if you're near).
5. A slow phone drops far parts: the hub tree, leaderboards, Galaxy Machine and Group Chest still work when you walk back.

---

### Task 1: Baseline numbers
- [ ] Join as a new player (noSave) and record: parts in the client's workspace + ReplicatedStorage at join, textures, and seconds from join to "HUD on + own plot pads present", once normal and once with Studio's slow network (`settings().Network.IncomingReplicationLag` ~0.3 s). Write them to the ledger `RobloxTools/mm/loading/progress.md`.

### Task 2: Quick cuts
**Files:** Edit (move instances), GameServer (Fort block `local FL = workspace:WaitForChild("FortLand")`), Client (FORT block), `ReplicatedFirst.Splash`.
- [ ] Move `workspace.FortLand` and `ReplicatedStorage.Assets.FortSets` to `ServerStorage.OldMap` while `C.REBIRTH_ERA` is false; the server and client Fort code returns early when they are missing (no infinite yield warnings).
- [ ] Remove Textures nobody sees, in all 6 plots + `Map`: `Face = Bottom` always; the 4 side faces on parts thinner than 1 stud. Keep a count; before/after screenshot of a plot from the same camera (must look identical).
- [ ] Splash: before fading, wait (max 8 s more) until the own plot has its Pads + Pile and `ContentProvider:PreloadAsync` finished the HUD icon sheet + Shop / menu images.
- [ ] Check: Task 1 numbers again; full tutorial run; console clean (no FortLand warnings).

### Task 3: Streaming
**Files:** workspace settings, GameServer (plot claim / leave, `toPlot` S1484, Travel S2477-2491, Jungle S2752/S2794, Fort S3288), Client (load loops C368, C1678, C1684, C3212 swayTree, C5435 / C5456 island hooks, C6007, C6534 decor, C8280 flowers, C9479).
**Interfaces:** consumes Task 2's moved Fort; produces `workspace.StreamingEnabled = true`.
- [ ] Settings on; each `Plots.PlotN` and `Map.Islands.Hub.GiantTree` `ModelStreamingMode = Atomic`; on plot claim `plot:AddPersistentPlayer(plr)`, on leave `RemovePersistentPlayer`.
- [ ] Server: `plr:RequestStreamAroundAsync(target)` before every character move listed above.
- [ ] Client: every load loop above also handles children added later (ChildAdded / DescendantAdded) and parts that disappear (nil checks); `myPlot()` waits for the own plot.
- [ ] Check: Review Focus 1-5 with the slow network on; full new-player run, rejoin, Travel to every place, Jungle Search, Expand cutscene, a second test player far away (Studio 2-player test) streaming in/out; PC + 640x480; console clean; Task 1 numbers again.

### Task 4: Docs + save
- [ ] Vault: Changelog, Code Map, Studio Gotchas, START HERE; before/after numbers picture to the user; save the place.
