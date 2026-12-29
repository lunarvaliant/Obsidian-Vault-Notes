# MERGE Button Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. (The user's way: inline, superpowers:executing-plans, no subagents.)

**Goal:** replace the plot's Merge pad with a yellow MERGE button above the bananas counter, and take the snowflake counter off the screen.

**Architecture:** the server gets a `MergeNow` remote that runs the pad's existing merge code (`padAction(plr, "Merge")`); the pads leave the plots (kept in ServerStorage). The client draws the button in its own block, lights it when a merge is possible, and the tutorial step 5 and the merge tip point at it.

**Tech Stack:** Roblox Luau via the Studio MCP (studio `3a58c1b3-ee4a-4c3b-b4dd-b14af09b4fc4`): `ServerScriptService.GameServer`, `StarterPlayer.StarterPlayerScripts.Client`, `workspace.Plots.PlotN.Pads`.

**Spec:** [[Game Design/Design - Merge button on screen (2026-11-26)]]

## Global Constraints
- Yellow studded button, the game's `auto_merge` icon on the left, "MERGE" in the game font (Montserrat Black, white, dark outline); red "!" top-right when you can merge; grey (no "!") when you can't.
- Sits where the snowflake counter was: centred over the bananas, just above the counter row, every screen size.
- A tap = exactly what the pad did (tier cap, leftovers, mutations kept, quests / tips / funnel count it).
- Snowflakes: no HUD counter; the balance only in the Shop. The "+1 Snowflakes" pop stays.
- Auto Merge unchanged. Mobile first, overlap law (0 at PC and 640x480), no middle dot, before/after pictures.
- Client main chunk is at Luau's 200-register limit: new code in `task.spawn(function() ... end)`, never capture old crowded locals; `loadstring` before every write; backup first.

## Review Focus
1. Fast double / triple taps -> one merge per tap, never a skipped or doubled merge, no error spam.
2. Tutorial before step 5 -> no button on screen; the server still refuses merges the tutorial hasn't reached.
3. Monkeys already at the island's top tier (3 or more) -> button grey (they can't merge), no "!".
4. Phone 640x480 with boosts, a menu open, the GUIDE card -> the button never covers the counters, the Expand button or a card; it steps aside with the HUD.
5. Only special (mutated) monkeys -> grey; a tap says why.

---

### Task 1: Server: `MergeNow` remote + pads off the plots
**Files:** GameServer (next to `remote("Expand", ...)`); Edit: `workspace.Plots.Plot1..6.Pads.Merge` + `MergeBase` -> `ServerStorage.OldPads.PlotN`.
**Produces:** `Remotes.MergeNow:InvokeServer() -> nil` (results come as the usual Notify "buy" "Merged!" / "error").
- [ ] Play check RED: `MergeNow` missing.
- [ ] `remote("MergeNow", fn(plr))`: 0.4 s cooldown per player; same gate as the pad (`d.tutorial or TUT_PADS.Merge`); calls `padAction(plr, "Merge")`.
- [ ] Move both pads per plot to ServerStorage (not deleted).
- [ ] Play check GREEN: 3 of tier 1 -> one tier 2; 5 calls in 0.1 s -> one merge; nothing to merge -> the error notify; no pad on any plot; console clean.

### Task 2: Client: the button, no snowflake counter, tutorial + tip
**Files:** Client (new block `-- ===== 🔀 MERGE BUTTON` after the island block; `candyPill`; tutorial step "Merge them!"; coach TIPS `merge`; tutorial `HIDE_HUD`).
**Consumes:** `MergeNow`. **Produces:** `gui.MergeButton`.
- [ ] Button `MergeButton` placed and sized from the banana counter frame each frame (like `candyFit`); lit when any tier below the island cap has 3+ (or leftovers below the buy tier), else grey; pulse + "!" when lit; tap -> `MergeNow`, grey tap -> pop "Need 3 of the same monkey to merge!".
- [ ] `candyPill` never visible.
- [ ] Tutorial: `MergeButton` in `HIDE_HUD`; step 5 shows it and targets it (GUI spotlight) instead of the pad. Coach tip `merge` targets `MergeButton`.
- [ ] Check: lit / grey states, step 5 on a fresh player, overlap check 0 at PC and 640x480 (+ menu open), Review Focus 1-5, console clean; before/after picture.

### Task 3: Docs + save
- [ ] Vault: Changelog, Code Map, Studio Gotchas if any; save the place.
